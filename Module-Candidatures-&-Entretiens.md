## Présentation

Module de suivi de recherche d'emploi/stage de **Student Life** : gestion des candidatures (entreprise, poste, statut, documents joints), statistiques, relances automatiques, et **préparation aux entretiens** assistée par IA (non implémentée pour le moment).

---

## 1. Vue d'ensemble

Le module couvre deux briques :

| Brique | Rôle |
|--------|------|
| **Candidatures** (`Application`) | Suivi du cycle de vie d'une candidature : entreprise, poste, plateforme, statut, CV/LM joints, notes. |
| **Entretiens** (`InterviewQuestion`) | Banque de questions d'entretien (catalogue + génération IA) rattachée à une candidature, avec réponses préparées par l'utilisateur. |

Les deux sont reliées : préparer un entretien se fait **dans le contexte d'une candidature** (l'IA utilisera le poste et l'entreprise pour générer des questions ciblées).

Comme le reste de l'application, tout est **isolé par `userId`** et protégé par `SessionGuard`.

---

## 2. Architecture

### 2.1 Stack technique

- **Backend** : NestJS (`ApplicationsModule`) + Prisma + PostgreSQL ; le module importe `AiModule` pour la génération de questions.
- **Frontend** : Expo / React Native (`apps/mobile`), écrans sous `app/applications/*` et `app/interview/*`.
- **IA** : `AiService` (génération de questions), encadré par `AiQuotaService` (quota journalier par utilisateur).

### 2.2 Organisation des fichiers backend

```
apps/backend/api/src/applications/
├── applications.controller.ts     # CRUD + stats + export candidatures
├── applications.service.ts        # logique métier, relances, stats, export CSV
├── interview.controller.ts        # endpoints de préparation d'entretien
├── interview.service.ts           # catalogue, génération IA, réponses
├── interview-catalog.ts           # 14 questions prédéfinies + catégories
├── statuses.ts                    # statuts + règles de relance/réponse
├── applications.module.ts
└── dto/
    ├── create-application.dto.ts
    ├── update-application.dto.ts
    └── save-interview-answer.dto.ts
```

### 2.3 Modèle de données (Prisma)

```prisma
model Application {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  company      String
  position     String
  platform     String?
  status       String   @default("Envoyée")
  sentAt       DateTime
  notes        String?  @db.Text
  cvDocumentId String?                       // référence vers Document
  lmDocumentId String?                       // référence vers Document (lettre de motivation)
  lastStatusAt DateTime @default(now())      // date du dernier changement de statut
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  interviewQuestions InterviewQuestion[]

  @@index([userId, status])
}

model InterviewQuestion {
  id            String      @id @default(cuid())
  applicationId String
  application   Application @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  category      String
  question      String      @db.Text
  answer        String?     @db.Text
  source        String      @default("catalog")   // "catalog" | "ai"
  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt

  @@index([applicationId])
}
```

Points clés :

- `cvDocumentId` / `lmDocumentId` pointent vers le module **Documents** ; la propriété est vérifiée (voir §6, anti-IDOR).
- `lastStatusAt` n'est mis à jour **que** lorsque le statut change réellement → sert au calcul des relances.
- `InterviewQuestion.source` distingue les questions du **catalogue** de celles **générées par IA**.
- Suppression en cascade : supprimer une candidature supprime ses questions d'entretien.

---

## 3. Statuts & règles métier (`statuses.ts`)

Statuts possibles d'une candidature :

```
Envoyée · En attente · Entretien planifié · Refus · Acceptée
```

Trois ensembles dérivés pilotent la logique métier :

| Ensemble | Statuts | Usage |
|----------|---------|-------|
| `FOLLOW_UP_STATUSES` | `Envoyée`, `En attente` | candidatures susceptibles d'une **relance** |
| `RESPONDED_STATUSES` | `Entretien planifié`, `Refus`, `Acceptée` | candidatures ayant reçu une **réponse** (taux de réponse) |
| `INTERVIEW_STATUSES` | `Entretien planifié`, `Acceptée` | candidatures ayant **abouti à un entretien** |

