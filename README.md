# AI Document Chatbot

Upload PDFs and ask questions about them. Answers stream in from OpenAI, Anthropic or Gemini models and cite the exact document and page they came from.

![Asking a question: the answer streams in with page citations, then a source excerpt opens](docs/demo.gif)

[![Demo video](https://img.youtube.com/vi/Z_8WJovKk3k/maxresdefault.jpg)](https://youtu.be/Z_8WJovKk3k)

**Live demo:** https://ai-doc-chatbot-demo.web.app/chat

![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![NestJS 11](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore%20%C2%B7%20Storage-FFCA28?logo=firebase&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
[![CI](https://github.com/armansargsyan/ai-document-chatbot/actions/workflows/ci.yml/badge.svg)](https://github.com/armansargsyan/ai-document-chatbot/actions/workflows/ci.yml)

## Features

- **Answers grounded in your PDFs (RAG).** Every claim cites a numbered excerpt with the document, page and snippet.
- **Three LLM providers.** Pick GPT-6 Luna, Claude Haiku 5.5 or Gemini 3.8 Flash per question, all behind one swappable `LlmProvider` interface.
- **Streaming answers** over server-sent events (`fetch` + POST, so auth headers work), with a Stop button.
- **Search scope.** Search all your documents or just one.
- **Chat history** that you can rename and delete.
- **Per-user data isolation.** Every query is scoped to the caller's `uid`; clients can't touch Firestore or Storage directly.
- **Cost controls.** Lifetime demo quotas charged in Firestore transactions, burst rate limits, and provider spend caps that mark a model unavailable instead of failing upstream.
- **Prompt-injection hardening.** Excerpts are escaped before they go into the prompt and are treated as untrusted data.
- **Responsive and dark mode**, built with zoneless Angular signals and spartan/ui.

## Tech stack

| Layer    | Technology                                                                                |
| -------- | ----------------------------------------------------------------------------------------- |
| Frontend | Angular 22 (standalone, signals, zoneless), Tailwind CSS v4, spartan/ui, marked           |
| Backend  | NestJS 11 (native ES modules), zod validation, `@nestjs/throttler`                        |
| AI       | OpenAI, Anthropic and Google Gen AI SDKs, `text-embedding-3-small` (1536 dimensions)      |
| Data     | Cloud Firestore with vector search (`findNearest`), Cloud Storage, Firebase Auth (Google) |
| PDF      | unpdf                                                                                     |
| Infra    | Cloud Run, Firebase Hosting, Secret Manager, Cloud Build                                  |
| Tooling  | Nx 24 monorepo, TypeScript 6, Vitest, ESLint, Prettier, GitHub Actions                    |

## Architecture

```mermaid
flowchart LR
  user["Browser<br/>Angular 22 SPA"]

  subgraph hosting["Firebase Hosting"]
    static["Static app<br/>dist/apps/web/browser"]
    rewrite["Rewrite /api/**"]
  end

  subgraph run["Cloud Run, us-central1"]
    api["NestJS 11 api<br/>global Firebase auth guard"]
  end

  sm["Secret Manager<br/>LLM API keys"]
  auth["Firebase Auth<br/>ID token verification"]
  fs[("Firestore<br/>documents, chunks with vectors,<br/>conversations, usage")]
  gcs[("Cloud Storage<br/>original PDFs")]
  emb["OpenAI embeddings<br/>text-embedding-3-small"]
  llm["LLM providers<br/>OpenAI, Anthropic, Gemini"]

  user -->|"Google sign-in"| auth
  user --> static
  user -->|"fetch with Bearer ID token"| rewrite
  rewrite --> api
  sm -.->|"env at deploy"| api
  api -->|"verifyIdToken"| auth
  api --> fs
  api --> gcs
  api --> emb
  api -->|"streamed chat"| llm
```

The browser only signs in with Firebase Auth. Firestore and Storage security rules deny all direct client access, so every read and write goes through the api, which uses the Firebase Admin SDK and scopes each query to the caller's `uid`. Hosting and the api share one origin, so there is no CORS.

### RAG flow

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant W as Angular web
  participant A as NestJS api
  participant F as Firestore
  participant S as Cloud Storage
  participant E as OpenAI embeddings
  participant L as Chosen LLM

  Note over U,L: Upload, POST /api/documents
  U->>W: Choose a PDF
  W->>A: multipart upload with Bearer token
  A->>A: Validate size of 3 MB max and %PDF- magic bytes
  A->>A: Extract text per page with unpdf, 300 pages max
  A->>A: Chunk each page, 1200 chars with 200 overlap, 2000 chunks max
  A->>F: Transaction: check quotas, charge upload, create record as processing
  A->>S: Store the PDF
  A->>E: Embed chunks in batches of 100
  A->>F: Write chunks with uid, documentId, page and embedding
  A->>F: Mark the document ready
  A-->>W: DocumentSummary
  Note over A,F: Any failure after the charge removes chunks, marks the document failed and refunds the upload

  Note over U,L: Question, POST /api/chat/stream
  U->>W: Ask a question
  W->>A: fetch POST with Bearer token
  A->>A: Verify token, rate limit, validate body, check model is available
  A->>F: Check conversation ownership and the scoped document
  A->>F: Transaction: charge one question
  A->>E: Embed the question
  A->>F: findNearest, cosine, where uid and optional documentId
  F-->>A: 12 nearest chunks, top 6 from ready documents kept
  A->>F: Save the user message
  A->>L: System prompt, history, document list and escaped excerpts
  A-->>W: SSE start
  loop While the model streams
    L-->>A: Text delta
    A-->>W: SSE delta
  end
  A->>F: Save the answer with citations
  A-->>W: SSE done with citations
```

Everything that can fail before the first token (validation, model availability, ownership, quotas, retrieval) runs before the SSE headers are sent, so those failures are ordinary HTTP errors. A failure while streaming ends the stream with a single `error` event.

## Run locally

Needs Node.js 24 and npm (plus the Firebase CLI and Java 11+ for the emulators).

```sh
npm ci
cp .env.example .env   # fill in Firebase project + LLM keys
npm start              # api on :3000/api, web on :4200
```

- Admin credentials: `gcloud auth application-default login` (plus `gcloud auth application-default set-quota-project <project>`), or point `GOOGLE_APPLICATION_CREDENTIALS` at a service-account key (never commit it).
- `OPENAI_API_KEY` is needed for embeddings (uploads and search); the Anthropic and Gemini keys are optional. Models without a key show as unavailable.
- To run against local emulators: `firebase emulators:start` and set the `*_EMULATOR_HOST` entries from `.env.example`.
- Checks (what CI runs): `npx nx affected -t lint test build` and `npx nx format:check`.

## Deploy

```
Browser ─► Firebase Hosting ─┬─ /        → Angular app
                             └─ /api/**  → Cloud Run "api" (us-central1) ─► Firestore · Storage · Auth · LLM APIs
```

The api runs on Cloud Run (Node 24, scales to zero, max 2 instances) under a least-privilege service account. LLM keys come from Secret Manager; Hosting rewrites `/api/**` to Cloud Run, so it's same-origin with no CORS.

```sh
scripts/deploy.sh          # api + web
scripts/deploy.sh api      # Cloud Run only
scripts/deploy.sh web      # Hosting only
firebase deploy --only firestore,storage   # rules / indexes
```

Needs `gcloud` and `firebase` logged in with access to the project. The script always passes `--project ai-doc-chatbot-demo` (override with `PROJECT=…`).

### LLM keys (Secret Manager)

Create each secret in **your own terminal** (the key is read without echoing, so it never lands in shell history or logs):

```sh
P=ai-doc-chatbot-demo
for NAME in OPENAI_API_KEY ANTHROPIC_API_KEY GEMINI_API_KEY; do
  printf '%s (Enter to skip): ' "$NAME"; read -rs KEY; echo
  [ -z "$KEY" ] && continue
  printf '%s' "$KEY" | gcloud secrets create "$NAME" --data-file=- --replication-policy=automatic --project "$P"
  gcloud secrets add-iam-policy-binding "$NAME" --project "$P" \
    --member "serviceAccount:api-runtime@$P.iam.gserviceaccount.com" --role roles/secretmanager.secretAccessor
  unset KEY
done
scripts/deploy.sh api   # attaches the secrets that exist
```

`OPENAI_API_KEY` is required for PDF ingestion (embeddings); at least one of the three enables chat. Secrets that don't exist are skipped and their models show as unavailable. Set a monthly spending limit in each provider's dashboard. To rotate a key: `printf '%s' "$KEY" | gcloud secrets versions add NAME --data-file=-` then `scripts/deploy.sh api`.

## Author

**Arman Sargsyan**, Full-Stack & AI Engineer

[LinkedIn](https://www.linkedin.com/in/arman-sargsyan-a12a17153/) · [GitHub](https://github.com/armansargsyan)

## License

[MIT](LICENSE) © 2026 Arman Sargsyan
