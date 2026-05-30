# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Personal CRM · Created: 2026-05-25

## Philosophy

Core operational entities — users and contacts — are relational tables with indexed columns for user-scoped queries and relationship health scoring. Variable-structure data — interactions, life events, reminders, tags, groups, enrichment history, connected account configs, AI insights, custom fields — lives in JSONB columns with GIN indexes.

Personal CRMs have a strongly contact-centric access pattern: the dominant UI operation is "load a contact's full profile: their interactions, life events, upcoming reminders, tags, and notes." Embedding all of this context into a single contact row means the contact timeline is a single-row read. The per-interaction detail (individual calls, emails, meetings) is navigable within JSONB arrays.

The trade-off is that cross-contact analytics (e.g., "which contacts am I overdue to reach out to?") require JSONB extraction rather than indexed column queries. But for a personal CRM where data is always accessed within a single user context and the primary view is a contact profile, the schema simplicity and contact-load performance pay for themselves.

**Best for:** Teams building an MVP where rapid iteration on relationship features, minimal schema migrations, and fast contact profile loading are priorities.

**Trade-offs:**
- Pro: 4 tables — simple schema, fast to deploy
- Pro: Contact profile is a single-row read with full timeline
- Pro: New interaction types, custom fields, and relationship dimensions require no migration
- Pro: Tags, groups, and enrichment history embedded naturally
- Con: Cross-contact analytics (overdue reminders, interaction frequency) require JSONB queries
- Con: Contacts with long interaction histories can produce oversized JSONB
- Con: No FK enforcement on interaction references within JSONB
- Con: CardDAV sync must extract/inject into JSONB contact fields

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 6350 (vCard 4.0) | `contacts` top-level fields map to vCard properties; additional vCard fields in `profile_json` |
| RFC 6352 (CardDAV) | Contact records serve CardDAV read/write with JSONB extraction |
| RFC 5545 (iCalendar) | `contacts.reminders_json` uses RRULE-compatible recurrence |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| JSON Schema 2020-12 | Contact and interaction schema validation |
| OAuth 2.0 / OIDC | User auth; `users.connected_accounts_json` stores OAuth config refs |
| JWT (RFC 7519) | Session and API tokens |
| ISO/IEC 27001 | Security controls for personal data |
| ISO/IEC 27701 | Privacy controls for contact data |
| GDPR | `users.gdpr_json` for consent and data subject rights |
| OWASP Top 10 | Web application security baseline |
| MCP | `users.mcp_json` for AI assistant integration |

---

## Users

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT UNIQUE NOT NULL,
    display_name        TEXT NOT NULL,
    auth_provider       TEXT NOT NULL CHECK (auth_provider IN (
                            'email_password','google','microsoft','apple'
                        )),
    timezone            TEXT NOT NULL DEFAULT 'America/New_York',
    locale              TEXT NOT NULL DEFAULT 'en-US',
    connected_accounts_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "provider": "gmail",
    --   "provider_user_id": "...",
    --   "oauth_token_ref": "vault://...",
    --   "scopes": ["mail.readonly","contacts.readonly"],
    --   "last_sync_at": "2026-05-25T08:00:00Z",
    --   "sync_enabled": true, "status": "active"
    -- }, {
    --   "id": "uuid", "provider": "google_calendar",
    --   "scopes": ["calendar.readonly"],
    --   "last_sync_at": "2026-05-25T07:45:00Z",
    --   "sync_enabled": true, "status": "active"
    -- }, {
    --   "id": "uuid", "provider": "linkedin",
    --   "last_sync_at": "2026-05-20T12:00:00Z",
    --   "sync_enabled": true, "status": "active"
    -- }]
    tags_json           JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"id": "uuid", "name": "investor", "colour_hex": "#4285F4"},
    --   {"id": "uuid", "name": "college", "colour_hex": "#34A853"},
    --   {"id": "uuid", "name": "family", "colour_hex": "#EA4335"}
    -- ]
    groups_json         JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"id": "uuid", "name": "Stanford MBA 2015", "type": "university",
    --    "description": "Business school cohort"},
    --   {"id": "uuid", "name": "Acme Corp", "type": "work"}
    -- ]
    settings_json       JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "default_reminder_cadence_days": 30,
    --   "notifications_enabled": true,
    --   "digest_frequency": "weekly",
    --   "ai_enrichment_auto_apply": false
    -- }
    gdpr_json           JSONB,
    -- {"consent_at": "2026-01-01T00:00:00Z", "data_region": "eu-west-1"}
    mcp_json            JSONB,
    -- {"enabled": true, "tools": [...], "resources": [...]}
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Contacts

