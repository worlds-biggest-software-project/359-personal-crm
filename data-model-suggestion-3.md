# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Personal CRM · Created: 2026-05-25

## Philosophy

Every relationship action — logging an interaction, adding a reminder, detecting a job change, syncing an email thread, generating an AI reconnect suggestion — is captured as an immutable event in a single append-only event store. The current state of a contact's profile, timeline, and relationship health score is derived by replaying or projecting events into purpose-built read models (CQRS pattern). The event store is the source of truth; read models are disposable and rebuildable.

Relationship management is inherently temporal: users ask "when did I last talk to Sarah?", AI needs to reason over interaction sequences to detect relationship decay, and enrichment changes (job title updates, new email addresses) need to be traceable to their source. An event-sourced architecture makes these temporal queries natural — every state transition is preserved with its timestamp, actor, and context. When AI generates a reconnect suggestion, the event captures the reasoning context; when the user acts on it, that action is another event completing the loop.

The trade-off is query complexity: a contact's current profile can't be answered by a direct SELECT — it requires a materialised read model. But for a personal CRM where relationship history is the product, full audit trail is a privacy requirement (GDPR), and AI needs temporal context to generate meaningful insights, event sourcing provides capabilities that relational snapshots cannot replicate.

**Best for:** Teams building a personal CRM where full interaction history, AI-powered relationship intelligence, GDPR compliance (right to erasure via crypto-shredding), and the ability to retroactively recompute relationship scores from historical data are priorities.

**Trade-offs:**
- Pro: Complete relationship history — every interaction and change preserved
- Pro: AI correlation engine processes event streams for pattern detection
- Pro: GDPR right-to-erasure via crypto-shredding without data loss
- Pro: Relationship scores can be retroactively recomputed with new algorithms
- Pro: Read models can be rebuilt when new features are added
- Con: Contact profile requires materialised read models
- Con: Event replay for long-history users can be slow without snapshots
- Con: Higher storage costs — events are never deleted
- Con: More complex application code (command validation, event projection)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope format (ce_source, ce_type, ce_specversion, ce_time) |
| RFC 6350 (vCard 4.0) | Contact events carry vCard-compatible field names |
| RFC 6352 (CardDAV) | Read models serve CardDAV sync operations |
| RFC 5545 (iCalendar) | Reminder events use RRULE-compatible recurrence |
| OpenAPI 3.1 | REST API for commands and read model queries |
| OAuth 2.0 / OIDC | User auth and third-party API authorisation |
| JWT (RFC 7519) | Session and API tokens |
| ISO/IEC 27001 | Event store encryption and access control |
| ISO/IEC 27701 | Privacy-by-design via crypto-shredding |
| GDPR | Explicit consent events; crypto-shredding for erasure |
| OWASP Top 10 | Web application security baseline |
| MCP | AI assistant integration via event-derived read models |

---

## Event Store (Infrastructure)

```sql
CREATE TABLE event_store (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type         TEXT NOT NULL CHECK (stream_type IN (
                            'user','contact','interaction','reminder',
                            'enrichment','insight','sync','config'
                        )),
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    event_type          TEXT NOT NULL,
    event_data          JSONB NOT NULL,
    metadata            JSONB NOT NULL DEFAULT '{}',
    ce_source           TEXT NOT NULL DEFAULT '/personal-crm',
    ce_specversion      TEXT NOT NULL DEFAULT '1.0',
    ce_type             TEXT NOT NULL,
    ce_time             TIMESTAMPTZ NOT NULL DEFAULT now(),
    actor_id            UUID,
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','sync'
                        )),
    encryption_key_ref  TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_num)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_id, sequence_num);
CREATE INDEX idx_events_type ON event_store (event_type, created_at);
CREATE INDEX idx_events_actor ON event_store (actor_id, created_at);
CREATE INDEX idx_events_ce_type ON event_store (ce_type, ce_time);
```

---

## Stream Snapshots (Infrastructure)

```sql
CREATE TABLE stream_snapshots (
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    snapshot_data       JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_num)
);
```

---

## Projection Checkpoints (Infrastructure)

