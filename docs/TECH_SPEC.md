# AI Board Game Factory — Technical Specification

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, TypeScript, Tailwind CSS v4, Shadcn UI |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL (Replit-provisioned), Drizzle ORM |
| Auth | Clerk (OpenID Connect / PKCE) |
| AI — Narrative | Anthropic SDK (Claude Haiku 4.5 / Sonnet 4.6) |
| AI — Analytical | OpenAI SDK (multi-provider: OpenAI, Gemini, xAI via compatible API) |
| AI — Images | OpenAI gpt-image-1 |
| Charts | Recharts |
| Streaming | Server-Sent Events (SSE) |
| File parsing | multer (upload), pdf-parse (text extraction), node-fetch (URL fetch) |
| Monorepo | pnpm workspaces |
| Schema validation | Drizzle-Zod + Zod v4 |
| API client codegen | Orval (React Query hooks + Zod schemas from OpenAPI spec) |

---

## Monorepo Structure

```
/
├── artifacts/
│   ├── api-server/          # Express API (port from $PORT env)
│   └── board-game-factory/  # React + Vite frontend
├── lib/
│   ├── db/                  # Drizzle ORM schema + migrations
│   ├── api-spec/            # OpenAPI YAML spec
│   ├── api-client-react/    # Orval-generated React Query hooks
│   ├── api-zod/             # Orval-generated Zod schemas
│   ├── integrations-anthropic-ai/    # Anthropic client wrapper
│   └── integrations-openai-ai-server/ # OpenAI client + image generation
└── scripts/
    └── post-merge.sh        # Runs DB push after task merges
```

---

## API Server

**Entry:** `artifacts/api-server/src/index.ts`  
**App config:** `artifacts/api-server/src/app.ts`  
**Build:** esbuild via `build.mjs` (pdf-parse externalized to avoid DOMMatrix crash)

### Middleware
- `express.json()` — body parsing
- `clerkProxyMiddleware` — validates Clerk JWT, attaches `req.auth`
- User auto-sync — on every authenticated request, upserts user into `app_users` via Clerk API
- `multer` — multipart file upload for PDF/TXT

### Route Modules

| Module | Base Path | Description |
|--------|-----------|-------------|
| health | `GET /health` | Health check |
| projects | `/api/projects` | Project CRUD |
| entities | `/api/entities` | Entity CRUD + AI enhance |
| properties | `/api/properties` | Property CRUD |
| rules | `/api/rules` | Rules CRUD + AI enhance + conflict check |
| players | `/api/players` | Player CRUD + AI enhance |
| simulation | `/api/simulations` | Monte Carlo simulation run + history |
| assets | `/api/assets` | Asset CRUD |
| export | `/api/export` | Tabletop Simulator JSON + Markdown rulebook |
| anthropic-routes | `/api/anthropic` | Direct Anthropic SSE proxy |
| openai-routes | `/api/openai` | Direct OpenAI proxy |
| game-setup | `/api/projects/:id/game-setup` | PDF/URL upload + AI blueprint SSE |
| research | `/api/projects/:id/research` | Research item CRUD + AI generate |
| kickstarter | `/api/projects/:id/kickstarter` | Kickstarter + Press Kit generation |
| analysis | `/api/projects/:id/analysis` | Balance analysis, complexity score, conflict check, simulate-playthrough, press-kit, publisher-pitch, changelog |
| notes | `/api/projects/:id/notes` | Notes CRUD + AI chat (design chat) |
| storyboard | `/api/projects/:id/storyboard` | Storyboard node CRUD + AI generate |
| overview-chat | `/api/projects/:id/overview-chat` | Overview chat SSE |
| collab-tasks | `/api/projects/:id/collab-tasks` | Kanban task CRUD |
| playtest | `/api/projects/:id/playtest` | Playtest session CRUD + feedback |
| account | `/api/account/settings` | User AI provider settings GET/PUT |
| admin | `/api/admin/users` | Admin user management (requires admin role) |
| chat-messages | `/api/projects/:id/chat/:type/messages` | Persistent chat history GET/POST/DELETE |

### AI Provider System (`artifacts/api-server/src/lib/ai-provider.ts`)

```
getSystemAIConfig()
  Priority: Replit OpenAI integration → ANTHROPIC_API_KEY → OPENAI_API_KEY

getNarrativeAIConfig()
  Always Claude. Falls back to getSystemAIConfig() if no Anthropic key.

getUserAIConfig(userId)
  Loads user's provider/model/key from user_settings table.
  Falls back to getSystemAIConfig() if no user settings found.

streamAI(config, messages, onChunk, options)
  Anthropic SDK for anthropic provider.
  OpenAI SDK with baseURL for gemini / xai / openai providers.

callAI(config, messages, options)
  Same routing, non-streaming.
```

