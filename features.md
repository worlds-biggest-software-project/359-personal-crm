# Personal CRM — Feature & Functionality Survey

> Candidate #359 · Researched: 2026-05-04

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Monica | Open-source personal CRM | AGPL-3.0 / Freemium hosted | https://www.monicahq.com/ |
| Dex | Personal CRM (professional focus) | Proprietary SaaS | https://getdex.com/ |
| Folk | AI-native CRM (personal + team) | Proprietary SaaS | https://www.folk.app/ |
| Covve | Personal relationship CRM | Proprietary SaaS / Freemium | https://covve.com/ |
| Clay (now Mesh) | Data-enrichment personal CRM | Proprietary SaaS | https://me.sh/ |
| LeadDelta | LinkedIn-first personal CRM | Proprietary SaaS | https://leaddelta.com/ |
| Streak | Gmail-embedded CRM | Proprietary SaaS | https://www.streak.com/ |
| Orvo | AI-first professional relationship CRM | Proprietary SaaS | https://www.getorvo.com/ |

---

## Feature Analysis by Solution

### Monica

**Core features**
- Rich contact profiles with custom fields, relationship labels, and social links
- Life event tracking: birthdays, anniversaries, job changes, and custom milestones with automatic reminders
- Activity logging: calls, meals, meetings, and user-defined activity types against any contact
- Journaling system with entries linked to specific contacts (tag people in journal entries)
- Gift tracking: record gift ideas and given gifts per contact
- Debt tracking: log money owed or owed to you across contacts
- Reminder engine with configurable cadences per contact
- Company and team relationship grouping
- Import from vCard, CSV, Google Contacts, and Outlook

**Differentiating features**
- Deep personal life tracking (gifts, debts, emotions per interaction) far beyond professional CRMs
- Open-source and self-hostable — strong privacy story for sensitive personal data
- Journal entries linked directly to contacts so life events and interactions stay in context

**UX patterns**
- Dashboard summarising upcoming reminders, recent activity, and key life events
- Contact-centric design: all interactions, notes, reminders, and events appear on one contact timeline
- Simple onboarding with immediate import from address book
- Progressive disclosure: basic contact view hides advanced fields until expanded

**Integration points**
- REST API with OAuth 2.0 and personal token authentication
- CardDAV/vCard import/export
- Self-hosted Docker deployment for full data control
- No native third-party integrations (email, calendar) in current v4 — community-built connectors only

**Known gaps**
- No mobile app (web-only, responsive but not optimised for mobile)
- No email or calendar sync — all interaction logging is manual
- No enrichment (LinkedIn, professional data not auto-populated)
- No LinkedIn integration
- No AI features in the current release
- Lacks team/collaboration features by design

**Licence / IP notes**
- AGPL-3.0: self-hosted deployments can be modified; any public service derived from Monica must also be open-sourced under AGPL-3.0

---

### Dex

**Core features**
- Contact consolidation across email, calendar, LinkedIn, Facebook, Instagram, WhatsApp, and SMS into unified profiles
- Keep-in-touch reminders with configurable reconnection cadences per contact
- Pre-meeting briefs: AI-generated summaries of recent interactions before a meeting
- Automatic job change notifications when LinkedIn connections change roles
- Note-taking and custom field support per contact
- Browser extension for saving contacts from LinkedIn, Twitter, and other web pages
- Cross-platform sync across iOS, Android, macOS, Windows, and web
- iMessage Sync Utility for capturing Apple messages

**Differentiating features**
- Best-in-class LinkedIn sync — automatically pulls updates for job titles, companies, and profile photos
- Pre-meeting brief AI assistant aggregates email threads, calendar history, notes, and LinkedIn activity
- iMessage integration (unique among personal CRMs)
- Single-person use focus — no shared workspace, intentionally solo

**UX patterns**
- Inbox-like interaction feed per contact showing emails, messages, and meetings in chronological order
- Reminder badges on contacts overdue for reconnection
- Keyboard shortcut-heavy for power users
- Strong mobile-first design

**Integration points**
- Gmail, Outlook, Google Calendar, Outlook Calendar sync
- LinkedIn, Facebook, Instagram, Twitter profile sync
- WhatsApp, iMessage, SMS message capture
- Browser extension (Chrome, Safari)
- Zapier integration for workflow automation
- Open API for custom integrations

**Known gaps**
- No collaboration or team features — explicitly single-user
- No advanced reporting or analytics dashboard
- No relationship graph or network visualisation
- No voice note or transcription features
- No self-hosting option