```sql
CREATE TABLE contacts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    display_name        TEXT NOT NULL,
    first_name          TEXT,
    last_name           TEXT,
    email_primary       TEXT,
    phone_primary       TEXT,
    company             TEXT,
    job_title           TEXT,
    avatar_url          TEXT,
    relationship_type   TEXT CHECK (relationship_type IN (
                            'family','friend','colleague','client',
                            'mentor','mentee','acquaintance','other'
                        )),
    last_interaction_at TIMESTAMPTZ,
    relationship_score  INTEGER CHECK (relationship_score BETWEEN 0 AND 100),
    is_starred          BOOLEAN NOT NULL DEFAULT FALSE,
    is_archived         BOOLEAN NOT NULL DEFAULT FALSE,
    vcard_uid           TEXT,
    profile_json        JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "nickname": "Johnny", "date_of_birth": "1985-03-15",
    --   "anniversary": "2015-06-20",
    --   "email_secondary": "john.doe@company.com",
    --   "phone_secondary": "+1-555-0199",
    --   "linkedin_url": "https://linkedin.com/in/johndoe",
    --   "twitter_handle": "@johndoe",
    --   "website": "https://johndoe.com",
    --   "address": {
    --     "street": "123 Main St", "city": "San Francisco",
    --     "state": "CA", "postal_code": "94102", "country": "US"
    --   },
    --   "how_we_met": "Stanford MBA orientation 2013",
    --   "interests": ["sailing", "wine", "startups"],
    --   "custom_fields": {
    --     "Preferred contact method": "WhatsApp",
    --     "Dietary restrictions": "Vegetarian"
    --   }
    -- }
    interactions_json   JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "type": "coffee",
    --   "occurred_at": "2026-05-20T10:00:00Z",
    --   "subject": "Catch-up at Blue Bottle",
    --   "notes": "Discussed his new startup idea. Interested in AI infrastructure.",
    --   "mood": "great", "duration_minutes": 45,
    --   "location": "Blue Bottle Coffee, Hayes Valley",
    --   "source": "manual"
    -- }, {
    --   "id": "uuid", "type": "email",
    --   "occurred_at": "2026-05-18T14:30:00Z",
    --   "subject": "Re: Intro to Sarah Chen",
    --   "ai_summary": "Confirmed intro to Sarah. Following up next week.",
    --   "source": "gmail_sync", "source_id": "msg-id-123"
    -- }]
    life_events_json    JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "type": "job_change",
    --   "title": "Joined Anthropic as VP Engineering",
    --   "event_date": "2026-03-01",
    --   "notes": "Left Google. Very excited about AI safety.",
    --   "is_recurring": false,
    --   "reminder_days_before": 0
    -- }, {
    --   "id": "uuid", "type": "birthday",
    --   "title": "Birthday",
    --   "event_date": "1985-03-15",
    --   "is_recurring": true,
    --   "recurrence_rule": "FREQ=YEARLY;BYMONTH=3;BYMONTHDAY=15",
    --   "reminder_days_before": 7
    -- }]
    reminders_json      JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "type": "keep_in_touch",
    --   "title": "Reconnect with John",
    --   "due_date": "2026-06-15",
    --   "status": "pending",
    --   "cadence_days": 30,
    --   "ai_context": "Last discussed his startup. Ask about funding round."
    -- }, {
    --   "id": "uuid", "type": "life_event",
    --   "title": "John's birthday",
    --   "due_date": "2027-03-08",
    --   "status": "pending",
    --   "life_event_id": "uuid"
    -- }]
    tags                TEXT[] NOT NULL DEFAULT '{}',
    groups              TEXT[] NOT NULL DEFAULT '{}',
    enrichment_json     JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "source": "linkedin", "field": "job_title",
    --   "old_value": "VP Engineering at Google",
    --   "new_value": "VP Engineering at Anthropic",
    --   "confidence": 0.95,
    --   "status": "applied", "detected_at": "2026-03-05T10:00:00Z"
    -- }]
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_user ON contacts (user_id);
CREATE INDEX idx_contacts_name ON contacts USING GIN (
    to_tsvector('english', coalesce(first_name,'') || ' ' || coalesce(last_name,'') || ' ' || coalesce(company,''))
);
CREATE INDEX idx_contacts_last_interaction ON contacts (user_id, last_interaction_at);
CREATE INDEX idx_contacts_score ON contacts (user_id, relationship_score);
CREATE INDEX idx_contacts_tags ON contacts USING GIN (tags);
CREATE INDEX idx_contacts_groups ON contacts USING GIN (groups);
CREATE INDEX idx_contacts_interactions ON contacts USING GIN (interactions_json);
CREATE INDEX idx_contacts_reminders ON contacts USING GIN (reminders_json);
CREATE INDEX idx_contacts_vcard ON contacts (vcard_uid) WHERE vcard_uid IS NOT NULL;
```

---

## AI Insights

