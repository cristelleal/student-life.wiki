## Présentation

Module de gestion budgétaire de **Student Life** : suivi des dépenses du quotidien, définition de budgets mensuels (global ou par catégorie), tableau de bord d'analyse et alertes de dépassement.

---

## 1. Vue d'ensemble

La fonctionnalité Finances se décompose en deux briques complémentaires :

| Brique | Rôle |
|--------|------|
| **Dépenses** (`Expense`) | Enregistrement de chaque dépense (montant, catégorie, libellé, date). |
| **Budgets** (`Budget`) | Plafonds mensuels définis par l'utilisateur, soit globalement, soit par catégorie. |

Les deux briques sont reliées par le **tableau de bord** (`/api/budgets/dashboard`) et le **système de notification** : à chaque dépense ajoutée, on vérifie si elle fait franchir un seuil de budget.

Le tout est **multi-tenant** : chaque entité est rattachée à un `userId` et toutes les requêtes filtrent dessus (isolation par utilisateur).

> 💡 Tous les montants sont stockés et manipulés en **centimes** (`amountCents`, entiers) afin d'éviter les erreurs d'arrondi des flottants. La conversion en euros se fait à l'affichage et à l'export.

---

## 2. Architecture

### 2.1 Stack technique

- **Backend** : NestJS (modules `ExpensesModule`, `BudgetsModule`) + Prisma + PostgreSQL.
- **Frontend** : application mobile Expo / React Native (`apps/mobile`), écrans sous `app/(tabs)/finances.tsx`, `app/expense/*`, `app/budget/*`.
- **Auth** : `SessionGuard` (better-auth) sur tous les contrôleurs ; l'utilisateur courant est injecté via `@CurrentUser()`.

### 2.2 Organisation des fichiers backend

```
apps/backend/api/src/
├── expenses/
│   ├── expenses.controller.ts      # CRUD dépenses + /today
│   ├── expenses.service.ts         # logique métier dépenses
│   ├── categories.controller.ts    # liste / création de catégories
│   ├── categories.service.ts
│   ├── categories.ts               # catégories prédéfinies
│   └── dto/                         # validation (class-validator)
└── budgets/
    ├── budgets.controller.ts       # list / dashboard / upsert / export
    ├── budgets.service.ts          # dashboard, alertes, export CSV
    ├── month.util.ts               # helpers de manipulation de mois
    └── dto/
        └── upsert-budget.dto.ts
```

### 2.3 Modèle de données (Prisma)

```prisma
model Expense {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  amountCents Int
  category    String
  label       String?
  date        DateTime
  createdAt   DateTime @default(now())

  @@index([userId, date])
}

model Budget {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  category    String?  // null = budget mensuel global
  month       String   // "YYYY-MM"
  amountCents Int
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@unique([userId, category, month])
}

model Category {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  name      String
  createdAt DateTime @default(now())

  @@unique([userId, name])
}
```

Points clés :

- `Budget.category = null` ⇒ il s'agit du **budget global du mois**. Une valeur ⇒ budget par catégorie.
- La contrainte `@@unique([userId, category, month])` garantit **un seul budget** par couple (catégorie, mois).
- `Budget.month` est une chaîne `"YYYY-MM"` (ex. `"2026-06"`), simple à comparer et à indexer.
- `Expense` est indexé sur `[userId, date]` pour des agrégations mensuelles rapides.
- Suppression en cascade : supprimer un utilisateur supprime ses dépenses, budgets et catégories.

---

## 3. Catégories

Deux types de catégories cohabitent :

1. **Catégories prédéfinies** (`expenses/categories.ts`), communes à tous :
   `Logement`, `Nourriture`, `Transport`, `Loisirs`, `Santé`, `Études`, `Abonnements`, `Autre`.
2. **Catégories personnalisées** (`Category`), créées par l'utilisateur, uniques par nom (insensibles à la casse) et par utilisateur.

`GET /api/categories` renvoie les deux listes :

```json
{
  "predefined": ["Logement", "Nourriture", "..."],
  "custom": [{ "id": "...", "name": "Cantine" }]
}
```

