# Personal CRM — Phased Development Plan

> Project: 359-personal-crm · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The database design adopts **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** as the primary schema, with a JSONB `custom_fields` escape hatch borrowed from Suggestion 2 to absorb arbitrary user-defined fields without migrations.

The product is an **open-source, AI-native personal CRM**: a self-hostable relationship manager for individuals that tracks contacts, life events, and interactions, drives keep-in-touch reminders, and layers AI on top (contextual reconnect prompts, enrichment, meeting briefs). It is positioned against Monica (open source, no AI), Folk/Dex/Clay/Orvo (proprietary AI SaaS). The differentiators are: open-source + AI-native, CardDAV sync (a gap even in Monica), a published MCP server (no incumbent has one), and equal depth across personal and professional relationships.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | LLM/AI is central (enrichment, reconnect drafts, meeting briefs, MCP). Python has the richest LLM, OAuth-client, and vCard/iCalendar library ecosystem. The domain is not latency-critical. |
| API framework | **FastAPI** | Native OpenAPI 3.1 generation (required by `standards.md`), Pydantic v2 request/response validation against JSON Schema 2020-12, async support for sync/LLM I/O, first-class dependency injection for auth. |
| ORM / DB toolkit | **SQLAlchemy 2.0 + Alembic** | Mature, typed (2.0 style), supports both Postgres and SQLite (zero-ops self-host MVP), Alembic gives versioned migrations the schema requires. |
| Database (production) | **PostgreSQL 16** | The Suggestion 1 schema uses `UUID`, `JSONB`, GIN full-text indexes, partial indexes, partitioning, `INET`, and `TEXT[]` — all Postgres features. |
| Database (self-host lite) | **SQLite (degraded mode)** | A single-user Docker deploy can run on SQLite; Postgres-specific features (GIN FTS, partitioning) degrade to LIKE search and plain tables. Selected via `DATABASE_URL`. |
| Task queue | **Celery + Redis** | Email/calendar sync, enrichment, LLM calls, and reminder generation are async and long-running. Celery beat drives the nightly reminder/health-score recompute. Redis doubles as cache and rate-limit store. |
| LLM access | **Anthropic SDK (Claude) via a provider abstraction** | AI is the differentiator; the abstraction (`LLMClient` protocol) keeps OpenAI/local models swappable for self-hosters. Prompt caching enabled. |
| Auth | **OAuth 2.1 / OIDC (Authlib) + JWT (PyJWT)** | `standards.md` mandates OAuth 2.1 (PKCE, refresh rotation) for Google/Microsoft/LinkedIn and OIDC for social sign-in; JWT (RFC 7519) for sessions and personal API tokens à la Monica. |
| Contact format | **vobject / icalendar libs (RFC 6350 vCard 4.0, RFC 5545 iCalendar)** | Direct property↔column mapping for import/export and the CardDAV server. |
| CardDAV server | **radicale-style WebDAV handlers (custom, built on Starlette routes)** | RFC 6352/6764 — the key interoperability differentiator. Serves the `contacts` table as vCards. |
| Frontend (web) | **Next.js 15 (React, TypeScript) + Tailwind + shadcn/ui** | Dashboard + contact timeline UI; server components for fast loads; PWA-capable for offline. Talks only to the REST API. |
| Mobile | **Expo (React Native, TypeScript)** | Mobile-first is a stated requirement and gap in incumbents; Expo shares TS models with web, supports offline (SQLite/WatermelonDB) and background sync. Deferred to a late phase. |
| MCP server | **`mcp` Python SDK (stdio + streamable HTTP)** | Exposes contact/interaction/reminder tools to Claude, Cursor, Zed — the AI-native distribution advantage from `standards.md`. |
| Containerisation | **Docker + docker-compose** | Self-hosting parity with Monica; compose bundles app, Postgres, Redis, worker. |
| Testing | **pytest + pytest-asyncio + httpx.AsyncClient + factory_boy + respx** | Unit + API integration; `respx` mocks outbound HTTP (Google/Microsoft/LLM); testcontainers-postgres for real-DB integration. |
| Code quality | **ruff (lint+format) + mypy (strict) + pre-commit** | Standard, fast, enforces typed code. |
| Package manager | **uv** | Fast, lockfile-based, reproducible Docker builds. |
| Error format | **RFC 7807 Problem Details** | Mandated by `standards.md`; one FastAPI exception handler emits `application/problem+json`. |
| Secrets / token storage | **Encrypted at rest (Fernet / libsodium), referenced via `oauth_token_ref`** | OAuth tokens never stored in plaintext; supports ISO 27701 / GDPR posture. |

### Project Structure

