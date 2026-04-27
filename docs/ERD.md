# AI Board Game Factory — Entity Relationship Diagram

## Mermaid ERD

```mermaid
erDiagram
    projects {
        serial id PK
        text name
        text description
        text genre
        text player_count
        text target_duration
        text for_client
        timestamp created_at
        timestamp updated_at
    }

    entities {
        serial id PK
        integer project_id FK
        text name
        text type
        text description
        text color
        timestamp created_at
        timestamp updated_at
    }

    properties {
        serial id PK
        integer entity_id FK
        text name
        text data_type
        text default_value
        text min_value
        text max_value
        text unit
        text description
        timestamp created_at
    }

    rules {
        serial id PK
        integer project_id FK
        text title
        text content
        text category
        integer priority
        timestamp created_at
        timestamp updated_at
    }

    players {
        serial id PK
        integer project_id FK
        text name
        text archetype
        text description
        jsonb starting_resources
        text victory_condition
        text special_ability
        text playstyle
        timestamp created_at
        timestamp updated_at
    }

    assets {
        serial id PK
        integer project_id FK
        integer entity_id
        text name
        text asset_type
        text description
        text flavor_text
        text image_data
        text image_prompt
        timestamp created_at
    }

    simulations {
        serial id PK
        integer project_id FK
        text label
        jsonb config
        real percentile_10
        real percentile_50
        real percentile_90
        real mean
        real std_dev
        real economy_health_score
        jsonb turn_data
        timestamp created_at
    }

    sandbox_messages {
        serial id PK
        integer project_id FK
        text role
        text content
        timestamp created_at
    }

    project_chat_messages {
        serial id PK
        integer project_id FK
        text user_id
        text chat_type
        text role
        text content
        timestamp created_at
    }

    research_items {
        serial id PK
        integer project_id FK
        text title
        text content
        text source_url
        text type
        jsonb tags
        timestamp created_at
    }

    notes {
        serial id PK
        integer project_id FK
        text title
        text content
        text color
        boolean pinned
        text topic
        boolean look_at_later
        timestamp created_at
        timestamp updated_at
    }

    players_archetypes {
        serial id PK
        integer project_id FK
        text name
        text archetype
    }

    collab_tasks {
        serial id PK
        integer project_id FK
        text title
        text description
        text status
        text priority
        text assignee
        text category
        text due_date
        timestamp created_at
        timestamp updated_at
    }

    playtest_sessions {
        serial id PK
        integer project_id FK
        text title
        text date
        integer player_count
        integer duration
        integer rating
        text notes
        jsonb issues
        jsonb positives
        jsonb suggestions
        timestamp created_at
    }

    playtest_feedback {
        serial id PK
        integer project_id FK
        text tester_name
        text session_code
        integer overall_rating
        integer fun_rating
        integer balance_rating
        integer clarity_rating
        text what_worked
        text what_didnt
        text suggestions
        boolean would_play
        timestamp created_at
    }

    project_files {
        serial id PK
        integer project_id FK
        text filename
        text file_type
        text source_url
        text extracted_text
        text summary
        timestamp created_at
    }

    change_log {
        serial id PK
        integer project_id FK
        text entity_type
        integer entity_id
        text action
        text description
        jsonb previous_value
        jsonb new_value
        text author
        timestamp created_at
    }

    storyboard_nodes {
        serial id PK
        integer project_id FK
        integer parent_id
        text title
        text content
        text status
        text type
        text linked_rule_title
        text color
        integer position
        timestamp created_at
        timestamp updated_at
    }

    app_users {
        serial id PK
        text clerk_id UK
        text email
        text first_name
        text last_name
        text role
        timestamp created_at
        timestamp updated_at
    }

    user_settings {
        serial id PK
        text user_id UK
        text provider
        text model
        text anthropic_api_key
        text openai_api_key
        text gemini_api_key
        text xai_api_key
        timestamp created_at
        timestamp updated_at
    }

    projects ||--o{ entities : "has"
    projects ||--o{ rules : "has"
    projects ||--o{ players : "has"
    projects ||--o{ assets : "has"
    projects ||--o{ simulations : "has"
    projects ||--o{ sandbox_messages : "has"
    projects ||--o{ project_chat_messages : "has"
    projects ||--o{ research_items : "has"
    projects ||--o{ notes : "has"
    projects ||--o{ collab_tasks : "has"
    projects ||--o{ playtest_sessions : "has"
    projects ||--o{ playtest_feedback : "has"
    projects ||--o{ project_files : "has"
    projects ||--o{ change_log : "has"
    projects ||--o{ storyboard_nodes : "has"

    entities ||--o{ properties : "has"
    entities ||--o{ assets : "optionally linked to"

    storyboard_nodes ||--o{ storyboard_nodes : "parent_id (self-ref)"
```