```sql
CREATE TABLE projection_checkpoints (
    projection_name     TEXT PRIMARY KEY,
    last_event_id       UUID NOT NULL,
    last_sequence_num   BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### User Stream
- `user_registered` — profile, auth method, timezone
- `user_settings_changed` — notification prefs, default cadence, digest frequency
- `user_gdpr_consent_given` — consent timestamp, data region
- `user_erasure_requested` — triggers crypto-shredding
- `user_deactivated`

### Contact Stream
- `contact_created` — name, email, phone, company, relationship_type, how_we_met
- `contact_updated` — changed fields with old/new values
- `contact_archived` — soft archive with reason
- `contact_restored` — unarchive
- `contact_merged` — two contacts merged, source references preserved
- `contact_deleted` — hard deletion event
- `contact_tagged` — tag added
- `contact_untagged` — tag removed
- `contact_grouped` — added to group
- `contact_ungrouped` — removed from group
- `contact_starred` — marked as starred
- `contact_unstarred`

### Interaction Stream
- `interaction_logged` — type, occurred_at, subject, notes, mood, duration, location, source
- `interaction_auto_detected` — email/calendar sync detected an interaction
- `interaction_confirmed` — user confirmed auto-detected interaction
- `interaction_updated` — manual correction
- `interaction_deleted` — removed from timeline
- `interaction_ai_summarised` — AI generated a summary for an email/meeting interaction

### Reminder Stream
- `reminder_created` — type, title, due_date, cadence, contact_id
- `reminder_completed` — user acknowledged and acted
- `reminder_snoozed` — postponed with new due_date
- `reminder_dismissed` — user dismissed without acting
- `reminder_auto_generated` — system generated from cadence or life event
- `reminder_ai_suggested` — AI generated with context and optional draft message

### Enrichment Stream
- `enrichment_detected` — source, field, old_value, new_value, confidence
- `enrichment_applied` — user accepted the enrichment
- `enrichment_rejected` — user rejected the enrichment
- `enrichment_auto_applied` — high-confidence enrichment applied automatically

### Insight Stream
- `reconnect_suggested` — AI generated reconnect suggestion with draft message
- `meeting_prep_generated` — AI brief before calendar event
- `relationship_risk_flagged` — AI detected relationship decay
- `weekly_digest_generated` — summary of relationship activity
- `network_insight_detected` — pattern across multiple contacts
- `insight_read` — user viewed the insight
- `insight_actioned` — user acted on the insight
- `insight_dismissed` — user dismissed
- `query_asked` — natural-language relationship query
- `query_answered` — AI response with context

### Sync Stream
- `account_connected` — provider, scopes, OAuth completed
- `sync_completed` — provider, entries synced, duration_ms
- `sync_failed` — error, retry_count
- `account_disconnected` — reason
- `contacts_imported` — source (csv, vcard, google, apple), count, duplicates_found

---

## Read Model: Contact Profiles

```sql
CREATE TABLE rm_contact_profiles (
    user_id             UUID NOT NULL,
    contact_id          UUID NOT NULL,
    display_name        TEXT NOT NULL,
    first_name          TEXT,
    last_name           TEXT,
    email_primary       TEXT,
    phone_primary       TEXT,
    company             TEXT,
    job_title           TEXT,
    avatar_url          TEXT,
    relationship_type   TEXT,
    relationship_score  INTEGER,
    last_interaction_at TIMESTAMPTZ,
    is_starred          BOOLEAN NOT NULL DEFAULT FALSE,
    is_archived         BOOLEAN NOT NULL DEFAULT FALSE,
    profile_json        JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "date_of_birth": "1985-03-15", "anniversary": "2015-06-20",
    --   "linkedin_url": "...", "how_we_met": "...",
    --   "interests": ["sailing", "wine"],
    --   "custom_fields": {"Diet": "Vegetarian"}
    -- }
    tags                TEXT[] NOT NULL DEFAULT '{}',
    groups              TEXT[] NOT NULL DEFAULT '{}',
    interactions_json   JSONB NOT NULL DEFAULT '[]',
    -- last 20 interactions for timeline display
    life_events_json    JSONB NOT NULL DEFAULT '[]',
    reminders_json      JSONB NOT NULL DEFAULT '[]',
    enrichment_json     JSONB NOT NULL DEFAULT '[]',
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, contact_id)
);
CREATE INDEX idx_rm_contacts_name ON rm_contact_profiles USING GIN (
    to_tsvector('english', coalesce(first_name,'') || ' ' || coalesce(last_name,'') || ' ' || coalesce(company,''))
);
CREATE INDEX idx_rm_contacts_score ON rm_contact_profiles (user_id, relationship_score);
CREATE INDEX idx_rm_contacts_interaction ON rm_contact_profiles (user_id, last_interaction_at);
CREATE INDEX idx_rm_contacts_tags ON rm_contact_profiles USING GIN (tags);
```

---

## Read Model: Relationship Dashboard

```sql
CREATE TABLE rm_relationship_dashboard (
    user_id             UUID NOT NULL PRIMARY KEY,
    total_contacts      INTEGER NOT NULL DEFAULT 0,
    active_contacts     INTEGER NOT NULL DEFAULT 0,
    overdue_reminders   INTEGER NOT NULL DEFAULT 0,
    at_risk_contacts    INTEGER NOT NULL DEFAULT 0,
    upcoming_events_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "contact_id": "uuid", "contact_name": "John Doe",
    --   "event_type": "birthday", "event_date": "2026-06-15",
    --   "days_until": 21
    -- }]
    overdue_json        JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "contact_id": "uuid", "contact_name": "Sarah Chen",
    --   "days_overdue": 15, "reminder_title": "Reconnect with Sarah",
    --   "ai_context": "Last discussed partnership. Follow up on proposal."
    -- }]
    recent_interactions_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "contact_id": "uuid", "contact_name": "Mike Johnson",
    --   "type": "coffee", "occurred_at": "2026-05-23",
    --   "subject": "Quarterly catch-up"
    -- }]
    weekly_stats_json   JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "interactions_logged": 8, "contacts_added": 2,
    --   "reminders_completed": 5, "insights_actioned": 3,
    --   "enrichments_applied": 1
    -- }
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model: Interaction Analytics