```
personal-crm/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── README.md
├── openapi.json                # generated, committed for SDK consumers
├── migrations/                 # Alembic
│   └── versions/
├── src/
│   └── personal_crm/
│       ├── main.py             # FastAPI app factory, exception handlers, routers
│       ├── config.py           # Pydantic Settings (env-driven)
│       ├── db.py               # engine, session, Base
│       ├── deps.py             # FastAPI dependencies (current_user, db session)
│       ├── errors.py           # RFC 7807 problem types + handlers
│       ├── models/             # SQLAlchemy ORM models (one file per entity group)
│       │   ├── user.py
│       │   ├── contact.py      # contact, tag, group, junctions
│       │   ├── interaction.py
│       │   ├── life_event.py
│       │   ├── reminder.py
│       │   ├── integration.py  # connected_accounts
│       │   ├── enrichment.py   # enrichment_log
│       │   ├── ai.py           # ai_insights
│       │   └── audit.py
│       ├── schemas/            # Pydantic v2 request/response models
│       ├── api/                # FastAPI routers, one per resource
│       │   ├── auth.py
│       │   ├── contacts.py
│       │   ├── interactions.py
│       │   ├── life_events.py
│       │   ├── reminders.py
│       │   ├── tags_groups.py
│       │   ├── imports.py
│       │   ├── integrations.py
│       │   ├── ai.py
│       │   └── health.py
│       ├── services/           # business logic (framework-agnostic)
│       │   ├── contacts.py
│       │   ├── reminders.py    # cadence engine
│       │   ├── health_score.py
│       │   ├── dedup.py
│       │   ├── timeline.py
│       │   └── audit.py
│       ├── integrations/       # external systems
│       │   ├── oauth.py        # Authlib client registry
│       │   ├── google.py       # People + Gmail + Calendar
│       │   ├── microsoft.py    # Graph contacts/mail/calendar
│       │   ├── linkedin.py     # optional, best-effort
│       │   └── crypto.py       # token encryption
│       ├── vcard/              # RFC 6350 mapping + CardDAV server
│       │   ├── mapping.py
│       │   └── carddav.py
│       ├── ai/                 # LLM layer
│       │   ├── client.py       # LLMClient protocol + Anthropic impl
│       │   ├── prompts.py      # prompt templates
│       │   ├── enrichment.py
│       │   ├── reconnect.py
│       │   ├── meeting_prep.py
│       │   └── usage.py        # token accounting
│       ├── tasks/              # Celery tasks + beat schedule
│       │   ├── celery_app.py
│       │   ├── reminders.py
│       │   ├── sync.py
│       │   └── ai.py
│       └── mcp/                # MCP server
│           └── server.py
├── web/                        # Next.js app (Phase 9)
├── mobile/                     # Expo app (Phase 11)
└── tests/
    ├── conftest.py
    ├── factories.py
    ├── fixtures/               # sample vCard, .ics, Gmail/Graph JSON payloads
    ├── unit/
    ├── integration/
    └── e2e/
```

Grouping is by concern (models, schemas, api, services, integrations, ai, tasks) so every phase adds files without restructuring.

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish a runnable, typed, tested skeleton: configuration, database connection, migration tooling, error handling, the app factory, and CI-grade quality gates. After this phase the app boots, `/health` responds, an empty migration runs, and the test+lint+typecheck pipeline is green — every later phase plugs into this scaffolding.

### Tasks

#### 1.1 — Project scaffolding & tooling
**What**: Initialise the repo with `uv`, `pyproject.toml`, ruff, mypy (strict), pre-commit, and the directory tree above.

**Design**:
- `pyproject.toml` declares deps: `fastapi`, `uvicorn[standard]`, `sqlalchemy>=2`, `alembic`, `pydantic>=2`, `pydantic-settings`, `psycopg[binary]`, `redis`, `celery`, `authlib`, `pyjwt`, `cryptography`, `anthropic`, `vobject`, `icalendar`, `python-multipart`, `httpx`.
- Dev deps: `pytest`, `pytest-asyncio`, `httpx`, `respx`, `factory_boy`, `mypy`, `ruff`, `pre-commit`, `testcontainers[postgres]`.
- ruff config: line length 100, select `E,F,I,UP,B,SIM`; mypy `strict = true`.

**Testing**:
- `Unit: import personal_crm — module imports without error.`
- `Tooling: ruff check . exits 0; mypy src exits 0` (run in CI).

#### 1.2 — Configuration via Pydantic Settings
**What**: Central typed config loaded from environment.

**Design**:
```python
class Settings(BaseSettings):
    database_url: str = "sqlite+pysqlite:///./dev.db"
    redis_url: str = "redis://localhost:6379/0"
    jwt_secret: str
    token_encryption_key: str            # base64 32-byte Fernet key
    anthropic_api_key: str | None = None
    llm_model: str = "claude-opus-4-8"
    google_client_id: str | None = None
    google_client_secret: str | None = None
    ms_client_id: str | None = None
    ms_client_secret: str | None = None
    base_url: str = "http://localhost:8000"
    default_reminder_cadence_days: int = 30
    model_config = SettingsConfigDict(env_file=".env", env_prefix="PCRM_")

@lru_cache
def get_settings() -> Settings: ...
```
`.env.example` documents every variable.

**Testing**:
- `Unit: env with all required vars → Settings populated, defaults applied.`
- `Unit: missing jwt_secret → ValidationError naming jwt_secret.`
- `Unit: get_settings() is cached (same object on repeat call).`

#### 1.3 — Database engine, session, declarative Base
**What**: SQLAlchemy 2.0 engine/session factory plus a `db_session` FastAPI dependency.

**Design**:
- `db.py` exposes `engine`, `SessionLocal`, `class Base(DeclarativeBase)`, and `get_db()` generator dependency.
- A `dialect_is_postgres()` helper gates Postgres-only DDL (GIN/partitioning) so SQLite degrades gracefully.

**Testing**:
- `Unit: get_db yields a session and closes it after the request (context exit).`
- `Integration (sqlite): create_all on empty Base → no tables yet (Base empty until Phase 2).`

#### 1.4 — App factory, health endpoint, RFC 7807 errors
**What**: `create_app()` builds the FastAPI app, registers routers, and installs the problem-details exception handlers.

**Design**:
```python
# errors.py
class ProblemException(Exception):
    def __init__(self, status: int, title: str, detail: str | None = None,
                 type_: str = "about:blank", **ext): ...
# handler returns JSONResponse(media_type="application/problem+json",
#   content={"type","title","status","detail", **extensions})
```
- `GET /health` → `{"status":"ok","version": <pkg version>}`.
- A catch-all handler maps `RequestValidationError` to a 422 problem document listing field errors under an `errors` extension.