```sql
CREATE TABLE ai_insights (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    contact_id          UUID REFERENCES contacts(id),
    insight_type        TEXT NOT NULL CHECK (insight_type IN (
                            'reconnect_suggestion','meeting_prep_brief',
                            'relationship_risk','enrichment_update',
                            'follow_up_draft','weekly_digest',
                            'network_insight','query_response'
                        )),
    title               TEXT NOT NULL,
    body                TEXT NOT NULL,
    draft_message       TEXT,
    context_json        JSONB,
    -- {
    --   "contact_name": "John Doe",
    --   "last_interaction": "2026-05-20",
    --   "reason": "Job change detected + 25 days since last contact",
    --   "llm_model": "claude-sonnet-4-6",
    --   "tokens_used": 850
    -- }
    is_read             BOOLEAN NOT NULL DEFAULT FALSE,
    is_actioned         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_insights_user ON ai_insights (user_id, created_at DESC);
CREATE INDEX idx_insights_unread ON ai_insights (user_id)
    WHERE is_read = FALSE;
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','sync'
                        )),
    action              TEXT NOT NULL,
    entity_type         TEXT NOT NULL,
    entity_id           UUID NOT NULL,
    changes_json        JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### Contact profile — single row with full timeline

```sql
SELECT display_name, relationship_type, relationship_score,
       last_interaction_at, profile_json, interactions_json,
       life_events_json, reminders_json, tags, groups,
       enrichment_json, notes
FROM contacts
WHERE id = 'contact-uuid' AND user_id = 'user-uuid';
```

### Overdue reminders across all contacts

```sql
SELECT c.id, c.display_name, c.avatar_url,
       r->>'title' AS reminder_title,
       (r->>'due_date')::DATE AS due_date,
       r->>'type' AS reminder_type,
       r->>'ai_context' AS context
FROM contacts c,
     jsonb_array_elements(c.reminders_json) AS r
WHERE c.user_id = 'user-uuid'
  AND c.is_archived = FALSE
  AND r->>'status' = 'pending'
  AND (r->>'due_date')::DATE <= CURRENT_DATE
ORDER BY (r->>'due_date')::DATE ASC;
```

### Contacts at risk of going cold

```sql
SELECT display_name, relationship_type, relationship_score,
       last_interaction_at,
       CURRENT_DATE - last_interaction_at::DATE AS days_since_contact
FROM contacts
WHERE user_id = 'user-uuid'
  AND is_archived = FALSE
  AND relationship_score < 30
ORDER BY relationship_score ASC
LIMIT 20;
```

### Interaction history across all contacts

```sql
SELECT c.display_name, i->>'type' AS interaction_type,
       (i->>'occurred_at')::TIMESTAMPTZ AS occurred_at,
       i->>'subject' AS subject, i->>'mood' AS mood
FROM contacts c,
     jsonb_array_elements(c.interactions_json) AS i
WHERE c.user_id = 'user-uuid'
  AND (i->>'occurred_at')::TIMESTAMPTZ >= now() - INTERVAL '30 days'
ORDER BY (i->>'occurred_at')::TIMESTAMPTZ DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users | 1 | users (embeds connected accounts, tags, groups, settings, GDPR, MCP) |
| Contacts | 1 | contacts (embeds profile, interactions, life events, reminders, enrichment, tags, groups) |
| AI | 1 | ai_insights (partitioned) |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **4** | |

---

## Key Design Decisions

1. **`interactions_json` on contacts** — a personal CRM contact typically accumulates 10-100 interactions over years; embedding them in the contact row means the contact timeline is a single-row read. Very active contacts may exceed practical JSONB size, but this is rare in personal (non-sales) CRM usage.

2. **`life_events_json` on contacts** — life events (birthdays, job changes, milestones) are contact-scoped and typically number 5-20 per contact. Embedding keeps the contact profile self-contained with all timeline data in one row.

3. **`reminders_json` on contacts** — reminders are generated per-contact (keep-in-touch cadence, life event triggers, AI suggestions). Embedding means loading a contact's upcoming reminders requires no join.

4. **Top-level relational columns for frequently queried fields** — `display_name`, `email_primary`, `company`, `relationship_type`, `last_interaction_at`, and `relationship_score` are relational columns with indexes, not buried in JSONB. This enables efficient cross-contact queries (relationship risk, search) while keeping variable data in JSONB.

5. **`tags` and `groups` as TEXT arrays** — tags and group memberships are simple labels used for filtering. TEXT arrays with GIN indexes enable `@>` containment queries without junction tables.

6. **`enrichment_json` on contacts** — enrichment history (LinkedIn updates, email signature changes) is an audit trail attached to the contact. The array records what changed, when, from what source, and whether the user accepted it.

7. **`connected_accounts_json` on users** — a user typically has 2-5 connected accounts; embedding them avoids a separate table for a small, user-scoped dataset.

8. **`ai_insights` as a separate partitioned table** — AI insights grow independently of contacts and benefit from their own partition scheme. They may reference contacts or be user-level (weekly digest, network insights).

9. **`profile_json` for extended vCard fields** — the primary vCard fields (name, email, phone, company) are top-level columns for search and display. Secondary fields (address, social links, interests, custom fields) live in `profile_json` where they can vary per contact without schema changes.

10. **4 tables** — personal CRMs have a strongly user→contact hierarchical data model; embedding interaction history, life events, and reminders into the contact row minimises joins for the dominant contact profile and timeline views.
