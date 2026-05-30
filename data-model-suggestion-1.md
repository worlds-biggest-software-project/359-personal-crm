# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Personal CRM · Created: 2026-05-25

## Philosophy

Every relationship management concept — contacts, interactions, reminders, life events, tags, enrichment data — gets its own dedicated table with typed columns, foreign keys, and purpose-built indexes. This approach mirrors how enterprise CRM systems (HubSpot, Pipedrive) structure their data: contacts are the central entity, with interactions, reminders, and enrichment data as separate related tables. vCard fields (RFC 6350) map directly to contact columns, and CardDAV sync (RFC 6352) operates on well-typed contact records.

The dominant query pattern for a personal CRM is "load a contact's full timeline: interactions, reminders, life events, and notes" — which means a contact-centric query joining interactions, reminders, and events filtered by contact_id. Normalisation means each entity can be independently indexed and queried: overdue reminders across all contacts, upcoming life events this week, interaction frequency analytics for relationship health scoring.

The trade-off is schema rigidity: adding new interaction types or relationship dimensions requires new columns or tables. But for a domain with well-established data types (vCard contact fields, calendar events, CRM interaction logging), the schema is stable, and the query performance and referential integrity benefits outweigh migration cost.

**Best for:** Teams building a production-grade personal CRM where data integrity, CardDAV/vCard interoperability, complex cross-contact analytics, and enterprise CRM API compatibility are priorities.

**Trade-offs:**
- Pro: Full referential integrity across contacts, interactions, and reminders
- Pro: vCard field mapping is direct — each vCard property has a column
- Pro: Cross-contact analytics (overdue reminders, interaction frequency) use indexed queries
- Pro: Relationship health scoring benefits from typed interaction columns
- Pro: Maps cleanly to CardDAV sync and Google People API / Microsoft Graph
- Con: 14 tables — more complex schema
- Con: Adding new interaction types or custom fields requires migration
- Con: Contact timeline requires JOINs across multiple tables
- Con: Custom fields need a separate table or JSONB escape hatch

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 6350 (vCard 4.0) | Contact columns map to vCard properties (FN, EMAIL, TEL, BDAY, ADR, ORG) |
| RFC 6352 (CardDAV) | Contact records serve CardDAV read/write operations |
| RFC 6764 | DNS SRV and well-known URI for CardDAV service discovery |
| RFC 5545 (iCalendar) | Reminders and life events export as VEVENT/VTODO |
| RFC 4791 (CalDAV) | Calendar event import for interaction detection |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| JSON Schema 2020-12 | Request/response validation |
| OAuth 2.0 / OIDC | User auth; Gmail, Outlook, LinkedIn API authorisation |
| JWT (RFC 7519) | Session tokens and personal API tokens |
| RFC 7807 | Structured error responses |
| ISO/IEC 27001 | Security controls for personal data |
| ISO/IEC 27701 | Privacy controls for contact data |
| GDPR | Data subject rights for stored contact data |
| OWASP Top 10 | Web application security baseline |
| MCP | AI assistant integration for relationship queries |

---