**Testing**:
- `Integration: GET /health → 200, {"status":"ok"}.`
- `Integration: raising ProblemException(404,"Not Found") → 404, content-type application/problem+json, body has type/title/status.`
- `Integration: POST with invalid body to a stub route → 422 problem+json with errors[].`

#### 1.5 — Alembic wired to Base metadata
**What**: Migration tooling that autogenerates from ORM models.

**Design**: `alembic/env.py` imports `Base.metadata`; `alembic.ini` reads `DATABASE_URL` from env. An initial empty revision is created.

**Testing**:
- `Integration: alembic upgrade head on empty DB succeeds.`
- `Integration: alembic downgrade base then upgrade head is idempotent.`

### Definition of Done
App boots, `/health` 200s, migrations run up/down, ruff+mypy+pytest all green, Docker image builds.

---

## Phase 2: Data Model & Migrations

### Purpose
Implement the full Suggestion 1 schema as SQLAlchemy models and a generated migration. This is the backbone every feature reads/writes. After this phase the database has all 14 tables (plus a `custom_fields JSONB` column on contacts), with indexes and check constraints in place.

### Tasks

#### 2.1 — Core ORM models
**What**: Translate every table from `data-model-suggestion-1.md` into typed SQLAlchemy 2.0 models.

**Design**:
- Models: `User`, `Contact`, `Tag`, `ContactTag`, `Group`, `ContactGroup`, `Interaction`, `LifeEvent`, `Reminder`, `ConnectedAccount`, `EnrichmentLog`, `AIInsight`, `AuditLog`.
- Enumerated CHECK constraints (`relationship_type`, `interaction_type`, `event_type`, `reminder_type`, `status`, `mood`, `source`, `provider`, `insight_type`, `actor_type`, `enrichment_source`) implemented as `Enum` types / `CheckConstraint`.
- Add to `contacts`: `custom_fields: Mapped[dict] = mapped_column(JSONB, default=dict)` (Suggestion 2 escape hatch) so arbitrary user fields need no migration.
- All UUID PKs via `server_default=text("gen_random_uuid()")` on Postgres, Python-side `uuid4` default on SQLite.
- `relationship_score` 0–100 check; `last_interaction_at` nullable.

**Testing**:
- `Unit: instantiate Contact(display_name="X", user_id=...) → valid; missing display_name → IntegrityError on flush.`
- `Unit: relationship_score = 150 → CheckConstraint violation (Postgres) / app-level validation (SQLite).`
- `Unit: contact.custom_fields defaults to {} and round-trips a dict.`

#### 2.2 — Indexes, full-text search, partitioning (Postgres-aware)
**What**: Create the partial, GIN, and composite indexes from the suggestion; degrade on SQLite.

**Design**:
- GIN full-text index on `to_tsvector(first||last||company)` for Postgres; on SQLite register a `display_name`/`company` btree index and a service-level `LIKE` search.
- Partial indexes: `idx_reminders_user_due WHERE status='pending'`, `idx_life_events_upcoming WHERE event_date >= CURRENT_DATE`, `idx_enrichment_pending`, `idx_insights_unread`.
- `audit_log` range-partitioned by `created_at` on Postgres; plain table on SQLite.

**Testing**:
- `Integration (testcontainers-postgres): alembic upgrade head → all 14 tables + indexes present (query pg_indexes).`
- `Integration (sqlite): upgrade head → tables present, Postgres-only DDL skipped, no error.`

#### 2.3 — Generated migration & seed factories
**What**: Autogenerate the migration; build `factory_boy` factories for tests.

**Design**: `tests/factories.py` provides `UserFactory`, `ContactFactory`, `InteractionFactory`, `LifeEventFactory`, `ReminderFactory` with sane defaults and SubFactory wiring.

**Testing**:
- `Integration: ContactFactory.create() persists and reloads with FK to a User.`
- `Integration: cascade — deleting a Contact removes its contact_tags rows (ON DELETE CASCADE).`

### Definition of Done
All tables/indexes created by one migration on both Postgres and SQLite; factories produce valid graphs; migration is reversible.

---

## Phase 3: Authentication & User Accounts

### Purpose
Gate the API behind authenticated users and issue tokens. Every later resource is scoped to `current_user.id` (enforcing OWASP A01 Broken Access Control). After this phase a user can register, log in, obtain a JWT, mint personal API tokens, and exercise their GDPR rights.

### Tasks

#### 3.1 — Email/password registration & login, JWT sessions
**What**: Local auth issuing short-lived access + refresh JWTs.

**Design**:
- `POST /auth/register` `{email, password, display_name}` → 201 user; password hashed with `argon2` (NIST SP 800-63B: no composition rules, length floor 12).
- `POST /auth/login` → `{access_token, refresh_token, token_type:"bearer"}`. Access TTL 30 min, refresh TTL 30 days with rotation.
- `POST /auth/refresh` rotates refresh token; old refresh is revoked (stored jti denylist in Redis).
- JWT claims: `sub` (user id), `exp`, `iat`, `jti`, `scope`.

**Testing**:
- `Integration: register then login → 200 with tokens; password not echoed.`
- `Integration: login wrong password → 401 problem+json, generic message.`
- `Integration: refresh with rotated (old) token → 401.`
- `Unit: password "short" (<12) → validation error.`

#### 3.2 — `current_user` dependency & scoping
**What**: A dependency that decodes the bearer token and loads the user, used by every protected route.

