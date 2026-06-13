# Documentation — Module IA (Ollama) : Upload PDF → Synthèse + Quiz

> Documentation **fonctionnelle et technique** du module IA de Student Life Hub.
> Couvre l'intégralité de [`plan.md`](./plan.md) (cœur du module) et de [`suite.md`](./suite.md)
> (recherche, visualisation PDF, liaison page d'accueil).

**Stack concernée :** `apps/backend/api` (NestJS + Prisma + TypeScript) · `apps/mobile` (Expo / React Native) · **Ollama** (LLM local, modèle Gemma par défaut).

---

## 1. Vue d'ensemble fonctionnelle

Un étudiant connecté peut :

1. **Uploader un PDF** de cours.
2. Obtenir une **fiche de synthèse** structurée (titre, points clés, définitions, « à retenir »).
3. Générer un **quiz QCM** (5 / 10 / 20 questions) à partir du contenu du PDF.
4. **Rechercher** un document par son nom, **visualiser** le PDF (icône œil), et naviguer depuis la **page d'accueil** vers ses documents récents.

Le « Prof virtuel » (Q&A contextualisé) est **hors périmètre MVP** : l'architecture le prépare mais le bouton affiche seulement « bientôt disponible » (aucun appel API).

Toute la génération de texte passe par une instance **Ollama** locale (LLM open-source). Un **fallback** vers une API cloud OpenAI-compatible (Groq / Mistral…) est prévu via variables d'environnement, sans modification de code.

---

## 2. Architecture (flux complet)

```
Mobile (Expo / React Native)
   │  1. expo-document-picker → sélection PDF
   │  2. POST /api/documents/upload  (multipart, credentials: include)
   ▼
NestJS — DocumentsModule
   │  3. Multer : sauvegarde le fichier dans UPLOAD_DIR (filtre application/pdf + limite taille)
   │  4. PdfService.extractText (pdf-parse) → texte brut
   │  5. Prisma : création ligne Document (avec extractedText en cache)
   ▼
NestJS — AiModule (AiService)
   │  6a. POST /api/documents/:id/summarize → prompt synthèse  → Ollama
   │  6b. POST /api/documents/:id/quiz      → prompt quiz JSON → Ollama
   │  (quota vérifié avant chaque génération via AiQuotaService)
   ▼
Ollama  (http://localhost:11434/api/generate)  →  réponse texte / JSON
   ▼
Prisma : persistance Summary / Quiz
   ▼
Mobile : affichage fiche synthèse (Markdown) + écran quiz (question/choix/score)
```

**Modules NestJS :**

| Module | Rôle | Fichiers clés |
|--------|------|---------------|
| `DocumentsModule` | Upload, extraction, CRUD documents, orchestration IA | `documents.controller.ts`, `documents.service.ts`, `pdf.service.ts` |
| `AiModule` | Client LLM (Ollama / cloud) + quota | `ai.service.ts`, `ai-quota.service.ts` |

`DocumentsModule` importe `AiModule` ; `AiService` et `AiQuotaService` sont injectés.

---

## 3. Modèle de données (Prisma)

Migration : `prisma/migrations/20260610211503_ia_documents`.

```prisma
model Document {
  id            String   @id @default(cuid())
  userId        String
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  filename      String   // nom original du fichier
  path          String   // chemin de stockage local (UPLOAD_DIR)
  sizeBytes     Int
  extractedText String?  @db.Text   // texte extrait, mis en cache à l'upload
  createdAt     DateTime @default(now())
  summaries     Summary[]
  quizzes       Quiz[]
}

model Summary {
  id         String   @id @default(cuid())
  documentId String
  document   Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  content    String   @db.Text   // fiche synthèse en Markdown
  createdAt  DateTime @default(now())
}

model Quiz {
  id         String   @id @default(cuid())
  documentId String
  document   Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  questions  Json     // tableau de QuizQuestion (voir §6.4)
  createdAt  DateTime @default(now())
}
```

**Points importants :**
- Le texte est **extrait une seule fois** (à l'upload) et mis en cache dans `extractedText` → les générations suivantes ne re-parsent pas le PDF.
- `onDelete: Cascade` : supprimer un `Document` supprime automatiquement ses `Summary` et `Quiz`.
- Rattachement par `userId` : un document n'est accessible que par son propriétaire.

### Mise à jour de la base après un `git pull`

Depuis `apps/backend/api` :

```bash
npm install            # si package.json a changé (pdf-parse, multer…)
npx prisma migrate dev # applique les migrations en attente + régénère le client
```

En CI/prod : `npx prisma migrate deploy` (applique sans régénérer ni checks interactifs).

---

## 4. API REST

Base : `/api/documents`. **Toutes les routes exigent une session** (vérifiée par `getSession`, qui lit le cookie ou le header `Authorization`). Un `401` est renvoyé si non authentifié, un `404` si le document n'appartient pas à l'utilisateur.

| Méthode | Route | Description | Corps / Query |
|---------|-------|-------------|---------------|
| `POST` | `/upload` | Upload d'un PDF (multipart) | champ `file` |
| `GET` | `/` | Liste des documents de l'utilisateur (tri `createdAt desc`) | — |
| `GET` | `/:id` | Détail d'un document + dernière synthèse | — |
| `GET` | `/:id/file` | **Stream du PDF** (`Content-Type: application/pdf`, `inline`) | — |
| `DELETE` | `/:id` | Suppression (+ cascade synthèses/quiz + fichier disque) | — |
| `POST` | `/:id/summarize` | Génère (ou renvoie) la fiche synthèse | `?refresh=true` pour régénérer |
| `POST` | `/:id/quiz` | Génère un quiz | `{ "nbQuestions": 5 \| 10 \| 20 }` |

**Codes d'erreur métier :**
- `400` — fichier non PDF, fichier absent, `nbQuestions` invalide.
- `401` — session absente/invalide.
- `404` — document introuvable (ou pas propriétaire).
- `422` — PDF illisible (pas de texte / corrompu / protégé), ou quiz non exploitable après retries.
- `429` — quota IA journalier atteint.
- `503` — **service IA indisponible** (Ollama injoignable ou modèle introuvable). → voir §10.

---

## 5. Côté mobile (Expo)

| Écran / fichier | Rôle |
|-----------------|------|
| `app/(tabs)/index.tsx` | Accueil : widgets cliquables (« Résumer PDF & Quiz », « Prof virtuel »), **documents récents réels** (3 derniers), navigation vers le détail |
| `app/(tabs)/documents.tsx` | Liste, upload, suppression, **barre de recherche**, **icône œil (visualisation)** |
| `app/document/[id].tsx` | Détail : fiche synthèse (rendu **Markdown**) + lancement quiz |
| `app/quiz/[id].tsx` | Session de quiz : question/choix, révélation, score final |
| `lib/api.ts` | Couche d'appel HTTP (`credentials: 'include'`, header `Origin`) |

**Appels exposés dans `lib/api.ts` :** `listDocuments`, `getDocument`, `deleteDocument`, `uploadDocument`, `summarizeDocument`, `generateQuiz`, `documentFileUrl`.

- **Recherche** : filtrage **local** (la liste est déjà chargée), insensible à la casse sur `filename`.
- **Visualisation PDF** : `documentFileUrl(id)` → `window.open` sur web, `Linking.openURL` sur natif (voir limite §11).

---

## 6. Mécanismes techniques détaillés

### 6.1 Upload & filtrage (`documents.controller.ts`)

- `FileInterceptor('file')` + `multer.diskStorage` : nom de fichier randomisé (`randomUUID`), dossier `UPLOAD_DIR`.
- **Filtre MIME** : seuls les `application/pdf` sont acceptés (sinon `400`).
- **Limite de taille** : `MAX_UPLOAD_MB` (défaut 50 Mo).
- **Défense en profondeur** : à l'upload, `pdf-parse` tente l'extraction ; si ce n'est pas un vrai PDF, l'extraction échoue, le fichier est supprimé du disque et l'upload rejeté.

### 6.2 Extraction de texte (`pdf.service.ts`)

- `PdfService.extractText(path)` lit le fichier et utilise `PDFParse` (lib `pdf-parse`).
- Renvoie une erreur `422` claire si :
  - le PDF est **corrompu ou protégé** (`getText()` échoue) ;
  - le PDF ne contient **aucun texte extractible** (PDF scanné → l'OCR est hors MVP).
- Le texte extrait est stocké dans `Document.extractedText` (cache).

### 6.3 Client LLM (`ai.service.ts`)

Méthode centrale `generate(prompt, opts)` qui route selon `AI_PROVIDER` :

- **`generateOllama`** (défaut) — `POST {OLLAMA_BASE_URL}/api/generate`, `stream: false`.
  Options envoyées à Ollama :
  - `num_ctx` (défaut **8192**) : fenêtre de contexte. ⚠️ Sans ça, Ollama plafonne à 2048 → tronque le contenu et étouffe les gros quiz.
  - `num_predict` : budget de génération (`-1` = illimité, borné par `num_ctx`).
  - `temperature` (défaut **0.4**).
- **`generateOpenAiCompatible`** — `POST {AI_API_BASE}/chat/completions` avec `Authorization: Bearer {AI_API_KEY}`, format messages OpenAI. Activé quand `AI_PROVIDER=openai-compatible`.

**Robustesse :**
- Timeout de génération : **120 s** (`AbortSignal.timeout`).
- Toute erreur réseau **ou** réponse non-2xx ⇒ `503 ServiceUnavailableException('Service IA indisponible')`.
- Le contenu envoyé au modèle est tronqué à **8 000 caractères** (`MAX_CONTEXT_CHARS`) pour tenir dans la fenêtre de contexte.

### 6.4 Fiche synthèse (`summarize`)

- Récupère `extractedText` (sinon `422`).
- Construit le prompt « assistant pédagogique » (titre + 3–6 points clés + définitions + « à retenir », sans emojis), appelle `generate`.
- Persiste un `Summary` (contenu **Markdown**) et le renvoie.
- `?refresh=true` force une régénération ; sinon la dernière synthèse existante est renvoyée (pas de nouvel appel LLM).

### 6.5 Quiz (`generateQuiz`)

Format de question :
```ts
type QuizQuestion = {
  question: string;
  choix: [string, string, string, string]; // exactement 4
  bonneReponse: number;                     // index 0..3
  explication: string;
};
```

- Prompt demandant **exactement N** questions, sortie **JSON** (`format: "json"` côté Ollama).
- **Retry best-effort** : jusqu'à **3 tentatives** (`QUIZ_MAX_ATTEMPTS`) — un petit modèle (4B) atteint rarement le compte exact du premier coup ; on garde le meilleur résultat.
- **Parsing défensif** (`parseQuiz`) :
  1. `JSON.parse` direct ;
  2. sinon, tentative de réparation en extrayant le bloc `[...]` ;
  3. gestion de l'enveloppe `{ "questions": [...] }` ;
  4. validation stricte de chaque question (`isValidQuestion` : 4 choix string, `bonneReponse` entier 0–3, etc.).
- Si rien d'exploitable après les retries ⇒ `422 « Génération du quiz échouée, réessayez »`.
- Budget de tokens calculé : `nbQuestions * 220 + 512`.

### 6.6 Quota (`ai-quota.service.ts`)

- Compteur **en mémoire** par utilisateur, remis à zéro chaque jour.
- Limite configurable via `AI_DAILY_QUOTA` (défaut **20** générations/jour) ; dépassement ⇒ `429`.
- ⚠️ **Limite connue** : en mémoire = non partagé entre instances et perdu au redémarrage (voir §11).

### 6.7 Visualisation PDF (`/:id/file`)

- Route **protégée** : `getSession` (auth) + `getFilePath` → `findOwned` (propriété). Un autre utilisateur ne peut pas récupérer le PDF même avec l'ID.
- Le dossier `UPLOAD_DIR` **n'est pas exposé en statique** (aucun `ServeStaticModule` / `useStaticAssets`) : le seul accès est cette route.
- Le fichier est streamé (`createReadStream(path).pipe(res)`), en-têtes `application/pdf` + `Content-Disposition: inline`.

---

## 7. Variables d'environnement

Fichier : `apps/backend/api/.env` (⚠️ **dans `.gitignore`** : chaque dev doit créer le sien).

### Backend — Ollama (configuration par défaut)

| Variable | Défaut | Rôle |
|----------|--------|------|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | URL de l'instance Ollama |
| `OLLAMA_MODEL` | *(aucun)* | **Nom du modèle Ollama** — obligatoire, sinon `503` |
| `UPLOAD_DIR` | `./uploads` | Dossier de stockage des PDF |
| `MAX_UPLOAD_MB` | `50` | Taille max d'upload (Mo) |
| `AI_DAILY_QUOTA` | `20` | Générations IA / utilisateur / jour |

### Backend — Fallback API cloud (OpenAI-compatible)

| Variable | Rôle |
|----------|------|
| `AI_PROVIDER` | Mettre `openai-compatible` pour basculer sur le cloud (sinon Ollama) |
| `AI_API_BASE` | URL de base de l'API (ex. `https://api.groq.com/openai/v1`) |
| `AI_API_KEY` | Clé API (`Bearer`) |
| `AI_MODEL` | Nom du modèle côté API cloud |

### Mobile

| Variable | Rôle |
|----------|------|
| `EXPO_PUBLIC_API_HOST` | IP locale de la machine backend (pour tester sur device physique) |

Exemple minimal `apps/backend/api/.env` :
```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=gemma4:e4b
UPLOAD_DIR=./uploads
MAX_UPLOAD_MB=50
AI_DAILY_QUOTA=20
```

---

## 8. Changer de modèle Ollama

Le switch se fait **uniquement par variable d'environnement**, aucun changement de code.

1. Récupérer le modèle voulu :
   ```bash
   ollama pull mistral:7b        # ou llama3.1:8b, gemma3:4b, qwen2.5:7b, etc.
   ```
2. Mettre à jour `.env` :
   ```env
   OLLAMA_MODEL=mistral:7b
   ```
3. **Redémarrer le backend** (les variables sont lues au boot via `dotenv/config`).

> ⚠️ Le `OLLAMA_MODEL` doit **correspondre exactement** au tag affiché par `ollama list`.
> Choisir un modèle qui tient en RAM/VRAM ; viser ≥ 20 tok/s pour une démo fluide
> (`ollama run <modèle> --verbose` affiche l'eval rate).

---

## 9. Basculer sur une API cloud (sans Ollama)

Pratique pour un dev sans GPU ou pour une démo. Exemple avec **Groq** (offre gratuite généreuse) :

```env
AI_PROVIDER=openai-compatible
AI_API_BASE=https://api.groq.com/openai/v1
AI_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
AI_MODEL=llama-3.1-8b-instant
```

Redémarrer le backend. Tout le reste (endpoints, synthèse, quiz, parsing, quota) fonctionne à l'identique : seul l'appel HTTP sous-jacent change (`generateOpenAiCompatible`).

> Compatible avec tout fournisseur exposant `/chat/completions` au format OpenAI (Groq, Mistral, OpenRouter, Together…).

---

## 10. Mise en route & dépannage

### Installation Ollama

```bash
# 1. Installer Ollama (https://ollama.com), puis lancer le service :
ollama serve

# 2. Récupérer le modèle :
ollama pull gemma4:e4b

# 3. Vérifier :
ollama list
curl http://localhost:11434/api/tags

# 4. Run : 
ollama run gemma4:e4b
```

### Lancer le backend

```bash
cd apps/backend/api
npm install
npx prisma migrate dev      # base à jour
npm run dev -w @student-life/api
```

### Erreur `503 Service Unavailable` sur summarize/quiz

C'est l'`AiService` qui ne joint pas le LLM. Vérifier **dans l'ordre** :

1. **Ollama tourne ?** → `curl http://localhost:11434/api/tags`
2. **Modèle présent ?** → `ollama list` (sinon `ollama pull <modèle>`)
3. **`.env` présent et `OLLAMA_MODEL` renseigné ?** (cause n°1 — le `.env` n'est pas versionné) puis **redémarrer le backend**.
4. **Test direct Ollama** (isole le code) :
   ```bash
   curl http://localhost:11434/api/generate \
     -d '{"model":"gemma4:e4b","prompt":"test","stream":false}'
   ```
   Si ça échoue ici, le souci est 100 % côté Ollama/modèle.

Alternative immédiate : basculer sur le **fallback cloud** (§9).

### Autres erreurs courantes

| Symptôme | Cause probable |
|----------|----------------|
| `422 Document non lisible` | PDF scanné (sans texte) ou corrompu/protégé — OCR hors MVP |
| `422 Génération du quiz échouée` | Le modèle n'a pas produit de JSON exploitable (réessayer, ou modèle plus capable) |
| `429 Quota IA journalier atteint` | Limite `AI_DAILY_QUOTA` atteinte (compteur RAZ chaque jour) |
| `400 Seuls les fichiers PDF sont acceptés` | MIME ≠ `application/pdf` |

---

## 11. Limites connues & pistes V1

| Limite (MVP) | Impact | Piste V1 |
|--------------|--------|----------|
| **Quota en mémoire** (`ai-quota.service.ts`) | Non partagé entre instances, perdu au redémarrage | Redis ou colonne en base |
| **Stockage local des PDF** (`UPLOAD_DIR`) | Fichiers liés au conteneur, perdus au redéploiement / non partagés multi-instance | Object Storage S3 (cf. CDC v4) ; a minima un **volume persistant** |
| **Visualisation PDF native** | `Linking.openURL` ouvre le navigateur système, qui n'a pas la session → la route protégée renvoie `401` (sûr mais non fonctionnel sur natif) | Viewer in-app authentifié (`fetch` avec credentials → blob, ou `react-native-pdf`) |
| **Petit modèle (4B)** | Compte exact de questions parfois manqué (mitigé par les retries) | Modèle plus grand ou API cloud |
| **Pas d'OCR** | PDF scannés rejetés | Pipeline OCR (Tesseract / service dédié) |
| **Prof virtuel** | Non implémenté (V2) | Q&A contextualisé (RAG sur `extractedText`) |

---

## 12. Récapitulatif des fichiers

```
apps/backend/api/
├── prisma/schema.prisma                         # modèles Document / Summary / Quiz
├── prisma/migrations/20260610211503_ia_documents/
└── src/
    ├── ai/
    │   ├── ai.module.ts
    │   ├── ai.service.ts                         # client Ollama + fallback cloud, synthèse, quiz
    │   └── ai-quota.service.ts                   # quota journalier en mémoire
    └── documents/
        ├── documents.module.ts
        ├── documents.controller.ts               # routes REST (upload, file, summarize, quiz…)
        ├── documents.service.ts                  # CRUD + orchestration + getFilePath
        └── pdf.service.ts                        # extraction texte (pdf-parse)

apps/mobile/
├── lib/api.ts                                    # couche HTTP (+ documentFileUrl)
└── app/
    ├── (tabs)/index.tsx                          # accueil interactif
    ├── (tabs)/documents.tsx                      # liste + recherche + œil
    ├── document/[id].tsx                         # détail (synthèse Markdown + quiz)
    └── quiz/[id].tsx                             # session de quiz
```
