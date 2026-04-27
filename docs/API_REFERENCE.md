# AI Board Game Factory — API Reference

All routes are prefixed with `/api`. Authentication is via Clerk JWT (header: `Authorization: Bearer <token>`). Routes marked **🔒** require a valid session. Routes marked **🔑** additionally require `role = "admin"`.

---

## Health

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health` | — | Server health check |

---

## Projects

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects` | 🔒 | List all projects |
| POST | `/api/projects` | 🔒 | Create a project |
| GET | `/api/projects/:id` | 🔒 | Get a project by ID |
| PUT | `/api/projects/:id` | 🔒 | Update a project |
| DELETE | `/api/projects/:id` | 🔒 | Delete a project (cascade deletes all children) |

**Project fields:** `name`, `description`, `genre`, `player_count`, `target_duration`, `for_client`

---

## Entities

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/entities?projectId=` | 🔒 | List entities for a project |
| POST | `/api/entities` | 🔒 | Create an entity |
| PUT | `/api/entities/:id` | 🔒 | Update an entity |
| DELETE | `/api/entities/:id` | 🔒 | Delete an entity |
| POST | `/api/entities/:id/ai-enhance` | 🔒 | AI-enhance entity description |

**Entity types:** `Item`, `Faction`, `Location`, `Event`

---

## Properties

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/properties?entityId=` | 🔒 | List properties for an entity |
| POST | `/api/properties` | 🔒 | Create a property |
| PUT | `/api/properties/:id` | 🔒 | Update a property |
| DELETE | `/api/properties/:id` | 🔒 | Delete a property |

**Property fields:** `entityId`, `name`, `dataType`, `defaultValue`, `minValue`, `maxValue`, `unit`, `description`

---

## Rules

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/rules?projectId=` | 🔒 | List rules for a project |
| POST | `/api/rules` | 🔒 | Create a rule |
| PUT | `/api/rules/:id` | 🔒 | Update a rule |
| DELETE | `/api/rules/:id` | 🔒 | Delete a rule |
| POST | `/api/rules/:id/ai-enhance` | 🔒 | AI-enhance rule content |
| POST | `/api/rules/check-conflicts` | 🔒 | Check all rules for conflicts (Anthropic Haiku) |

---

## Players

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/players?projectId=` | 🔒 | List players for a project |
| POST | `/api/players` | 🔒 | Create a player |
| PUT | `/api/players/:id` | 🔒 | Update a player |
| DELETE | `/api/players/:id` | 🔒 | Delete a player |
| POST | `/api/players/:id/ai-enhance` | 🔒 | AI-enhance player description |
| POST | `/api/players/ai-generate` | 🔒 | Batch-generate player archetypes |

---

## Simulation

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/simulations` | 🔒 | Run a Monte Carlo simulation |
| GET | `/api/simulations?projectId=` | 🔒 | List simulation history |
| DELETE | `/api/simulations/:id` | 🔒 | Delete a simulation run |

**Response includes:** `percentile10`, `percentile50`, `percentile90`, `mean`, `stdDev`, `economyHealthScore`, `turnData`

---

## Assets

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/assets?projectId=` | 🔒 | List assets |
| POST | `/api/assets` | 🔒 | Create an asset |
| PUT | `/api/assets/:id` | 🔒 | Update an asset |
| DELETE | `/api/assets/:id` | 🔒 | Delete an asset |

---

## Export

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/export/:projectId/tabletop-simulator` | 🔒 | Export as Tabletop Simulator JSON |
| GET | `/api/export/:projectId/markdown` | 🔒 | Export as Markdown rulebook |

---

## Game Setup (AI Blueprint)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/projects/:id/game-setup/upload` | 🔒 | Upload PDF/TXT for AI analysis |
| POST | `/api/projects/:id/game-setup/url` | 🔒 | Fetch URL for AI analysis |
| POST | `/api/projects/:id/game-setup/blueprint` | 🔒 | Generate full AI game blueprint (SSE) |

---