**Design**:
```python
async def current_user(authorization: str = Header(...),
                       db: Session = Depends(get_db)) -> User: ...
# 401 if missing/expired/denylisted; loads User or 401.
```
Service-layer queries always filter `.where(Contact.user_id == user.id)`.

**Testing**:
- `Integration: protected route without Authorization → 401.`
- `Integration: user A token requesting user B's contact → 404 (not 403, to avoid existence leak).`

#### 3.3 — Personal API tokens
**What**: Long-lived bearer tokens for the REST API and MCP server (Monica-style).

**Design**: `POST /auth/tokens` `{name, scopes[]}` → returns the raw token **once**; stored as a hash. `GET /auth/tokens` lists (name, scopes, last_used_at, prefix); `DELETE /auth/tokens/{id}` revokes.

**Testing**:
- `Integration: create token → 201, raw value returned once; subsequent GET shows only prefix.`
- `Integration: request with personal token → authenticated as owner.`
- `Integration: revoked token → 401.`

#### 3.4 — OIDC social sign-in (Google, Microsoft)
**What**: Sign in with Google/Microsoft accounts via Authlib OIDC.

**Design**: `GET /auth/oidc/{provider}/start` → redirect with PKCE; `GET /auth/oidc/{provider}/callback` → upsert user by verified email, set `auth_provider`, issue JWTs.

**Testing**:
- `Integration (mocked OIDC discovery+token via respx): callback with valid code → user upserted, tokens issued.`
- `Integration: callback with mismatched state → 400 problem+json.`

#### 3.5 — GDPR data-subject endpoints
**What**: Export and erasure for the authenticated user.

**Design**: `GET /me/export` → JSON (and vCard bundle) of all the user's data; `DELETE /me` → cascade delete with audit entry. Both write `audit_log` rows.

**Testing**:
- `Integration: export → JSON includes contacts, interactions, reminders for that user only.`
- `Integration: DELETE /me → user and all owned rows gone; audit row written before deletion.`

### Definition of Done
Auth flows (local, personal token, OIDC) work; every protected route enforces ownership; GDPR export/erase function; tokens encrypted/hashed at rest.

---

## Phase 4: Contacts, Tags, Groups (Core CRUD)

### Purpose
Deliver the heart of the product: contact profiles with notes, custom fields, relationship labels, tags, and groups. This is the minimum that makes the app useful and underpins every other feature.

### Tasks

#### 4.1 — Contact CRUD with custom fields & filtering
**What**: Full CRUD plus list filtering/sorting/pagination.

**Design**:
- `POST /contacts`, `GET /contacts/{id}`, `PATCH /contacts/{id}`, `DELETE /contacts/{id}` (soft via `is_archived` unless `?hard=true`).
- `GET /contacts?query=&tag=&group=&relationship_type=&starred=&sort=last_interaction_at&page=&limit=` (limit default 25, max 100 per Monica convention). Response wraps `data[]` + `meta{page,limit,total}` (JSON:API-style).
- `ContactCreate`/`ContactRead` Pydantic schemas; `custom_fields: dict[str, Any]`.
- Search uses Postgres FTS GIN index where available, `LIKE` on SQLite.

**Testing**:
- `Integration: create contact → 201 with id; GET returns it.`
- `Integration: PATCH custom_fields → merged, not replaced.`
- `Integration: list filter by relationship_type='family' → only family contacts.`
- `Integration: search query='acme' → contacts whose company matches.`
- `Integration: limit=500 → clamped to 100.`

#### 4.2 — Tags & contact-tag assignment
**What**: CRUD tags and attach/detach to contacts.

**Design**: `POST /tags`, `GET /tags`, `DELETE /tags/{id}`; `PUT /contacts/{id}/tags` (replace set) and `POST/DELETE /contacts/{id}/tags/{tag_id}`. `UNIQUE(user_id,name)` enforced.

**Testing**:
- `Integration: duplicate tag name for same user → 409 problem+json.`
- `Integration: attach tag then list contacts?tag=... → contact appears.`
- `Integration: delete tag → contact_tags rows cascade-removed.`

#### 4.3 — Groups & membership
**What**: Contextual groups (work, family, university…) with membership.

**Design**: mirror tags: `POST /groups`, membership endpoints, `group_type` enum.

**Testing**:
- `Integration: add contact to group, list group members → contact present.`
- `Integration: filter contacts?group=<id> → returns members only.`

#### 4.4 — Audit logging service
**What**: Record create/update/delete on contacts and related entities.

**Design**: `services/audit.py:record(actor_type, action, entity_type, entity_id, changes, request_meta)` called from contact/interaction/reminder mutations; `changes_json` stores a field-level diff.

**Testing**:
- `Integration: PATCH contact name → audit row with action='update', changes_json shows old→new name.`

### Definition of Done
Contacts/tags/groups CRUD complete with ownership scoping, filtering, pagination, custom fields, and audit trail; endpoints appear in OpenAPI.

---

## Phase 5: Interactions, Life Events & the Reminder/Health Engine

### Purpose
Ship the relationship-maintenance core: log interactions, track life events, and run the keep-in-touch cadence engine plus relationship health scoring. This is the primary value proposition (the "reconnect before connections go cold" promise) and the foundation the AI layer builds on.

### Tasks

#### 5.1 — Interaction logging
**What**: CRUD interactions; updating an interaction maintains `contacts.last_interaction_at`.

**Design**:
- `POST /contacts/{id}/interactions` `{interaction_type, occurred_at, duration_minutes?, location?, subject?, notes?, mood?}` with `source='manual'`.
- On create/update/delete, recompute `contacts.last_interaction_at = MAX(occurred_at)` for that contact (service `contacts.touch_last_interaction`).
- `GET /contacts/{id}/interactions?limit=&before=` paginated newest-first.