**Licence / IP notes**
- Proprietary; no public API documentation suggesting planned ecosystem

---

### Folk

**Core features**
- Unified contact timeline aggregating email, calendar, LinkedIn, and WhatsApp interactions
- folkX Chrome extension for one-click contact capture and enrichment from web pages
- Magic Fields: AI-powered custom fields that auto-populate based on user-defined prompts
- Follow-up assistant: AI detects stale conversations with pending next steps and drafts follow-up messages in the user's tone
- Recap assistant: AI scans recent emails, meetings, notes, WhatsApp, and LinkedIn to produce a structured relationship brief
- Pipeline view (Kanban) for tracking deal or relationship stages
- Automatic contact enrichment: job titles, company names, emails, and phone numbers (85–90% accuracy)
- Team workspace with shared contact lists and pipelines

**Differentiating features**
- Magic Fields are a powerful differentiator — AI can populate any custom field with a natural language prompt
- Follow-up AI drafts are generated in the user's writing tone (learned from email history)
- Dual-mode positioning for solo professionals and small teams
- Strong AI enrichment pipeline with high claimed accuracy

**UX patterns**
- Spreadsheet-like contact list with inline editing
- AI panel accessible from any contact record
- Team-oriented default layout (may feel overbuilt for personal use)
- Progressive onboarding via guided pipeline setup

**Integration points**
- Gmail, Outlook, Google Calendar sync
- LinkedIn via folkX extension
- WhatsApp sync
- Zapier, Make (Integromat)
- REST API (team/enterprise plans)
- Webhooks (team/enterprise plans)

**Known gaps**
- No mobile app — web-only, which is a significant gap for personal use
- Instagram, iMessage, and SMS integrations absent
- Solo user plan ($24/mo) includes team features but lacks key personal CRM features (mobile app, reminder-first UI)
- Pricing structured for teams; expensive for individual personal use

**Licence / IP notes**
- Proprietary SaaS; no open-source components

---

### Covve

**Core features**
- Smart reminders triggered by time since last interaction with configurable frequency
- News engine: monitors 150+ news sources and notifies user when a contact's company or name appears in the news
- Business card scanner with OCR for adding new contacts from physical cards
- Digital business card for sharing your own contact details
- Call logging with follow-up note capture
- Weekly networking stats (contacts added, interactions logged)
- Integration with Google Contacts, Zoho CRM, Salesforce, HubSpot, Pipedrive, and Marketo

**Differentiating features**
- News engine for contact-relevant news is unique in the personal CRM space
- Business card scanning with solid OCR is a practical field feature
- CRM bridge integrations (Salesforce, HubSpot, Pipedrive) let Covve serve as a personal layer on top of enterprise CRMs

**UX patterns**
- Mobile-first design (strong iOS and Android apps)
- Notification-driven workflow: home screen highlights who to reach out to today
- Minimal setup friction; designed for non-technical users

**Integration points**
- Google Contacts sync
- Enterprise CRM connectors: Salesforce, HubSpot, Pipedrive, Zoho CRM, Odoo, Marketo
- CSV import/export
- Digital business card sharing via link/QR code

**Known gaps**
- No email or calendar sync (interactions must be manually logged)
- No AI writing assistance or follow-up drafting
- No journaling or life events tracking
- No relationship graph or network map
- Limited note-taking capability compared to Monica or Dex

**Licence / IP notes**
- Proprietary; free tier available, pro at $12.99/month

---

### Clay (Mesh)

**Core features**
- Automatic contact aggregation from email, calendar, LinkedIn, and Twitter — zero manual data entry model
- Relationship strength scoring based on communication frequency and recency
- Calendar context: links contacts to upcoming meetings for pre-meeting prep
- Web enrichment via Claygent AI agent (scrapes public web data to enrich profiles)
- Data enrichment waterfall across multiple providers for email, phone, and company data
- Job change signals
- HTTP API and webhooks (Growth plan and above)
- CRM auto-sync to Salesforce, HubSpot (Growth plan)

**Differentiating features**
- Zero-manual-entry philosophy — the most automated personal CRM for professionals
- Claygent AI agent browses the web to enrich contact profiles autonomously
- Best for founders, investors, and salespeople managing hundreds of professional relationships

**UX patterns**
- Spreadsheet-style data view (table-based) which is powerful but has a steep learning curve
- Complexity hidden behind clean table UI but requires significant setup time
- Not reminder-first — more of a data platform than a relationship nudge tool

**Integration points**
- Gmail, Google Calendar, Outlook, LinkedIn, Twitter/X sync
- CRM sync: Salesforce, HubSpot (Growth plan)
- HTTP API, webhooks (Growth plan)
- Zapier