```sql
CREATE TABLE rm_interaction_analytics (
    user_id             UUID NOT NULL,
    period_type         TEXT NOT NULL CHECK (period_type IN ('weekly','monthly')),
    period_start        DATE NOT NULL,
    interactions_json   JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "total": 15,
    --   "by_type": {"email": 8, "meeting": 3, "call": 2, "coffee": 2},
    --   "by_source": {"manual": 5, "gmail_sync": 8, "calendar_sync": 2},
    --   "unique_contacts": 10,
    --   "avg_mood": "good",
    --   "top_contacts": [
    --     {"contact_id": "uuid", "name": "John Doe", "count": 4},
    --     {"contact_id": "uuid", "name": "Sarah Chen", "count": 3}
    --   ]
    -- }
    relationship_health_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "avg_score": 62, "score_trend": "improving",
    --   "contacts_improved": 8, "contacts_declined": 3,
    --   "newly_at_risk": ["uuid", "uuid"],
    --   "recovered": ["uuid"]
    -- }
    network_json        JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "contacts_added": 5, "contacts_archived": 1,
    --   "enrichments_applied": 3,
    --   "tags_distribution": {"investor": 12, "college": 8, "family": 15}
    -- }
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, period_type, period_start)
);
```

---

## Read Model: AI Insight Feed

```sql
CREATE TABLE rm_insight_feed (
    user_id             UUID NOT NULL,
    insight_id          UUID NOT NULL,
    insight_type        TEXT NOT NULL,
    contact_id          UUID,
    contact_name        TEXT,
    title               TEXT NOT NULL,
    body                TEXT NOT NULL,
    draft_message       TEXT,
    confidence          NUMERIC(4,3),
    is_read             BOOLEAN NOT NULL DEFAULT FALSE,
    is_actioned         BOOLEAN NOT NULL DEFAULT FALSE,
    context_json        JSONB,
    -- {
    --   "last_interaction": "2026-04-15",
    --   "days_since_contact": 40,
    --   "trigger": "cadence_exceeded + job_change_detected",
    --   "relationship_score_before": 45
    -- }
    llm_model           TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, insight_id)
);
CREATE INDEX idx_insight_feed_unread ON rm_insight_feed (user_id)
    WHERE is_read = FALSE;
```

---

## Read Model: Sync Status

```sql
CREATE TABLE rm_sync_status (
    user_id             UUID NOT NULL,
    provider            TEXT NOT NULL,
    status              TEXT NOT NULL,
    last_sync_at        TIMESTAMPTZ,
    total_synced        BIGINT NOT NULL DEFAULT 0,
    last_sync_entries   INTEGER,
    error_message       TEXT,
    scopes              TEXT[] NOT NULL DEFAULT '{}',
    connected_at        TIMESTAMPTZ,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, provider)
);
```