**Testing**:
- `Integration: log interaction occurred_at=now → contact.last_interaction_at updated.`
- `Integration: log older interaction after a newer one → last_interaction_at unchanged.`
- `Integration: delete the latest interaction → last_interaction_at recomputed to next newest.`
- `Unit: mood='angry' (not in enum) → validation error.`

#### 5.2 — Life events with recurrence
**What**: CRUD life events; recurring events (birthday/anniversary) use iCalendar RRULE.

**Design**:
- `POST /contacts/{id}/life-events` `{event_type, title, event_date, is_recurring, recurrence_rule?, reminder_days_before}`.
- Recurrence parsed with `dateutil.rrule` from `recurrence_rule` (RFC 5545). Birthdays auto-set `FREQ=YEARLY`.
- `GET /life-events/upcoming?within_days=30` aggregates across all contacts using the upcoming partial index.

**Testing**:
- `Unit: birthday 1990-06-15 with FREQ=YEARLY → next occurrence computed correctly across year boundary.`
- `Integration: upcoming?within_days=30 → events within window only, ordered by next occurrence.`

#### 5.3 — Reminder cadence engine
**What**: Generate keep-in-touch and event-based reminders.

**Design**:
- Per-contact effective cadence = `contact.reminder_cadence_days ?? user.default_reminder_cadence_days`.
- `services/reminders.py:generate_due_reminders(user)`:
  1. For each non-archived contact with a cadence, if `now - last_interaction_at > cadence` and no open `keep_in_touch` reminder exists, create one due today.
  2. For each upcoming life event, if `event_date - reminder_days_before <= today` and no open reminder, create a `life_event` reminder linked via `life_event_id`.
- Reminder lifecycle state machine: `pending → snoozed → pending` (on snooze expiry) `→ completed | dismissed`. `POST /reminders/{id}/complete|snooze|dismiss`. Completing a `keep_in_touch` reminder optionally creates an interaction.
- `GET /reminders?status=pending&overdue=true` uses the partial index.

**Testing**:
- `Unit: contact last contacted 40 days ago, cadence 30 → one keep_in_touch reminder generated.`
- `Unit: same contact run twice → no duplicate (idempotent on open reminder).`
- `Unit: life event in 5 days, reminder_days_before=7 → reminder created today.`
- `Integration: snooze reminder until tomorrow → status='snoozed', excluded from today's due list; after snoozed_until passes → reappears pending.`
- `Integration: complete keep_in_touch with create_interaction=true → interaction logged, last_interaction_at bumped.`

#### 5.4 — Relationship health score
**What**: Compute a 0–100 score per contact from interaction frequency vs. target cadence.

**Design**:
```
recency_ratio = clamp(days_since_last / cadence_days, 0..2)
freq_90d      = interactions in last 90 days
score = round(100 * (0.6 * (1 - recency_ratio/2) + 0.4 * min(freq_90d/expected_90d, 1)))
expected_90d  = 90 / cadence_days
```
`services/health_score.py:recompute(user)` writes `contacts.relationship_score`. `GET /contacts/at-risk` returns contacts where `days_since_last > cadence` ordered by overdue amount (the "Relationships at risk" query from the data model).

**Testing**:
- `Unit: contacted yesterday, cadence 30, 6 interactions/90d → score ≈ high (>80).`
- `Unit: last contact 120 days ago, cadence 30 → recency_ratio capped at 2, score low (<25).`
- `Unit: never contacted (last_interaction_at NULL) → score 0, appears in at-risk.`
- `Integration: GET /contacts/at-risk → only overdue contacts, ordered by most overdue.`

#### 5.5 — Dashboard summary endpoint & timeline
**What**: One call powering the home screen; one call for a contact's merged timeline.

**Design**:
- `GET /dashboard` → `{overdue_reminders[], upcoming_events[], at_risk_contacts[], recent_interactions[]}`.
- `GET /contacts/{id}/timeline` → merged interactions + life events newest-first (the UNION query from the data model).

**Testing**:
- `Integration: dashboard returns all four sections scoped to current user.`
- `Integration: timeline merges interactions and life_events in correct chronological order.`

### Definition of Done
Interactions/life-events/reminders CRUD complete; cadence engine and health scoring produce correct, idempotent results; dashboard and timeline endpoints work; MVP (per `features.md`) is functionally complete except import.

---

## Phase 6: Import, vCard & CardDAV

### Purpose
Let users get their existing contacts in (CSV, Google Contacts, vCard, Apple Contacts) with deduplication, and expose the CRM as a CardDAV endpoint — the interoperability differentiator missing even from Monica. Implements RFC 6350/6352/6764.

### Tasks

#### 6.1 — vCard ↔ contact mapping
**What**: Bidirectional mapping between `Contact` and vCard 4.0.

**Design**: `vcard/mapping.py` maps FN→display_name, N→first/last, EMAIL→email_primary/secondary, TEL→phone_*, BDAY→date_of_birth, ANNIVERSARY→anniversary, ORG→company, TITLE→job_title, ADR→address_*, URL→website, UID→vcard_uid, PHOTO→avatar_url. Unmapped properties stored under `custom_fields["vcard_extras"]`.

**Testing**:
- `Unit (fixture): parse sample.vcf → Contact with expected fields.`
- `Unit: Contact → vCard → re-parse round-trips core fields (UID preserved).`

#### 6.2 — File import (CSV + vCard) with dedup
**What**: Upload a CSV or .vcf and create/merge contacts.