**Supported providers and models:**

| Provider | Models |
|----------|--------|
| anthropic | claude-haiku-4-5, claude-sonnet-4-6, claude-opus-4-7 |
| gemini | gemini-2.0-flash, gemini-2.5-pro |
| openai | gpt-4o-mini, gpt-4o |
| xai | grok-3-mini, grok-3 |

---

## Frontend

**Entry:** `artifacts/board-game-factory/src/main.tsx`  
**Router:** `artifacts/board-game-factory/src/App.tsx` (React Router v6)

### Pages

| Path | Component | Auth |
|------|-----------|------|
| `/` | `dashboard.tsx` | Required |
| `/projects/:id` | `project-workspace.tsx` | Required |
| `/account` | `account.tsx` | Required |
| `/admin` | `admin.tsx` | Required + admin role |
| `/changelog` | `changelog.tsx` | Required |
| `/feedback/:projectId` | `feedback-page.tsx` | Public |
| `*` | `not-found.tsx` | — |

### Workspace Tabs (project-workspace.tsx)

| Tab | Component |
|-----|-----------|
| Overview | `overview-tab.tsx` |
| Research | `research-tab.tsx` |
| Ontology | `ontology-tab.tsx` |
| Players | `players-tab.tsx` |
| Rules Sandbox | `rules-tab.tsx` |
| Simulator | `simulator-tab.tsx` |
| Assets | `assets-tab.tsx` |
| Playtesting | `playtest-tab.tsx` |
| Tasks | `collaboration-tab.tsx` |
| Balance | `balance-tab.tsx` |
| Export | `export-tab.tsx` |
| Notes / Design Chat | `chat-tab.tsx` + `notes-tab.tsx` |
| Storyboard | `storyboard-tab.tsx` |

### Shared Utilities

- `artifacts/board-game-factory/src/lib/markdown.ts` — shared markdown renderer used in all AI chat views. Handles: headers, bold/italic, bullet/ordered lists, inline code, fenced code blocks, blockquotes, paragraphs.

### Data Fetching
- React Query for all server state
- Orval-generated hooks from OpenAPI spec for core CRUD
- Direct `fetch()` to `/api` for newer routes not yet in OpenAPI spec
- `queryClient.invalidateQueries` on all mutations for cache consistency

### Streaming (SSE)
- Native `EventSource` / `fetch` with `ReadableStream` for SSE endpoints
- Used in: game-setup blueprint, simulator playthrough, assets card description, overview chat, notes AI chat

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string (auto-provisioned) |
| `SESSION_SECRET` | Yes | Express session secret |
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key for narrative AI |
| `AI_INTEGRATIONS_OPENAI_API_KEY` | Yes (prod) | Replit OpenAI integration key |
| `AI_INTEGRATIONS_OPENAI_BASE_URL` | Yes (prod) | Replit OpenAI integration base URL |
| `CLERK_SECRET_KEY` | Yes | Clerk backend secret |
| `CLERK_PUBLISHABLE_KEY` | Yes | Clerk frontend publishable key |
| `VITE_CLERK_PUBLISHABLE_KEY` | Yes | Clerk key for Vite frontend |

---

## Development Commands

```bash
# Start API server (dev, with hot reload)
pnpm --filter @workspace/api-server run dev

# Start frontend (dev, with HMR)
pnpm --filter @workspace/board-game-factory run dev

# Push DB schema changes
pnpm --filter @workspace/db run push

# Regenerate API client from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen

# Build API server (esbuild, production)
pnpm --filter @workspace/api-server run build
```

---

## Key Architectural Decisions

1. **pdf-parse externalized in esbuild** — avoids a DOMMatrix crash from the browser-API dependency; loaded via `createRequire` at runtime.
2. **SSE for AI streaming** — all long-form AI responses stream via Server-Sent Events so the UI feels responsive.
3. **Dual AI routing** — narrative tasks always use Claude for consistent creative quality; analytical tasks use the user's configured provider for cost control.
4. **OpenAPI + codegen** — core CRUD routes are spec-first (OpenAPI → Orval → React Query hooks + Zod). Newer routes use direct fetch to avoid codegen overhead during active development.
5. **Clerk auto-sync middleware** — rather than syncing on login only, every authenticated request upserts the user, so the `app_users` table stays current with Clerk data automatically.
6. **Dark mode via class** — `class="dark"` is set on `<html>` at mount; Tailwind v4 uses `@custom-variant dark` for all dark mode styles.