**Known gaps**
- High pricing for personal use ($167+/mo for core features)
- Very steep learning curve — consistent review complaint
- Poor customer support (Trustpilot 2.5/5)
- Phone enrichment fails 30–40% of the time, still charges credits
- Focused on professional networking; weak for personal/social relationships
- No self-hosting option

**Licence / IP notes**
- Proprietary SaaS; credit-based enrichment model adds variable cost

---

### LeadDelta

**Core features**
- LinkedIn network management: import, tag, and organise all LinkedIn connections
- Segment connections by industry, location, last interaction date, and custom tags
- Smart Inbox for LinkedIn direct messages
- Bulk messaging in batches of 25 (within LinkedIn rate limits)
- Job change notifications for LinkedIn connections
- AI network search across all connections, notes, tags, and past roles
- Access to 500M-person lead database (Business plan)
- Team workspace with shared LinkedIn network visibility

**Differentiating features**
- Most comprehensive LinkedIn-native CRM — directly operates on LinkedIn connection data
- Smart Inbox brings LinkedIn messaging into a dedicated CRM view
- AI-powered cross-workspace search surfacing hidden connections and warm paths

**UX patterns**
- LinkedIn-mirroring layout: familiar to power LinkedIn users
- Tag-based organisation (colour-coded, filterable)
- Chrome extension for in-platform LinkedIn use

**Integration points**
- LinkedIn (primary data source)
- CSV import/export
- Zapier integration
- Team collaboration workspace

**Known gaps**
- Entirely LinkedIn-dependent — no email, calendar, WhatsApp, or non-LinkedIn interaction tracking
- No life events, journaling, or personal relationship features
- No mobile app
- No self-hosting option

**Licence / IP notes**
- Proprietary SaaS; $17.50–$99/month depending on plan

---

### Streak

**Core features**
- Fully embedded inside Gmail — no context switching
- Customisable pipelines (Kanban columns inside Gmail view)
- Email and link tracking (open/click notifications)
- Mail merge with automatic follow-up sequences
- Task management with reminders and deadlines
- AI co-pilot for smart data entry and deal summaries
- LinkedIn integration (contact import, added February 2026)
- Reports and analytics dashboard

**Differentiating features**
- Zero UI switching — entire CRM lives inside Gmail inbox
- Email tracking (open receipts, link clicks) native to Gmail
- Mail merge + sequence automation without leaving email

**UX patterns**
- Pipeline boxes appear as coloured labels in the Gmail inbox
- Contact records open as sidebars within Gmail compose view
- Power-user keyboard shortcuts

**Integration points**
- Gmail (primary — exclusive dependency)
- Google Calendar, Google Drive
- LinkedIn (one-way contact import)
- Zapier, Make
- Chrome extension only

**Known gaps**
- Works only with Gmail — no Outlook, Apple Mail, or other clients
- Free CRM tier removed in 2024–2025; personal use now requires paid plan ($588/year)
- No keep-in-touch reminders based on interaction cadence
- No life events, journaling, or personal relationship tracking
- No mobile app beyond Gmail mobile
- No AI-generated reconnect prompts or relationship health indicators

**Licence / IP notes**
- Proprietary SaaS; pricing optimised for sales teams not personal use

---

### Orvo

**Core features**
- Stakeholder mapping with network visualisation showing relationship ecosystem
- Four AI intelligence modules: relationship coach, career strategist, stakeholder analyst, meeting prep advisor
- AI-generated meeting prep briefs pulling from interaction history
- Voice transcription for hands-free note capture after meetings or calls
- Opportunities board: track deals, introductions, and career opportunities linked to contacts
- Command Centre: daily priority view surfacing most important relationship actions
- AI-generated email suggestions and conversation starters
- Smart nudges for reconnecting at contextually appropriate moments
- PDF export of stakeholder maps for stakeholder presentations

**Differentiating features**
- Most sophisticated AI module stack of any personal CRM (four distinct AI advisors)
- Voice transcription for note-logging is unique and valuable for field use
- Stakeholder mapping with exportable network visualisations
- Career intelligence framing positions it for professional advancement use cases

**UX patterns**
- Dashboard-first layout with Command Centre as home screen
- Visual network map accessible from any contact
- Voice input prominently featured

**Integration points**
- Email and calendar sync
- WhatsApp integration
- No LinkedIn sync (notable gap)
- No Zapier integration

