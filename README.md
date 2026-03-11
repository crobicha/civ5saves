# Civ V Saves

A community platform for browsing, sharing, and discussing Civilization V save files.

## Architecture

```
Browser                          Next.js (App Router)              Infrastructure
─────────────────────────────────────────────────────────────────────────────────
parseCiv5Save(ArrayBuffer)  →   POST /api/saves                  PostgreSQL
  ↓ structured metadata          ├─ validate & re-parse           Cloudflare R2 / S3
  ↓ raw File                     ├─ uploadSaveFile() → R2
  ↓                              └─ INSERT INTO saves
  ↓
GET /saves/:id  ←  SSR page       GET /api/saves/:id
                                  ├─ comments, ratings (joined)
                                  └─ presigned download URL
```

Key design decision: **the .Civ5Save binary is parsed client-side** before upload.
The browser sends structured JSON metadata + the raw file in a single multipart POST.
The server re-parses to validate, then stores metadata in Postgres and the raw file in R2.

## Stack

| Layer    | Technology |
|----------|------------|
| Framework | Next.js 14 (App Router) |
| Database | PostgreSQL (`postgres` driver) |
| Auth | Auth.js v5 (GitHub + Google OAuth) |
| Storage | Cloudflare R2 or AWS S3 |
| Validation | Zod |
| Styling | Tailwind CSS |

## Getting started

### 1. Clone and install

```bash
git clone <repo>
cd civ5saves
npm install
```

### 2. Configure environment

```bash
cp .env.example .env.local
# Fill in DATABASE_URL, AUTH_*, STORAGE_* variables
```

### 3. Run database migrations

```bash
npm run db:migrate
```

### 4. Start development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

```
src/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/    Auth.js handlers
│   │   └── saves/
│   │       ├── route.ts           GET (list/filter) + POST (upload)
│   │       └── [id]/
│   │           ├── route.ts       GET (single) + DELETE
│   │           ├── comments/      GET + POST + DELETE
│   │           └── ratings/       GET + POST (upsert)
│   ├── saves/[id]/page.tsx        Save detail page (SSR)
│   ├── upload/page.tsx            Upload page
│   └── page.tsx                   Browse page (SSR with filters)
├── components/
│   ├── Nav.tsx                    Top navigation
│   ├── SaveCard.tsx               Save summary card
│   ├── FilterBar.tsx              Client-side filter controls
│   ├── UploadZone.tsx             Drag-and-drop upload with preview
│   ├── CommentThread.tsx          Comments with optimistic updates
│   ├── StarRating.tsx             Interactive 1-5 star rating
│   └── Pagination.tsx             URL-driven page links
├── lib/
│   ├── civ5parser.ts              Binary parser (browser + Node)
│   ├── db.ts                      Postgres connection pool
│   ├── storage.ts                 R2/S3 upload helpers
│   ├── auth.ts                    Auth.js config
│   └── queries.ts                 Typed DB query functions
└── types/index.ts                 Shared TypeScript interfaces
```

## API reference

### `GET /api/saves`
Query params: `civilization`, `difficulty`, `gameSpeed`, `mapType`, `aiCiv`, `search`, `page`, `sort`

### `POST /api/saves`
Multipart form: `file` (`.Civ5Save`)  
Auth required.

### `GET /api/saves/:id`
Returns save + presigned download URL.

### `DELETE /api/saves/:id`
Owner only.

### `GET/POST /api/saves/:id/comments`
POST body: `{ body: string }`  
Auth required to POST.

### `DELETE /api/saves/:id/comments?commentId=:id`
Owner only.

### `GET/POST /api/saves/:id/ratings`
POST body: `{ score: 1-5 }`  
Auth required to POST. Upserts (one rating per user per save).

## Deployment

The app is a standard Next.js application. Recommended:

- **Vercel** — zero-config Next.js hosting
- **Neon / Supabase** — serverless Postgres
- **Cloudflare R2** — S3-compatible object storage with no egress fees

Set all environment variables from `.env.example` in your hosting platform's dashboard.