## Research

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/research` | 🔒 | List research items |
| POST | `/api/projects/:id/research` | 🔒 | Create research item |
| PUT | `/api/projects/:id/research/:itemId` | 🔒 | Update research item |
| DELETE | `/api/projects/:id/research/:itemId` | 🔒 | Delete research item |
| POST | `/api/projects/:id/research/ai-generate` | 🔒 | AI-generate research notes |

---

## Analysis

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/analysis/balance` | 🔒 | Balance analysis (entity stat comparison) |
| GET | `/api/projects/:id/analysis/complexity` | 🔒 | Complexity score (0–100) |
| POST | `/api/projects/:id/analysis/simulate-playthrough` | 🔒 | AI narrative playthrough (SSE, Claude) |
| POST | `/api/projects/:id/analysis/press-kit/generate` | 🔒 | Generate press kit copy |
| GET | `/api/projects/:id/analysis/press-kit/generate` | 🔒 | Get press kit |
| POST | `/api/projects/:id/analysis/publisher-pitch/generate` | 🔒 | Generate publisher sell sheet |
| GET | `/api/projects/:id/analysis/publisher-pitch/generate` | 🔒 | Get publisher pitch |
| GET | `/api/projects/:id/analysis/publisher-pitch/print` | 🔒 | Print-ready publisher pitch |
| GET | `/api/projects/:id/analysis/changelog` | 🔒 | Get project changelog |
| GET | `/api/projects/:id/analysis/playtest-feedback` | 🔒 | Get all external feedback |
| POST | `/api/projects/:id/analysis/playtest-feedback` | — | Submit external feedback (public) |

---

## Notes (Design Chat)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/notes` | 🔒 | List notes |
| POST | `/api/projects/:id/notes` | 🔒 | Create note |
| PUT | `/api/projects/:id/notes/:noteId` | 🔒 | Update note |
| DELETE | `/api/projects/:id/notes/:noteId` | 🔒 | Delete note |
| POST | `/api/projects/:id/notes/chat` | 🔒 | Design AI chat (SSE) |

---

## Chat Message Persistence

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/chat/:type/messages` | 🔒 | Get chat history (`type`: `design` \| `overview`) |
| POST | `/api/projects/:id/chat/:type/messages` | 🔒 | Save a message |
| DELETE | `/api/projects/:id/chat/:type/messages` | 🔒 | Clear chat history |

---

## Overview Chat

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/projects/:id/overview-chat` | 🔒 | Overview AI chat (SSE, Claude) |

---

## Storyboard

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/storyboard` | 🔒 | List storyboard nodes |
| POST | `/api/projects/:id/storyboard` | 🔒 | Create node |
| PUT | `/api/projects/:id/storyboard/:nodeId` | 🔒 | Update node |
| DELETE | `/api/projects/:id/storyboard/:nodeId` | 🔒 | Delete node |
| POST | `/api/projects/:id/storyboard/ai-generate` | 🔒 | AI-generate storyboard nodes |

---

## Collaboration Tasks

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/collab-tasks` | 🔒 | List Kanban tasks |
| POST | `/api/projects/:id/collab-tasks` | 🔒 | Create task |
| PUT | `/api/projects/:id/collab-tasks/:taskId` | 🔒 | Update task |
| DELETE | `/api/projects/:id/collab-tasks/:taskId` | 🔒 | Delete task |

**Task statuses:** `todo`, `in-progress`, `review`, `done`  
**Task priorities:** `low`, `medium`, `high`

---

## Playtesting

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/projects/:id/playtest` | 🔒 | List playtest sessions |
| POST | `/api/projects/:id/playtest` | 🔒 | Create session |
| PUT | `/api/projects/:id/playtest/:sessionId` | 🔒 | Update session |
| DELETE | `/api/projects/:id/playtest/:sessionId` | 🔒 | Delete session |

---

## Kickstarter

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/projects/:id/kickstarter/generate` | 🔒 | Generate Kickstarter campaign copy |

---

## Account Settings

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/account/settings` | 🔒 | Get user's AI provider settings |
| PUT | `/api/account/settings` | 🔒 | Update provider, model, and API keys |

**Providers:** `anthropic`, `gemini`, `openai`, `xai`

---

## Admin

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/admin/users` | 🔑 | List all users |
| PUT | `/api/admin/users/:userId` | 🔑 | Update user role |
| DELETE | `/api/admin/users/:userId` | 🔑 | Remove a user |

---

## Direct AI Proxies

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/anthropic/messages` | 🔒 | Anthropic messages proxy |
| POST | `/api/openai/chat` | 🔒 | OpenAI chat proxy |
| POST | `/api/openai/images` | 🔒 | OpenAI image generation proxy |

---

## SSE Response Format

Streaming endpoints (`blueprint`, `simulate-playthrough`, `notes/chat`, `overview-chat`, asset description) send events as:

```
data: {"type":"chunk","content":"...text..."}
data: {"type":"done"}
data: {"type":"error","message":"..."}
```

Clients consume via `EventSource` or `fetch` + `ReadableStream`.