**Design**:
- `POST /imports` multipart `{file, format: csv|vcard, dedup: skip|merge}` → enqueues a Celery import task; returns an `import_job_id`.
- Dedup (`services/dedup.py`): match on email_primary, then phone_primary, then normalised full name; `merge` fills empty fields without overwriting non-empty ones; `skip` ignores matches.
- `GET /imports/{job_id}` → `{status, created, merged, skipped, errors[]}`.

**Testing**:
- `Integration (fixture CSV, 3 rows incl. 1 dup): dedup=merge → 2 created, 1 merged.`
- `Integration: malformed row → counted in errors[], others still imported.`
- `Unit: dedup matches case-insensitive email.`

#### 6.3 — Google Contacts / Microsoft Graph import
**What**: Pull contacts from a connected Google/Microsoft account (depends on Phase 7 OAuth, but mapping built here behind a connected-account check).

**Design**: `integrations/google.py:list_contacts()` (People API `connections.list`), `integrations/microsoft.py:list_contacts()` (Graph `/me/contacts`), each yielding normalised dicts fed to the same dedup pipeline. Delta tokens stored on `connected_accounts` for incremental re-sync.

**Testing**:
- `Integration (respx-mocked People API page): import → contacts created, vcard_uid set from resourceName.`
- `Integration (mocked Graph): pagination via @odata.nextLink followed to completion.`

#### 6.4 — CardDAV server (RFC 6352) + discovery (RFC 6764)
**What**: Serve the contacts table over CardDAV so Apple Contacts / Thunderbird sync natively.

**Design**:
- Mount under `/dav/`: `PROPFIND`, `REPORT` (addressbook-query, addressbook-multiget), `GET`/`PUT`/`DELETE` of `{contact.vcard_uid}.vcf`, `ETag` from `updated_at`.
- `/.well-known/carddav` redirect (RFC 6764).
- Auth via personal API token (Basic/bearer). Writes go through the same dedup-free upsert by `vcard_uid`.

**Testing**:
- `Integration: PROPFIND /dav/<user>/contacts → 207 Multi-Status listing vcards.`
- `Integration: PUT new .vcf → 201, contact created with that UID; ETag returned.`
- `Integration: GET /.well-known/carddav → 301 to /dav/.`
- `E2E (optional, real client): macOS Contacts adds the account and syncs one contact.`

### Definition of Done
CSV/vCard/Google/Microsoft import with dedup works; CardDAV round-trips with a real client; vCard mapping is lossless for core fields. MVP per `features.md` complete.

---

## Phase 7: OAuth Integrations & Sync Pipeline

### Purpose
Connect Gmail/Outlook/Calendar accounts and auto-detect interactions, reducing manual logging (the top AI-augmentation candidate in `features.md`). Implements OAuth 2.1 with encrypted token storage.

### Tasks

#### 7.1 — OAuth connect/disconnect & encrypted token store
**What**: Connect external accounts; persist tokens encrypted.

**Design**:
- `GET /integrations/{provider}/connect` (PKCE) → callback stores tokens via `integrations/crypto.py` (Fernet) and writes a `connected_accounts` row (`oauth_token_ref` points at the encrypted blob; raw token never in DB columns).
- Refresh-token rotation handled centrally; on revocation set `status='revoked'`.
- `DELETE /integrations/{id}` revokes upstream and deletes the row.

**Testing**:
- `Integration (mocked token endpoint): connect Gmail → connected_accounts row, status='active', token blob decryptable.`
- `Unit: stored token blob is ciphertext (≠ plaintext); decrypt yields original.`
- `Integration: expired access token → refresh attempted; rotated refresh persisted.`

#### 7.2 — Email/calendar interaction detection
**What**: Periodically scan recent mail/calendar and surface candidate interactions for confirmation.

**Design**:
- Celery task `tasks/sync.py:sync_account(account_id)`:
  - Gmail: `users.messages.list` since `last_sync_at`; for each thread, match `From/To` against the user's contacts by email; create an `interaction` with `source='gmail_sync'`, `source_id=<message id>`, `is_private=true` until confirmed.
  - Calendar: `events.list`; attendees matched to contacts → `source='calendar_sync'` interactions.
  - Dedup on `(source, source_id)` (the partial index).
- `GET /interactions?status=unconfirmed` and `POST /interactions/{id}/confirm`.
- Celery beat runs `sync_account` per active account hourly.

**Testing**:
- `Integration (mocked Gmail list+get): message from a known contact → one interaction, source_id set.`
- `Integration: re-run sync → no duplicate (source_id dedup).`
- `Integration: message from unknown address → no interaction created.`
- `Integration: confirm interaction → is_private cleared, last_interaction_at updated.`

#### 7.3 — LinkedIn enrichment (best-effort, optional)
**What**: Optionally update job title/company/photo from LinkedIn; designed as an optional enhancement per `standards.md` (Partner API restriction).

**Design**: `integrations/linkedin.py` behind a feature flag; if Partner API unavailable, the connector is a no-op stub and the feature is hidden. Updates flow through the enrichment pipeline (Phase 8), never directly mutating contacts.

**Testing**:
- `Integration (mocked): LinkedIn job change → enrichment_log row (pending_review), contact not yet mutated.`
- `Unit: feature flag off → connector raises NotConfigured, surfaced as 409.`

### Definition of Done
OAuth connect/refresh/disconnect work with encrypted tokens; email/calendar sync auto-creates deduplicated, confirmable interactions on a schedule; LinkedIn is an isolated optional path.

---

## Phase 8: AI-Native Capabilities

### Purpose
Layer the differentiators: contextual reconnect prompts with drafted messages, contact enrichment with review, AI meeting-prep briefs, and relationship-risk insights. These turn generic nudges into the AI-native experience no open-source competitor offers.

