# Confluent

A **local-first, offline-capable, real-time collaborative document editor** — think Google Docs, but it keeps working when the network doesn't. Draft offline, sync automatically when you reconnect, collaborate live with others, and step back through every version without ever losing a word.

Built with Next.js, Yjs CRDTs, and Tiptap, with a standalone WebSocket relay for real-time collaboration.

---

## Features

- **📝 Rich-text editing** — a Tiptap/ProseMirror surface with formatting, images, and placeholders.
- **⚡ Local-first & offline** — edits are persisted to IndexedDB and merged with a CRDT (Yjs), so you can write with zero connectivity and never hit a conflict dialog.
- **👥 Real-time collaboration** — multiple people edit the same document simultaneously via a Hocuspocus/Yjs WebSocket relay.
- **🔐 Role-based access control** — per-document `Owner` / `Editor` / `Viewer` roles, enforced in the service layer (and backstopped by Postgres RLS).
- **🕓 Version history** — save named snapshots and restore any previous version of a document.
- **🔗 Guest share links** — owners can mint a revocable, unguessable share token to grant read access without an account.
- **✨ AI assist** — a "continue writing" action powered by Google Gemini via the Vercel AI SDK.
- **📱 Installable PWA** — a service worker caches the app shell for an offline-first launch.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Framework | [Next.js 16](https://nextjs.org) (App Router), React 19, TypeScript |
| Editor | [Tiptap](https://tiptap.dev) / ProseMirror |
| Sync / CRDT | [Yjs](https://yjs.dev), `y-indexeddb` (offline), `y-prosemirror`, [Hocuspocus](https://hocuspocus.dev) |
| Auth | [Auth.js (NextAuth v5)](https://authjs.dev) with Google OAuth + Prisma adapter |
| Database | PostgreSQL ([Neon](https://neon.tech)) via [Prisma](https://www.prisma.io) |
| Validation | [Zod](https://zod.dev) |
| AI | [Vercel AI SDK](https://sdk.vercel.ai) + Google Gemini |
| Styling | Tailwind CSS v4 |
| Testing | [Vitest](https://vitest.dev) |

---

## Architecture

The project is split into two deployable units so real-time WebSockets can live outside a serverless platform:

```
┌─────────────────────────┐        WebSocket (Yjs updates)      ┌──────────────────────┐
│   Next.js app (Vercel)  │  ◀───────────────────────────────▶  │  sync-server (Render) │
│  UI · REST API · Auth   │                                     │  Hocuspocus relay      │
│  Prisma · RBAC · AI      │                                     │  (stateless, no DB)    │
└───────────┬─────────────┘                                     └──────────────────────┘
            │
            ▼
   ┌──────────────────┐
   │ PostgreSQL (Neon)│   documents · memberships · versions · share tokens
   └──────────────────┘
```

- The **Next.js app** owns document data, authentication, RBAC, versioning, sharing, and AI. It issues short-lived JWTs so the sync server can authorize a WebSocket connection (and mark viewers read-only) *without* a database round-trip.
- The **sync-server** (`sync-server/`) is a stateless Hocuspocus relay that fans out Yjs updates between connected clients. It stores nothing itself. See [`sync-server/README.md`](sync-server/README.md).

---

## Getting started

### Prerequisites

- Node.js 22+
- A PostgreSQL database (a free [Neon](https://neon.tech) project works well)
- A Google OAuth client (for sign-in) and a Google Gemini API key (for AI features)

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env.example .env         # then fill in the values below
npx auth secret              # generates AUTH_SECRET (or: openssl rand -base64 32)
```

Key variables (see [`.env.example`](.env.example) for the full list):

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` / `DIRECT_URL` | Postgres connection (pooled + direct) |
| `AUTH_SECRET` | Auth.js session encryption secret |
| `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET` | Google OAuth credentials |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Gemini API key for AI features |
| `NEXT_PUBLIC_SYNC_WS_URL` | WebSocket URL of the sync server |
| `SYNC_JWT_SECRET` | Shared secret — **must match** the sync-server's value |

### 3. Set up the database

```bash
npm run db:generate          # generate the Prisma client
npm run db:migrate           # apply migrations
```

### 4. Run

In one terminal, start the sync server:

```bash
cd sync-server
cp .env.example .env         # set SYNC_JWT_SECRET to match the app
npm install
npm run dev
```

In another, start the app:

```bash
npm run dev                  # http://localhost:3000
```

---

## Testing

```bash
npm test                     # Vitest unit tests (CRDT merge, RBAC, validation)
npm run test:coverage        # with coverage report
```

---

## CI/CD

GitHub Actions (`.github/workflows/ci.yml`) runs on every push to `main` and every PR:

- **App:** `npm ci` → type-check → unit tests (coverage) → `next build`.
- **Sync-server:** install → type-check.

Continuous deployment: **Vercel** auto-deploys the app, **Render** auto-deploys `sync-server/` (see [`render.yaml`](render.yaml)). Enable branch protection requiring these checks to gate merges.

---

## Project structure

```
.
├── src/
│   ├── app/              # Next.js App Router (pages + REST API routes)
│   ├── components/       # React components (Editor, DocShell, ShareMenu, …)
│   └── lib/              # Domain logic: rbac, services, versioning, validation, collab
├── prisma/               # Schema, migrations, and Postgres RLS policies
├── sync-server/          # Standalone Hocuspocus/Yjs WebSocket relay
├── tests/                # Vitest unit tests
└── public/               # Static assets + service worker (sw.js)
```

---

## Author

**Rahul Kumar**

- GitHub: [@amrahul14](https://github.com/amrahul14)
- LinkedIn: [rahul-kumar14](https://www.linkedin.com/in/rahul-kumar14/)