## Users

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT UNIQUE NOT NULL,
    display_name        TEXT NOT NULL,
    avatar_url          TEXT,
    auth_provider       TEXT NOT NULL CHECK (auth_provider IN (
                            'email_password','google','microsoft','apple'
                        )),
    timezone            TEXT NOT NULL DEFAULT 'America/New_York',
    locale              TEXT NOT NULL DEFAULT 'en-US',
    default_reminder_cadence_days INTEGER NOT NULL DEFAULT 30,
    mcp_enabled         BOOLEAN NOT NULL DEFAULT FALSE,
    gdpr_consent_at     TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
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
    first_name          TEXT,
    last_name           TEXT,
    display_name        TEXT NOT NULL,
    nickname            TEXT,
    email_primary       TEXT,
    email_secondary     TEXT,
    phone_primary       TEXT,
    phone_secondary     TEXT,
    company             TEXT,
    job_title           TEXT,
    linkedin_url        TEXT,
    twitter_handle      TEXT,
    website             TEXT,
    avatar_url          TEXT,
    date_of_birth       DATE,
    anniversary         DATE,
    address_street      TEXT,
    address_city        TEXT,
    address_state       TEXT,
    address_postal_code TEXT,
    address_country     TEXT,
    relationship_type   TEXT CHECK (relationship_type IN (
                            'family','friend','colleague','client',
                            'mentor','mentee','acquaintance','other'
                        )),
    how_we_met          TEXT,
    reminder_cadence_days INTEGER,
    last_interaction_at TIMESTAMPTZ,
    relationship_score  INTEGER CHECK (relationship_score BETWEEN 0 AND 100),
    is_starred          BOOLEAN NOT NULL DEFAULT FALSE,
    is_archived         BOOLEAN NOT NULL DEFAULT FALSE,
    vcard_uid           TEXT,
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
CREATE INDEX idx_contacts_vcard ON contacts (vcard_uid) WHERE vcard_uid IS NOT NULL;
```

---

## Tags

```sql
CREATE TABLE tags (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    name                TEXT NOT NULL,
    colour_hex          TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, name)
);
CREATE INDEX idx_tags_user ON tags (user_id);

CREATE TABLE contact_tags (
    contact_id          UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    tag_id              UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (contact_id, tag_id)
);
CREATE INDEX idx_contact_tags_tag ON contact_tags (tag_id);
```

---

## Groups

```sql
CREATE TABLE groups (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    name                TEXT NOT NULL,
    description         TEXT,
    group_type          TEXT CHECK (group_type IN (
                            'work','family','university','hobby',
                            'conference','neighborhood','custom'
                        )),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_groups_user ON groups (user_id);

CREATE TABLE contact_groups (
    contact_id          UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    group_id            UUID NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    PRIMARY KEY (contact_id, group_id)
);
CREATE INDEX idx_contact_groups_group ON contact_groups (group_id);
```

---

## Interactions

```sql
CREATE TABLE interactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    interaction_type    TEXT NOT NULL CHECK (interaction_type IN (
                            'call','meeting','email','message','coffee',
                            'lunch','dinner','video_call','event',
                            'social_media','letter','gift','other'
                        )),
    occurred_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    duration_minutes    INTEGER,
    location            TEXT,
    subject             TEXT,
    notes               TEXT,
    mood                TEXT CHECK (mood IN (
                            'great','good','neutral','awkward','difficult'
                        )),
    source              TEXT NOT NULL CHECK (source IN (
                            'manual','gmail_sync','outlook_sync',
                            'calendar_sync','linkedin','ai_detected'
                        )) DEFAULT 'manual',
    source_id           TEXT,
    ai_summary          TEXT,
    is_private          BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_interactions_contact ON interactions (contact_id, occurred_at DESC);
CREATE INDEX idx_interactions_user_date ON interactions (user_id, occurred_at DESC);
CREATE INDEX idx_interactions_source ON interactions (source, source_id)
    WHERE source_id IS NOT NULL;
```

---

## Life Events

```sql
CREATE TABLE life_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    event_type          TEXT NOT NULL CHECK (event_type IN (
                            'birthday','anniversary','wedding','graduation',
                            'job_change','promotion','retirement','relocation',
                            'new_baby','engagement','divorce','death',
                            'achievement','custom'
                        )),
    title               TEXT NOT NULL,
    event_date          DATE NOT NULL,
    is_recurring        BOOLEAN NOT NULL DEFAULT FALSE,
    recurrence_rule     TEXT,
    notes               TEXT,
    reminder_days_before INTEGER NOT NULL DEFAULT 7,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_life_events_contact ON life_events (contact_id);
CREATE INDEX idx_life_events_date ON life_events (event_date);
CREATE INDEX idx_life_events_upcoming ON life_events (user_id, event_date)
    WHERE event_date >= CURRENT_DATE;
```

---

## Reminders

```sql
CREATE TABLE reminders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    reminder_type       TEXT NOT NULL CHECK (reminder_type IN (
                            'keep_in_touch','life_event','follow_up',
                            'custom','ai_suggested'
                        )),
    title               TEXT NOT NULL,
    due_date            DATE NOT NULL,
    status              TEXT NOT NULL CHECK (status IN (
                            'pending','snoozed','completed','dismissed'
                        )) DEFAULT 'pending',
    snoozed_until       DATE,
    recurrence_rule     TEXT,
    notes               TEXT,
    ai_context          TEXT,
    life_event_id       UUID REFERENCES life_events(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_reminders_user_due ON reminders (user_id, due_date)
    WHERE status = 'pending';
CREATE INDEX idx_reminders_contact ON reminders (contact_id);
```

---

## Connected Accounts

```sql
CREATE TABLE connected_accounts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    provider            TEXT NOT NULL CHECK (provider IN (
                            'gmail','outlook','google_calendar',
                            'outlook_calendar','linkedin','apple_contacts',
                            'google_contacts','carddav'
                        )),
    provider_user_id    TEXT,
    oauth_token_ref     TEXT,
    scopes              TEXT[] NOT NULL DEFAULT '{}',
    last_sync_at        TIMESTAMPTZ,
    sync_enabled        BOOLEAN NOT NULL DEFAULT TRUE,
    status              TEXT NOT NULL CHECK (status IN (
                            'active','disconnected','error','revoked'
                        )) DEFAULT 'active',
    error_message       TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, provider)
);
CREATE INDEX idx_connected_user ON connected_accounts (user_id);
```

---

## Enrichment Log

```sql
CREATE TABLE enrichment_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    enrichment_source   TEXT NOT NULL CHECK (enrichment_source IN (
                            'email_signature','linkedin','public_web',
                            'google_contacts','ai_inferred'
                        )),
    field_updated       TEXT NOT NULL,
    old_value           TEXT,
    new_value           TEXT NOT NULL,
    confidence          NUMERIC(4,3),
    status              TEXT NOT NULL CHECK (status IN (
                            'applied','pending_review','rejected'
                        )) DEFAULT 'pending_review',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_enrichment_contact ON enrichment_log (contact_id);