**Relance automatique** : `FOLLOW_UP_DAYS = 14`. Une candidature est marquée `needsFollowUp = true` si son statut est « relançable » **et** que le dernier changement de statut (`lastStatusAt`) remonte à **≥ 14 jours**. Ce flag est calculé à la volée à la lecture (pas stocké en base).

---

## 4. Candidatures

### 4.1 Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/api/applications` | Liste (triée par date d'envoi décroissante) avec `needsFollowUp`. |
| `GET` | `/api/applications/stats` | Statistiques agrégées. |
| `GET` | `/api/applications/export` | Export CSV des candidatures. |
| `GET` | `/api/applications/:id` | Détail d'une candidature. |
| `POST` | `/api/applications` | Création. |
| `PATCH` | `/api/applications/:id` | Mise à jour (champs partiels). |
| `DELETE` | `/api/applications/:id` | Suppression. |

> ⚠️ L'ordre de déclaration des routes place `stats` et `export` **avant** `:id` pour éviter qu'ils ne soient capturés par la route paramétrée.

### 4.2 Création (`CreateApplicationDto`)

```jsonc
{
  "company": "Acme Corp",       // obligatoire, max 120
  "position": "Dev Full-Stack",  // obligatoire, max 120
  "platform": "LinkedIn",        // optionnel, max 60
  "status": "Envoyée",           // optionnel, défaut "Envoyée"
  "sentAt": "2026-06-01",         // optionnel, défaut = maintenant
  "notes": "Contact: ...",        // optionnel, max 5000
  "cvDocumentId": "doc_...",      // optionnel
  "lmDocumentId": "doc_..."       // optionnel
}
```

### 4.3 Mise à jour

`PATCH` accepte les mêmes champs en optionnel. Règle importante : le `status` n'enregistre `lastStatusAt = now()` **que si le statut change réellement** par rapport à l'existant — ce qui garantit la justesse du calcul de relance.

### 4.4 Statistiques (`GET /api/applications/stats`)

```jsonc
{
  "total": 12,
  "byStatus": {
    "Envoyée": 4, "En attente": 2,
    "Entretien planifié": 3, "Refus": 2, "Acceptée": 1
  },
  "interviews": 4,         // statuts dans INTERVIEW_STATUSES
  "responseRate": 50       // % de candidatures ayant reçu une réponse (arrondi)
}
```

`responseRate = round(responded / total * 100)` ; vaut `0` si aucune candidature.

### 4.5 Export CSV

`GET /api/applications/export` → fichier `candidatures.csv` :

- séparateur `;` ;
- en-tête : `Entreprise;Poste;Plateforme;Statut;Date d'envoi;Notes` ;
- les `;` et retours à la ligne dans les cellules sont neutralisés (`csvCell`).

---

## 5. Entretiens (préparation)

### 5.1 Endpoints