La création refuse un doublon (qu'il soit prédéfini ou déjà custom) avec un `409 Conflict`.

---

## 4. Dépenses

### 4.1 Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| `POST` | `/api/expenses` | Crée une dépense. Renvoie la dépense **+ une éventuelle `alert` budget**. |
| `GET` | `/api/expenses?sort=&order=` | Liste les dépenses de l'utilisateur. |
| `GET` | `/api/expenses/today` | Dépenses du jour + total. |
| `PATCH` | `/api/expenses/:id` | Met à jour une dépense (champs partiels). |
| `DELETE` | `/api/expenses/:id` | Supprime une dépense. |

### 4.2 Tri

`GET /api/expenses` accepte deux paramètres optionnels validés (`ListExpensesQueryDto`) :

- `sort` : `date` (défaut) · `amount` · `category`
- `order` : `desc` (défaut) · `asc`

### 4.3 Création (`CreateExpenseDto`)

```jsonc
{
  "amountCents": 1250,        // entier positif (obligatoire)
  "category": "Nourriture",   // 1..50 caractères (obligatoire)
  "label": "Courses Lidl",    // optionnel, max 100 caractères
  "date": "2026-06-16"         // optionnel, défaut = maintenant
}
```

À la création, le contrôleur appelle `BudgetsService.evaluateAlert(...)` et joint le résultat à la réponse :

```jsonc
{
  "id": "...", "amountCents": 1250, "category": "Nourriture", "label": "...", "date": "...",
  "alert": {
    "category": "Nourriture",
    "level": "warning",        // ou "exceeded"
    "spentCents": 8200,
    "budgetCents": 10000
  }
}
```

`alert` vaut `null` si aucun seuil n'est franchi par cette dépense précise.

### 4.4 Garde-fous

- Toutes les opérations passent par `findOwned(id, userId)` ⇒ un utilisateur ne peut modifier/supprimer que **ses** dépenses (sinon `404 Dépense introuvable`).
- `label` est `trim()`-é ; une chaîne vide devient `null`.

---

## 5. Budgets

### 5.1 Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/api/budgets?month=YYYY-MM` | Liste les budgets définis pour le mois. |
| `GET` | `/api/budgets/dashboard?month=YYYY-MM` | Tableau de bord analytique du mois. |
| `PUT` | `/api/budgets` | Crée / met à jour / supprime un budget (upsert). |
| `GET` | `/api/budgets/export?month=YYYY-MM` | Export CSV des dépenses du mois. |

### 5.2 Upsert (`UpsertBudgetDto`)

```jsonc
{
  "month": "2026-06",        // format YYYY-MM (regex)
  "category": "Transport",   // optionnel ; absent => budget global
  "amountCents": 15000        // 0 .. 100 000 000
}
```

Logique (`BudgetsService.upsert`) :

- `amountCents <= 0` ⇒ **suppression** du budget correspondant (`{ deleted: true }`).
- Sinon : mise à jour si un budget existe déjà pour (user, mois, catégorie), création sinon.

C'est un véritable *upsert* : un seul endpoint gère création, mise à jour et suppression.

### 5.3 Tableau de bord (`GET /api/budgets/dashboard`)

Cœur analytique du module. Il agrège **en parallèle** (`Promise.all`) :

1. les dépenses du mois courant,
2. les dépenses du **mois précédent** (pour comparaison),
3. les budgets du mois.

Réponse :

```jsonc
{
  "month": "2026-06",
  "totalSpentCents": 42000,
  "totalPreviousCents": 38000,        // total du mois précédent
  "globalBudgetCents": 60000,          // null si pas défini
  "remainingCents": 18000,             // null si pas de budget global
  "categories": [
    {
      "category": "Nourriture",
      "spentCents": 20000,
      "budgetCents": 25000,            // null si pas de budget catégorie
      "previousSpentCents": 18000
    }
  ],
  "weekly": [                          // répartition par semaine du mois
    { "week": 1, "amountCents": 12000 },
    { "week": 2, "amountCents": 9000 }
  ]
}
```

Détails de calcul :

- **`categories`** fusionne l'ensemble des catégories ayant *soit* une dépense, *soit* un budget, puis trie par dépense décroissante.
- **`weekly`** ventile les dépenses par semaine du mois (semaines = jours 1–7, 8–14, …) via `weeklyBreakdown`.
- **`remainingCents`** n'est calculé que si un budget global est défini.

### 5.4 Système de notification (`evaluateAlert`)

Appelé à chaque création de dépense. Pour la catégorie concernée et le mois de la dépense :

1. récupère le budget de la catégorie ; s'il n'y en a pas → pas d'alerte ;
2. agrège le total dépensé **après** ajout (`spentAfter`) et déduit le total **avant** (`spentBefore = spentAfter - addedCents`) ;
3. déclenche une alerte uniquement au **moment du franchissement** d'un seuil :
   - **`exceeded`** : on passe de `< budget` à `>= budget` (100 %) ;
   - **`warning`** : on passe de `< 80 %` à `>= 80 %` du budget.

Cette logique de « franchissement » évite de spammer l'utilisateur à chaque dépense une fois le seuil dépassé : l'alerte n'apparaît qu'à la transition.

### 5.5 Export CSV

`GET /api/budgets/export?month=YYYY-MM` renvoie un fichier `depenses-YYYY-MM.csv` :

- séparateur **`;`** (compatible Excel FR) ;
- en-tête : `Date;Catégorie;Libellé;Montant (€)` ;
- montants formatés en euros avec **virgule** décimale (`12,50`) ;
- les `;` présents dans un libellé sont remplacés par des `,` pour ne pas casser le CSV.

---

## 6. Helpers de date (`month.util.ts`)

| Fonction | Rôle |
|----------|------|
| `currentMonth()` | Mois courant au format `"YYYY-MM"`. |
| `formatMonthOf(date)` | Formate une `Date` en `"YYYY-MM"`. |
| `monthRange(month)` | Renvoie `[début, fin]` du mois (borne haute exclusive). |
| `previousMonth(month)` | Mois précédent en `"YYYY-MM"`. |

Les requêtes de dépenses utilisent `date >= start && date < end` (intervalle semi-ouvert) pour un découpage mensuel propre.

---

## 7. Parcours utilisateur (mobile)

1. **Onglet Finances** (`app/(tabs)/finances.tsx`) : tableau de bord du mois (total, reste, alertes, répartition par catégorie/semaine).
2. **Ajout d'une dépense** (`app/expense/new.tsx`) : montant, catégorie (prédéfinie ou custom), libellé (avec suggestions issues des libellés déjà saisis — cf. `utils/expenses.ts`), date.
3. **Édition d'une dépense** (`app/expense/[id].tsx`).
4. **Budgets** (`app/budget/index.tsx`, `app/budget/edit.tsx`) : définition du budget global et par catégorie, visualisation des plafonds.
5. **Export** : téléchargement du CSV mensuel via `budgetExportUrl(month)`.

Côté client, les appels passent par `apps/mobile/lib/api.ts` (`createExpense`, `listExpenses`, `getBudgetDashboard`, `upsertBudget`, etc.).

---

## 8. Sécurité & validation

- **Authentification obligatoire** : `@UseGuards(SessionGuard)` sur tous les contrôleurs.
- **Isolation par utilisateur** : tous les `where` Prisma incluent `userId` ; pas d'accès croisé possible.
- **Validation des entrées** : DTO `class-validator` (`@IsInt`, `@IsPositive`, `@Matches`, `@Max`, `@MaxLength`…).
- **Bornes montants** : budget plafonné à `100 000 000` centimes ; dépense strictement positive.

---

## 9. Pistes d'évolution

- Alerte budget **global** (actuellement seules les alertes par catégorie sont émises).
- Budgets récurrents (report automatique du budget d'un mois sur le suivant).
- Statistiques multi-mois / tendances sur plusieurs mois.
- Notifications push lors d'un dépassement (l'app embarque déjà `expo-notifications`).