### Tasks

#### 8.1 — LLM client abstraction with usage accounting & caching
**What**: A provider-agnostic LLM interface with token tracking and prompt caching.

**Design**:
```python
class LLMClient(Protocol):
    async def complete(self, system: str, messages: list[Msg],
                       max_tokens: int) -> LLMResult: ...  # text + tokens_used + model
```
Anthropic implementation enables prompt caching on the (stable) system prompt; `ai/usage.py` records `tokens_used`/`llm_model` on every `ai_insights` row. Self-hosters without a key get AI endpoints returning 503 problem+json.

**Testing**:
- `Unit (mocked SDK): complete() returns LLMResult with tokens_used populated.`
- `Integration: AI endpoint with no API key configured → 503 problem+json "AI not configured".`

#### 8.2 — Contextual reconnect suggestions
**What**: For an at-risk contact, generate a reason to reach out + a drafted opening message.

**Design**:
- `POST /contacts/{id}/ai/reconnect` builds context (recent interactions, last topics, recent life events, days overdue) and calls the LLM.
- Prompt template (system): *"You are a thoughtful relationship assistant. Given a contact's profile, recent interactions, and life events, suggest one specific, non-generic reason to reconnect and draft a short, warm opening message in the user's voice. Never invent facts not present in the context."*
- Result stored as `ai_insights(insight_type='reconnect_suggestion', body=<reason>, draft_message=<draft>)`.

**Testing**:
- `Integration (mocked LLM): reconnect for contact with a recent job_change event → insight references the job change; draft_message present.`
- `Integration: prompt context contains no fabricated fields (assert only provided facts passed to client).`

#### 8.3 — Contact enrichment with review queue
**What**: Extract structured facts from email signatures / interaction text and propose field updates for review.

**Design**:
- `tasks/ai.py:enrich_contact(contact_id)` feeds recent email bodies/signatures to the LLM asking for `{field, value, confidence}` candidates restricted to known contact columns.
- Each candidate → `enrichment_log(status='pending_review')`. `GET /enrichments?status=pending_review`, `POST /enrichments/{id}/apply|reject`. Apply writes the contact field and flips status to `applied` (with audit row).
- High-confidence (>0.95) email/phone may auto-apply if user opts in.

**Testing**:
- `Integration (mocked LLM): signature with title "VP Eng, Acme" → enrichment_log proposes job_title/company, pending.`
- `Integration: apply enrichment → contact.job_title updated, status='applied', audit row written.`
- `Integration: reject → contact unchanged, status='rejected'.`

#### 8.4 — Meeting-prep brief
**What**: Before a calendar event, generate a brief aggregating interaction history for the attendee.

**Design**: `POST /contacts/{id}/ai/meeting-prep` (or auto-triggered by calendar sync for events within 24h) → LLM summarises timeline into `{last_contact, key_topics, open_threads, suggested_talking_points}` stored as `insight_type='meeting_prep_brief'`.

**Testing**:
- `Integration (mocked LLM): contact with 3 interactions → brief lists last_contact date and topics drawn from notes.`

#### 8.5 — Relationship-risk & weekly digest insights
**What**: Periodic AI summary of which relationships are decaying and what to do.

**Design**: Celery beat weekly task generates a `weekly_digest` insight per user from the at-risk list + upcoming events; optionally emailed. `GET /insights?type=&unread=true`, `POST /insights/{id}/read|action`.

**Testing**:
- `Integration (mocked LLM): user with 2 at-risk contacts → weekly_digest insight referencing both.`
- `Integration: list insights?unread=true uses the unread partial index path.`

### Definition of Done
All AI features produce reviewable, audited outputs; no AI path mutates contacts without review (except opted-in high-confidence); usage tracked; graceful 503 when unconfigured. Should-have scope (`features.md` v1.1) complete.

---

## Phase 9: Web Frontend (Next.js)

### Purpose
Deliver the primary GUI: dashboard, contact list/profile/timeline, reminder workflow, and AI panels. Talks only to the REST API; PWA-capable for basic offline viewing.

### Tasks

#### 9.1 — App shell, auth, API client
**What**: Next.js 15 app with login, token storage, typed API client generated from `openapi.json`.

**Design**: shadcn/ui + Tailwind; `openapi-typescript` generates the client types; refresh-token interceptor; protected layout redirects unauthenticated users.

**Testing**:
- `E2E (Playwright, mocked API): login → redirected to dashboard; bad creds → error toast.`

#### 9.2 — Dashboard, contacts, profile/timeline, reminders, AI panel
**What**: The core screens.

**Design**: Dashboard renders `/dashboard` sections; contact list with search/filter/tags; contact profile shows timeline (interactions+events), reminders, and an AI panel (reconnect/meeting-prep buttons + enrichment review queue). Reminder cards offer complete/snooze/dismiss.

**Testing**:
- `E2E (mocked API): dashboard shows overdue reminders and at-risk contacts.`
- `E2E: open contact → timeline renders merged entries newest-first; click "Reconnect" → draft appears.`
- `E2E: snooze a reminder → it leaves the today list.`

### Definition of Done
A user can do the full MVP workflow in the browser; screens are responsive/PWA-installable; Playwright e2e suite green.

---

## Phase 10: MCP Server

### Purpose
Publish the first personal-CRM MCP server (the distribution advantage from `standards.md`), letting Claude/Cursor/Zed query relationships and draft messages conversationally.

### Tasks

#### 10.1 — MCP tools over the service layer
**What**: Expose read/action tools authenticated by a personal API token.