Tous préfixés par `/api/applications/:applicationId/interview`.

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/` | Récupère les questions de prépa (seed du catalogue au 1er appel). |
| `POST` | `/generate` | Génère 5 questions ciblées via IA (consomme le quota). |
| `PATCH` | `/:questionId` | Enregistre/met à jour la réponse de l'utilisateur à une question. |

### 5.2 Catalogue de questions (`interview-catalog.ts`)

14 questions prédéfinies réparties en **4 catégories** :

```
Motivation · Comportemental · Technique · Mise en situation
```

Au **premier accès** à la prépa d'une candidature (`getPrep`), si aucune question n'existe encore, le catalogue est **semé** (`seedCatalog`) avec `source = "catalog"`. Les appels suivants renvoient simplement la liste existante.

`normalizeCategory()` ramène toute valeur (notamment celles renvoyées par l'IA) vers l'une des 4 catégories valides, avec repli sur `"Mise en situation"`.

### 5.3 Génération IA en cours d'implémentation (`POST .../generate`)

Flux :

1. Le contrôleur appelle `AiQuotaService.consume(userId)` → **vérifie le quota journalier** (défaut `AI_DAILY_QUOTA = 20` générations/jour, compteur en mémoire réinitialisé chaque jour). Dépassement ⇒ `429 Too Many Requests`.
2. `InterviewService.generate` charge la candidature (poste + entreprise) et appelle `AiService.generateInterviewQuestions(position, company)`.
3. L'IA reçoit un **prompt strict** demandant exactement **5 questions** au format JSON, chaque question portant une catégorie parmi les 4 autorisées, en français et ciblée sur le poste.
4. La réponse est parsée/validée ; en cas d'échec de parsing → `422 Unprocessable Entity` (« Génération des questions échouée, réessayez »).
5. Les questions sont insérées avec `source = "ai"` puis renvoyées.

> Les questions IA **s'ajoutent** au catalogue existant : l'utilisateur cumule questions génériques et questions sur-mesure.

### 5.4 Enregistrement des réponses (`PATCH .../:questionId`)

`SaveInterviewAnswerDto` : `answer` (optionnel, max 5000). Une réponse vide/`trim()`-é à vide est stockée comme `null`. La question doit appartenir à la candidature ciblée (sinon `404 Question introuvable`).

---

## 6. Sécurité & validation

- **Authentification** : `@UseGuards(SessionGuard)` sur les deux contrôleurs.
- **Isolation par utilisateur** : `findOwned` / `requireApplication` filtrent toujours sur `userId` (lecture, modif, suppression, prépa d'entretien).
- **Anti-IDOR documents** : `assertDocumentsOwned()` vérifie que les `cvDocumentId`/`lmDocumentId` fournis appartiennent bien à l'utilisateur avant de lier le document — empêche de référencer le document d'un autre compte (`400 Document introuvable`).
- **Quota IA** : `AiQuotaService` borne le coût des générations par utilisateur et par jour.
- **Validation des entrées** : DTO `class-validator` (`@IsIn(APPLICATION_STATUSES)`, `@MaxLength`, `@IsNotEmpty`…).

---

## 7. Parcours utilisateur (mobile)

1. **Liste des candidatures** (`app/applications/index.tsx`) : cartes par candidature avec badge de statut coloré et indicateur de relance (`needsFollowUp`). Couleurs de statut & plateformes définies dans `utils/applications.ts`.
2. **Nouvelle candidature** (`app/applications/new.tsx`) : entreprise, poste, plateforme, statut, date, notes, CV/LM.
3. **Détail** (`app/applications/[id].tsx`) : édition, changement de statut, accès à la prépa d'entretien.
4. **Préparation d'entretien** (`app/interview/[id].tsx`) : questions groupées par catégorie (`groupByCategory`), saisie des réponses, génération IA, progression (`answeredCount`).
5. **Mode entraînement** (`app/interview/training.tsx`) : révision question par question avec **minuteur** (`components/interview-timer.tsx`) et révélation des réponses préparées.
6. **Export** : CSV des candidatures et export des questions/réponses d'entretien (`utils/interview-export*.ts`, `utils/interview-html.ts`).

Appels API côté client : `apps/mobile/lib/api.ts` (`listApplications`, `createApplication`, `applicationStats`, `getInterviewPrep`, `generateInterviewQuestions`, `saveInterviewAnswer`, …).

---

## 8. Pistes d'évolution

- **Quota IA multi-instance** : le compteur est en mémoire (mono-instance) ; à migrer vers un stockage partagé (Redis) ou un provider externe pour la prod scalée.
- Relances : notification push à J+14 (l'app embarque `expo-notifications`).
- Rappels de date d'entretien (intégration calendrier).
- Statistiques avancées : entonnoir de conversion, délai moyen de réponse par plateforme.