CREATE INDEX idx_enrichment_pending ON enrichment_log (user_id)
    WHERE status = 'pending_review';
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
                            'network_insight'
                        )),
    title               TEXT NOT NULL,
    body                TEXT NOT NULL,
    draft_message       TEXT,
    confidence          NUMERIC(4,3),
    llm_model           TEXT,
    tokens_used         INTEGER,
    is_read             BOOLEAN NOT NULL DEFAULT FALSE,
    is_actioned         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_insights_user ON ai_insights (user_id, created_at DESC);
CREATE INDEX idx_insights_contact ON ai_insights (contact_id)
    WHERE contact_id IS NOT NULL;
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
    ip_address          INET,
    user_agent          TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### Contact timeline — all interactions and life events

```sql
SELECT 'interaction' AS entry_type, i.interaction_type AS subtype,
       i.occurred_at AS event_date, i.subject, i.notes, i.mood
FROM interactions i
WHERE i.contact_id = 'contact-uuid'

UNION ALL

SELECT 'life_event', le.event_type,
       le.event_date::TIMESTAMPTZ, le.title, le.notes, NULL
FROM life_events le
WHERE le.contact_id = 'contact-uuid'

ORDER BY event_date DESC
LIMIT 50;
```

### Overdue reminders across all contacts