---

## Table Summaries

### Core Design Tables (all cascade-delete on project delete)

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| `projects` | Root record for each game design | name, genre, player_count, for_client |
| `entities` | Game objects (Item/Faction/Location/Event) | project_id, type, description, color |
| `properties` | Numeric/text stats per entity | entity_id, data_type, min/max/default |
| `rules` | Game rules library | project_id, title, content, category, priority |
| `players` | Player archetypes | project_id, archetype, starting_resources (JSONB), victory_condition |
| `assets` | Card art and descriptions | project_id, entity_id (optional), image_data, image_prompt |
| `simulations` | Monte Carlo run results | project_id, config (JSONB), P10/P50/P90, turn_data (JSONB) |

### Content & Research

| Table | Purpose |
|-------|---------|
| `research_items` | URLs, notes, AI-generated research (tagged) |
| `notes` | Sticky-note design journal (pinned, colored) |
| `project_files` | Uploaded PDFs/TXTs with extracted text |
| `storyboard_nodes` | Tree-based rule variant planning (self-referencing parent_id) |

### Collaboration & Process

| Table | Purpose |
|-------|---------|
| `collab_tasks` | Kanban task cards (todo/in-progress/review/done) |
| `change_log` | Auto-generated audit trail of all design changes |
| `playtest_sessions` | Internal playtest session logs |
| `playtest_feedback` | External tester feedback submissions (public URL) |

### AI Chat Persistence

| Table | Purpose |
|-------|---------|
| `sandbox_messages` | Rules Sandbox AI chat history |
| `project_chat_messages` | Design chat + Overview chat (distinguished by chat_type: "design"\|"overview") |

### User & Auth

| Table | Purpose |
|-------|---------|
| `app_users` | All provisioned users (synced from Clerk on each request) — role: "user"\|"admin" |
| `user_settings` | Per-user AI provider, model, and API key preferences |

---

## Cascade Delete Behavior

All project-scoped tables use `ON DELETE CASCADE` from `projects.id`. Deleting a project removes all entities, rules, players, assets, simulations, chat messages, files, tasks, research, notes, sessions, feedback, storyboard nodes, and changelog entries.

Properties cascade-delete from `entities.id`.

---

## Notable JSONB Columns

| Table.Column | Shape | Usage |
|---|---|---|
| `players.starting_resources` | `Record<string, number \| string>` | Key-value starting resource map per player |
| `simulations.config` | Free-form config object | Simulation input parameters |
| `simulations.turn_data` | Array of turn snapshots | Chart data for P10/P50/P90 bands |
| `playtest_sessions.issues` | `string[]` | List of issues noted in session |
| `playtest_sessions.positives` | `string[]` | List of positives noted |
| `playtest_sessions.suggestions` | `string[]` | List of suggestions |
| `research_items.tags` | `string[]` | Free-form tags for filtering |
| `change_log.previous_value` | Any | Before-state for audit trail |
| `change_log.new_value` | Any | After-state for audit trail |