**Known gaps**
- No LinkedIn sync (significant given competitor coverage)
- No Zapier/Make automation
- No team collaboration features
- Smaller ecosystem compared to Dex or Folk

**Licence / IP notes**
- Proprietary SaaS; $19–39/month

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Contact profiles with notes, tags, and custom fields
- Configurable keep-in-touch reminders (per-contact cadence)
- Interaction logging (manual note entry with date and type)
- Import from CSV, Google Contacts, or vCard
- Basic tagging and contact grouping
- Mobile app (iOS and Android) with sync
- Birthday and anniversary reminders

### Differentiating Features
- AI follow-up drafting in the user's writing tone (Folk)
- Automatic enrichment from LinkedIn and web data (Dex, Clay, Folk)
- Pre-meeting AI briefs aggregating all interaction context (Dex, Orvo)
- Voice transcription for hands-free note capture (Orvo)
- Open-source, self-hostable deployment for privacy (Monica)
- Contact-relevant news monitoring (Covve)
- Business card scanning with OCR (Covve)
- Stakeholder mapping with visual network graphs (Orvo)
- Gmail-native zero-switching CRM experience (Streak)
- Zero-manual-entry data aggregation (Clay/Mesh)

### Underserved Areas / Opportunities
- **Unified personal + professional relationship management** — most tools optimise for one or the other; no tool handles family, friends, and professional contacts with equal depth
- **Conversation intelligence with consent** — summarising voice/video calls and linking takeaways to contacts (opt-in transcription) is absent from most tools
- **Relationship graph visualisation** — only Orvo offers a visual map; it is widely requested but rarely well-executed
- **Gift and occasion planning** — Monica tracks gifts but no tool offers gift suggestions based on known interests
- **Mobile-first personal CRM** — Monica is web-only; Folk has no app; the personal use case demands strong mobile UX for in-the-moment note capture
- **Contextual reconnect reasons** — tools give generic "time to reconnect" nudges; no tool automatically surfaces a personalised reason to reach out (e.g. detected job change + suggested message)
- **Open-source AI-native personal CRM** — Monica is open source but has no AI; AI tools are all proprietary SaaS; no open-source AI-native option exists

### AI-Augmentation Candidates
- **Manual interaction logging** → auto-import and summarise email threads and calendar meetings per contact
- **Generic follow-up reminders** → AI-generated contextual reconnect suggestions with drafted opening lines
- **Static contact profiles** → continuously enriched profiles from email signatures, email content, and public sources
- **Hand-written notes** → voice transcription and AI structuring (key topics, action items, emotional tone)
- **Relationship health judgement** → AI scoring of relationship depth and decay risk based on interaction patterns
- **Meeting preparation** → AI brief generation from all interaction history before a calendar event

---

## Legal & IP Summary

No patent concerns were identified in this survey. Monica is released under AGPL-3.0, which requires derivative works distributed as a service to publish their source code — this is a meaningful constraint for any hosted service built on top of Monica. All other tools surveyed are proprietary SaaS products with no publicly disclosed patents. The core CRM concepts (contact management, reminders, tagging) are not patentable. AI-specific features such as follow-up drafting and enrichment rely on general LLM capabilities rather than proprietary inventions. Open-source developers may use the AGPL-3.0 Monica codebase as a foundation provided they comply with its licence obligations; building a new tool inspired by Monica's feature set without copying its code carries no IP risk.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Rich contact profiles: notes, tags, custom fields, relationship type labels
- Keep-in-touch reminder engine with per-contact cadence and event-based triggers
- Life event tracking: birthdays, anniversaries, milestones, job changes
- Interaction log with manual entry (calls, meetings, messages) and emotion/mood tag
- Import from CSV, Google Contacts, vCard, and Apple Contacts
- Mobile-first UI (iOS and Android) with offline support and background sync
- Self-hosting option (Docker) for privacy-sensitive users

**Should-have (v1.1)**
- Email and calendar sync (Gmail, Outlook) to auto-detect recent interactions and surface them for logging
- AI follow-up drafting: contextual reconnect suggestions with personalised opening message draft
- LinkedIn sync for job title, company, and profile photo updates
- Contact enrichment from email signatures and public sources
- Basic relationship health score (based on interaction frequency vs. target cadence)

**Nice-to-have (backlog)**
- Relationship network graph visualisation with connection strength
- Voice transcription for in-the-moment note capture
- AI meeting prep brief (aggregated before calendar events)
- Gift tracking and occasion-based suggestion engine
- Business card scanning with OCR
- Contact-relevant news monitoring (news engine)
- Zapier/Make webhook integration for workflow automation