```sql
SELECT r.id, r.title, r.due_date, r.reminder_type,
       c.display_name, c.avatar_url, c.relationship_type
FROM reminders r
JOIN contacts c ON c.id = r.contact_id
WHERE r.user_id = 'user-uuid'
  AND r.status = 'pending'
  AND r.due_date <= CURRENT_DATE
ORDER BY r.due_date ASC;
```

### Relationships at risk (low interaction frequency)

```sql
SELECT c.display_name, c.relationship_type, c.relationship_score,
       c.last_interaction_at,
       CURRENT_DATE - c.last_interaction_at::DATE AS days_since_contact,
       c.reminder_cadence_days
FROM contacts c
WHERE c.user_id = 'user-uuid'
  AND c.is_archived = FALSE
  AND c.reminder_cadence_days IS NOT NULL
  AND (CURRENT_DATE - c.last_interaction_at::DATE) > c.reminder_cadence_days
ORDER BY (CURRENT_DATE - c.last_interaction_at::DATE) - c.reminder_cadence_days DESC;
```

### Interaction frequency by contact over 90 days

```sql
SELECT c.display_name, c.relationship_type,
       COUNT(i.id) AS interactions,
       MAX(i.occurred_at) AS last_interaction,
       c.reminder_cadence_days
FROM contacts c
LEFT JOIN interactions i ON i.contact_id = c.id
    AND i.occurred_at >= now() - INTERVAL '90 days'
WHERE c.user_id = 'user-uuid'
  AND c.is_archived = FALSE
GROUP BY c.id
ORDER BY interactions ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users | 1 | users |
| Contacts | 5 | contacts, tags, contact_tags, groups, contact_groups |
| Interactions | 1 | interactions |
| Life Events | 1 | life_events |
| Reminders | 1 | reminders |
| Integrations | 1 | connected_accounts |
| Enrichment | 1 | enrichment_log |
| AI | 1 | ai_insights |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **Contacts as the central entity** — every other table references contacts via foreign key. The contact record carries vCard-compatible fields (display_name, email, phone, birthday, address) for direct CardDAV sync and Google People API / Microsoft Graph mapping.

2. **`last_interaction_at` and `relationship_score` on contacts** — these are the most frequently queried fields (dashboard, relationship risk) and benefit from being indexed columns rather than computed at query time from the interactions table.

3. **Separate `tags` and `groups` with junction tables** — tags are flat labels (e.g., "investor", "college"), groups are contextual containers (e.g., "Stanford MBA 2015"). Both are many-to-many with contacts, enabling flexible filtering.

4. **`interactions` with `source` tracking** — interactions can be manually logged or auto-detected from email/calendar sync. The `source` and `source_id` columns enable deduplication during sync and distinguish user-confirmed from AI-detected interactions.

5. **`life_events` as a separate table** — life events (birthdays, job changes, milestones) are distinct from interactions: they happen to the contact rather than between the user and contact. Recurring events use `recurrence_rule` (iCalendar RRULE format).

6. **`reminders` with multiple trigger types** — reminders can be keep-in-touch cadence-based, life-event-triggered, follow-up-based, or AI-suggested. The `life_event_id` FK links event-triggered reminders to their source.

7. **`enrichment_log` for audit-safe enrichment** — when AI or sync enriches a contact (updated job title from LinkedIn, new email from signature), the change is logged with old/new values and a confidence score, allowing user review before application.

8. **`ai_insights` with optional `draft_message`** — AI-generated reconnect suggestions can include a drafted opening message, implementing the contextual reconnect feature that differentiates AI-native CRMs from generic reminder tools.

9. **`vcard_uid` on contacts** — the vCard UID enables CardDAV sync: the CRM can serve as a CardDAV endpoint (RFC 6352) allowing Apple Contacts, Thunderbird, and other clients to sync directly.

10. **14 tables** — the normalised schema separates concerns cleanly: contacts own their timeline (interactions + life events), reminders drive the notification engine, enrichment provides an audit trail, and AI insights feed the AI assistant. Each table is independently queryable for analytics and reporting.