**Design**: `mcp/server.py` (stdio + streamable HTTP) exposes tools: `search_contacts(query)`, `get_contact_timeline(contact_id)`, `last_interaction(name)`, `due_reminders()`, `log_interaction(...)`, `draft_reconnect(contact_id)`. Each calls the same services as the REST API, scoped by the token's user. Read tools are default; mutating tools gated by token scope.

**Testing**:
- `Integration (in-process MCP client): search_contacts("Sarah") → matching contacts.`
- `Integration: last_interaction("James") → date + summary.`
- `Integration: log_interaction with a read-only token → permission error.`

### Definition of Done
MCP server runs over stdio and HTTP, authenticates via personal token, tools map 1:1 to services with scope enforcement, documented for Claude Desktop config.

---

## Phase 11: Mobile App (Expo)

### Purpose
Deliver the mobile-first experience that incumbents lack (Monica is web-only, Folk has no app), with offline note capture and background sync — the in-the-moment use case from `features.md`.

### Tasks

#### 11.1 — Expo app: auth, contacts, offline interaction capture, sync
**What**: React Native app sharing API types with web.

**Design**: Expo Router; local SQLite/WatermelonDB cache of contacts + reminders; queue locally-created interactions/notes and flush on reconnect (background fetch); push notifications for due reminders via Expo Notifications driven by the reminder engine.

**Testing**:
- `E2E (Detox, mocked API): create interaction offline → queued; on reconnect → POSTed and reconciled.`
- `E2E: due reminder → local notification fired.`

### Definition of Done
Login, browse contacts, log interactions offline, receive reminder notifications, background sync reconciles cleanly.

---

## Phase 12: Hardening, Packaging & Self-Host Release

### Purpose
Make the project production- and self-host-ready: security, OpenAPI publication, Docker compose, docs, and CI.

### Tasks

#### 12.1 — Security hardening (OWASP Top 10)
**What**: Close OWASP A01/A03/A05/sensitive-data risks.

**Design**: rate limiting (Redis) on auth + AI endpoints; per-request ownership assertions audited; SQL via ORM only (no string interpolation); security headers + CORS allowlist; secrets only via env; dependency audit (`pip-audit`) in CI. Encryption-at-rest doc for DB + token blobs.

**Testing**:
- `Integration: brute-force login (>N attempts) → 429 problem+json.`
- `Security test: attempt cross-user access on every resource → 404.`
- `CI: pip-audit and ruff/mypy gate the pipeline.`

#### 12.2 — OpenAPI publication & docs
**What**: Commit `openapi.json`; verify all endpoints documented; write self-host README.

**Design**: build step dumps `app.openapi()` to `openapi.json` (validated as OAS 3.1); errors documented as RFC 7807 schemas.

**Testing**:
- `Integration: generated spec validates against OAS 3.1 schema; every router path appears.`

#### 12.3 — Docker compose self-host bundle
**What**: One-command self-host (app + Postgres + Redis + worker + beat).

**Design**: `docker-compose.yml` services: `web` (uvicorn), `worker` (celery), `beat`, `db` (postgres:16), `redis`; healthchecks; volume for DB; `.env`-driven; migrations run on startup.

**Testing**:
- `E2E: docker compose up → /health 200; register+create contact+log interaction succeeds end-to-end.`
- `E2E: reminder beat task runs and generates a due reminder for an overdue contact.`

### Definition of Done
Security checks pass; OpenAPI published and validated; `docker compose up` yields a working self-host instance; CI green; self-host docs complete.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton        ─── required by everything
    │
Phase 2: Data Model & Migrations      ─── requires 1
    │
Phase 3: Auth & User Accounts         ─── requires 2
    │
Phase 4: Contacts / Tags / Groups     ─── requires 3
    │
Phase 5: Interactions / Events /      ─── requires 4   (CORE VALUE PROP)
         Reminders / Health
    │
    ├── Phase 6: Import / vCard / CardDAV   ─── requires 4 (uses 7 for cloud import)
    │
    ├── Phase 7: OAuth & Sync Pipeline      ─── requires 5
    │       │
    │       └── Phase 8: AI Capabilities    ─── requires 5 (+7 for email enrichment)
    │
    ├── Phase 9: Web Frontend               ─── requires 5 (richer with 6,7,8)
    │
    └── Phase 10: MCP Server                ─── requires 5

Phase 11: Mobile App                   ─── requires 5,9 (shares API client)
Phase 12: Hardening & Self-Host        ─── requires all functional phases
```

**Parallelism opportunities:**
- After Phase 5, **Phases 6, 7, 9, and 10 can be developed concurrently** (separate concerns: import/CardDAV, sync, web UI, MCP).
- **Phase 8 (AI)** can begin once Phase 5 lands; its email-enrichment subtask additionally needs Phase 7.
- **Phase 11 (mobile)** runs in parallel with later web work once Phase 9's API client and Phase 5 exist.
- Phase 12 is continuous (security/CI) but finalised last.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase are implemented.
2. All unit and integration tests pass; new tests cover happy-path and the listed edge cases.
3. `ruff check` and `ruff format --check` pass.
4. `mypy --strict src` passes.
5. New/changed endpoints appear in the generated `openapi.json` (OAS 3.1) with RFC 7807 error schemas.
6. Alembic migration created and reversible (where the phase touches the schema), passing on both Postgres and SQLite.
7. The feature works end-to-end against a running instance (manual or e2e test).
8. New configuration options are added to `.env.example` and documented.
9. Ownership scoping enforced on every new resource (cross-user access returns 404).
10. Docker image builds; `docker compose up` remains healthy (from Phase 12 onward, the self-host bundle stays green).