---

## Example Event Sequences

### New contact with first interaction and reminder

```
1. contact_created      {stream: contact, user: U1}
   → name, email, company, relationship_type, how_we_met
   → rm_contact_profiles row created
   → rm_relationship_dashboard.total_contacts incremented

2. contact_tagged       {stream: contact, user: U1}
   → tag: "investor"
   → rm_contact_profiles.tags updated

3. interaction_logged   {stream: interaction, user: U1}
   → type: coffee, subject: "Intro meeting", mood: great
   → rm_contact_profiles.interactions_json prepended
   → rm_contact_profiles.last_interaction_at updated
   → rm_relationship_dashboard.recent_interactions_json updated

4. reminder_created     {stream: reminder, user: U1}
   → type: keep_in_touch, cadence: 14 days
   → rm_contact_profiles.reminders_json updated
```

### Email sync → AI insight → user action

```
1. sync_completed       {stream: sync, user: U1, actor: system}
   → provider: gmail, entries_synced: 3 new email threads
   → rm_sync_status updated

2. interaction_auto_detected {stream: interaction, user: U1, actor: sync}
   → 3 email interactions with 2 contacts detected
   → rm_contact_profiles.interactions_json updated for each contact

3. interaction_ai_summarised {stream: interaction, user: U1, actor: ai}
   → AI summary: "Discussed Q3 partnership proposal. John agreed to intro."
   → interaction event enriched with ai_summary

4. reconnect_suggested  {stream: insight, user: U1, actor: ai}
   → "Sarah hasn't responded to your partnership proposal for 12 days.
   →  Draft: 'Hi Sarah, wanted to follow up on the Q3 partnership...'"
   → rm_insight_feed row created

5. insight_actioned     {stream: insight, user: U1}
   → user sent the follow-up email
   → rm_insight_feed.is_actioned = true
```

### GDPR erasure via crypto-shredding

```
1. user_erasure_requested {stream: user, user: U1}
   → encryption_key_ref for U1's events is destroyed
   → all events with that key become undecryptable
   → all read models for U1 are deleted
   → audit entry preserved (erasure event itself unencrypted)
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_contact_profiles, rm_relationship_dashboard, rm_interaction_analytics, rm_insight_feed, rm_sync_status |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Contact stream as the primary aggregate** — each contact is a stream with its own event history. Contact-level events (created, updated, tagged, merged) form the contact's identity timeline, while interaction and reminder events reference the contact stream.

2. **Separate interaction stream** — interactions are the most frequently created events and benefit from their own stream type. The interaction stream supports cross-contact queries ("all my interactions this week") that a contact-scoped stream would make difficult.

3. **`rm_contact_profiles` as the primary read model** — the contact profile is the most accessed view. Materialising it with the last 20 interactions, upcoming reminders, and enrichment history means the profile page is a single-row read, matching the JSONB hybrid model's performance.

4. **`rm_relationship_dashboard` as a single-row per user** — the dashboard (overdue reminders, at-risk contacts, upcoming events, recent interactions, weekly stats) is computed from event projections and cached as one row per user for instant loading.

5. **`rm_interaction_analytics` for weekly/monthly trend data** — interaction frequency, relationship health trends, and network growth are pre-computed per period so the analytics views don't require on-the-fly event replay.

6. **Enrichment as events** — every enrichment detection, application, and rejection is an event, creating a complete audit trail of how contact data was modified by AI, sync, or manual entry. This supports GDPR accountability requirements.

7. **`encryption_key_ref` for GDPR crypto-shredding** — per-user encryption keys enable right-to-erasure: destroying the key renders all events undecryptable without deleting event store rows, preserving system integrity.

8. **CloudEvents envelope** — every event carries `ce_source`, `ce_specversion`, `ce_type`, and `ce_time` for interoperability. Relationship events can be published to MCP-connected AI assistants using a standard envelope.

9. **Insight stream with action tracking** — AI-generated insights (reconnect suggestions, meeting prep, risk flags) are events, and user actions on those insights (read, actioned, dismissed) are also events. This creates a feedback loop for AI quality improvement.

10. **8 tables (3 infrastructure + 5 read models)** — the event-sourced architecture separates the write path (event store) from the read path (materialised views), enabling each to scale independently. Read models are disposable and rebuildable from the event store.
