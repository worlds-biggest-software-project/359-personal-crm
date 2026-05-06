# Standards & API Reference

> Project: Personal CRM · Generated: 2026-05-04

## Industry Standards & Specifications

### ISO Standards

**No directly applicable ISO standards govern personal CRM or contact management software specifically.** However, the following ISO standards are relevant to data protection, security, and interoperability concerns that any personal CRM handling contact data must address:

- **ISO/IEC 27001 — Information Security Management Systems**
  URL: https://www.iso.org/isoiec-27001-information-security.html
  Provides the framework for securing sensitive personal relationship data. A personal CRM storing private contact details, interaction histories, and life events should be designed to support ISO 27001 compliance posture, including access controls, encryption at rest, and audit logging.

- **ISO/IEC 27701 — Privacy Information Management (extension to ISO 27001)**
  URL: https://www.iso.org/standard/71670.html
  Extends ISO 27001 with privacy-specific requirements aligned to GDPR and other privacy regulations. Directly relevant to a personal CRM that stores third-party individuals' personal data (contacts' birthdays, phone numbers, addresses, relationship notes).

- **ISO/IEC 29101 — Privacy Architecture Framework**
  URL: https://www.iso.org/standard/75293.html
  Defines architectural patterns for privacy-by-design in software systems. Relevant to designing a personal CRM that handles sensitive interpersonal data without exposing it to data brokers or advertising networks.

---

### W3C & IETF Standards

- **RFC 6350 — vCard Format Specification (v4.0)**
  URL: https://www.rfc-editor.org/rfc/rfc6350
  The canonical standard for representing contact information (names, addresses, phone numbers, email addresses, birthdays, URLs, photos). vCard 4.0 is the baseline interchange format for all contact imports/exports and should be the primary data model for contact records in a personal CRM. Supersedes vCard 2.1 and 3.0 (RFC 2426).

- **RFC 6352 — CardDAV: vCard Extensions to WebDAV**
  URL: https://www.rfc-editor.org/rfc/rfc6352
  Defines the CardDAV protocol for accessing and managing contact data over HTTP/WebDAV using vCard format. Implementing CardDAV support allows a personal CRM to sync bidirectionally with Apple Contacts, Google Contacts, Outlook, and any other CardDAV-compatible address book. This is the most important synchronisation standard for contact data interoperability.

- **RFC 6764 — Locating Services for CalDAV and CardDAV**
  URL: https://www.rfc-editor.org/rfc/rfc6764
  Specifies DNS SRV and well-known URI service discovery for CardDAV servers. Required for implementing a self-hosted personal CRM that clients can auto-discover as a CardDAV endpoint.

- **RFC 5545 — iCalendar (Internet Calendaring and Scheduling Core Object Specification)**
  URL: https://www.rfc-editor.org/rfc/rfc5545
  The standard data format for calendar events, to-dos, and journal entries (VEVENT, VTODO, VJOURNAL). Relevant for importing calendar events linked to contacts, and for exporting reminders and life events in a calendar-compatible format.

- **RFC 4791 — CalDAV (Calendaring Extensions to WebDAV)**
  URL: https://datatracker.ietf.org/doc/html/rfc4791
  Protocol for accessing and managing calendar data over WebDAV using iCalendar format. Implementing CalDAV read access enables a personal CRM to pull calendar events and automatically surface interactions with contacts.

- **RFC 6749 — OAuth 2.0 Authorization Framework**
  URL: https://www.rfc-editor.org/rfc/rfc6749
  The authorisation framework used by Google, Microsoft, LinkedIn, and virtually all major contact and calendar APIs. Any personal CRM integrating with Gmail, Outlook, Google Contacts, or Google Calendar must implement OAuth 2.0 flows.

- **RFC 7519 — JSON Web Token (JWT)**
  URL: https://www.rfc-editor.org/rfc/rfc7519
  Standard format for bearer tokens used in OAuth 2.0 and API authentication. Relevant to personal token authentication for REST API access (as used by Monica).

- **RFC 7807 — Problem Details for HTTP APIs**
  URL: https://www.rfc-editor.org/rfc/rfc7807
  Standard format for machine-readable error responses in HTTP APIs. Personal CRM REST APIs should follow this standard for consistent error reporting.

---

### Data Model & API Specifications

- **OpenAPI Specification 3.1 (OAS 3.1)**
  URL: https://spec.openapis.org/oas/v3.1.1.html
  The de-facto standard for documenting REST APIs. The personal CRM's REST API should be described using OAS 3.1, enabling automatic SDK generation, documentation tooling, and integration with API gateways. OAS 3.1 fully aligns with JSON Schema Draft 2020-12 for request/response schema validation.

- **JSON Schema (Draft 2020-12)**
  URL: https://json-schema.org/specification
  Used within OpenAPI 3.1 for defining contact record schemas, interaction schemas, reminder schemas, and API request/response bodies. Also useful for validating vCard-to-JSON representations.

- **JSON:API Specification**
  URL: https://jsonapi.org/
  A convention for building APIs in JSON that specifies how resources, relationships, and pagination should be structured. Monica's REST API uses a JSON response format consistent with this style. Adopting JSON:API reduces API design bikeshedding and improves integration consistency.

---

### Security & Authentication Standards

- **OAuth 2.0 (RFC 6749) + OAuth 2.1 (draft)**
  URL: https://oauth.net/2.1/
  The primary authentication standard for integrating with Gmail (Google), Outlook (Microsoft), and LinkedIn. OAuth 2.1 consolidates best-practice security improvements: PKCE required for all clients, implicit flow removed, refresh token rotation mandatory.

- **OpenID Connect 1.0 (OIDC)**
  URL: https://openid.net/specs/openid-connect-core-1_0.html
  Identity layer on top of OAuth 2.0 used for user authentication. Required for implementing social sign-in (Google, Microsoft account) and for verifying user identity in hosted personal CRM deployments.

- **GDPR — General Data Protection Regulation (EU 2016/679)**
  URL: https://gdpr-info.eu/
  The primary regulatory framework governing storage and processing of personal data about EU residents. A personal CRM that stores third-party individuals' personal data (names, emails, phone numbers, relationship notes) is acting as a data controller and must support data subject rights: access, erasure, portability, and rectification. Self-hosting capability directly addresses GDPR data residency concerns.

- **OWASP Top 10 (2021)**
  URL: https://owasp.org/www-project-top-10/
  The standard reference for web application security vulnerabilities. Particularly relevant risks for a personal CRM include Broken Access Control (A01), Injection (A03), Security Misconfiguration (A05), and Sensitive Data Exposure — given the highly personal nature of contact data.

- **NIST SP 800-63B — Digital Identity Guidelines (Authentication)**
  URL: https://pages.nist.gov/800-63-3/sp800-63b.html
  Provides guidance on authentication assurance levels. Relevant to implementing secure password policies and multi-factor authentication for a hosted personal CRM service.

---

### MCP Server Specifications

- **Model Context Protocol (MCP)**
  URL: https://modelcontextprotocol.io/
  Anthropic's open protocol for connecting AI assistants to external data sources and tools. An MCP server for a personal CRM would expose contact lookup, interaction history, and reminder management to AI assistants (Claude, Cursor, Zed), enabling conversational relationship queries such as "When did I last talk to Sarah?" or "Draft a follow-up for my lunch with James." This represents a significant AI-native integration opportunity with no current personal CRM implementation.

---

## Similar Products — Developer Documentation & APIs

### Monica (monicahq)

- **Description:** Open-source personal CRM built with Laravel. The most feature-complete self-hostable personal CRM available, covering contacts, life events, journals, gifts, reminders, and activity logs.
- **API Documentation:** https://www.monicahq.com/api
- **GitHub Repository:** https://github.com/monicahq/monica (AGPL-3.0)
- **Developer Guide:** https://docs.monicahq.com/developers/contribution-guide
- **Standards:** REST/JSON; OAuth 2.0 and personal tokens via Laravel Passport
- **Authentication:** OAuth 2.0 (via Laravel Passport), Personal Access Tokens
- **Notes:** API returns paginated JSON (10 items default, max 100 per page via `?limit=`). All access over HTTPS. The v4 API covers contacts, activities, reminders, notes, and relationship types.

---

### Dex

- **Description:** Cross-platform personal CRM with deep LinkedIn, email, and calendar sync; focused on professional relationship management with AI-powered meeting briefs.
- **API Documentation:** https://getdex.com/product/ (API mentioned; public docs limited)
- **Integration Guide:** Available via Zapier at https://zapier.com/apps/dex
- **Standards:** REST/JSON; no public OpenAPI spec found
- **Authentication:** API key (for Zapier integration)
- **Notes:** API supports extracting reminders and contact data. No publicly documented webhook system. Primary developer integration path is Zapier.

---

### HubSpot CRM

- **Description:** Commercial CRM platform widely used as an API reference for contact, company, and deal data models. HubSpot's Contacts API is one of the most mature REST CRM APIs available and is a useful reference architecture for personal CRM API design.
- **API Documentation:** https://developers.hubspot.com/docs/api-reference/latest/authentication/manage-oauth-tokens
- **Developer Portal:** https://developers.hubspot.com/
- **SDKs/Libraries:** Node.js SDK — https://github.com/HubSpot/hubspot-api-nodejs; Python, PHP, Ruby SDKs also available
- **Standards:** REST/JSON, OpenAPI 3.x; date-versioned endpoints (e.g. `/crm/objects/2026-03/contacts`)
- **Authentication:** OAuth 2.0 (30-minute access tokens), Private App Tokens for internal use
- **Notes:** HubSpot's 2026-03 API version introduces date-based versioning aligned with OAuth 2.1 best practices. Webhooks supported with up to 40 endpoints per user.

---

### Pipedrive

- **Description:** Sales-focused CRM with a well-documented REST API and webhook system. Useful as a reference for contacts, persons, and activity data models, and for webhook implementation patterns in a personal CRM.
- **API Documentation:** https://developers.pipedrive.com/docs/api/v1
- **Developer Portal:** https://developers.pipedrive.com/
- **Webhook Guide:** https://pipedrive.readme.io/docs/guide-for-webhooks-v2
- **Standards:** REST/JSON, OpenAPI 3.x specification available for Postman/Insomnia import
- **Authentication:** OAuth 2.0, API token
- **Notes:** Webhooks v2 provides improved reliability with reduced duplicates and better debugging. Max 40 webhooks per user. Strong reference implementation for event-driven CRM integrations.

---

### Google People API

- **Description:** Google's REST API for reading and writing contacts from a user's Google account. The primary integration target for importing contacts into a personal CRM, and for bidirectional contact sync with Android users.
- **API Documentation:** https://developers.google.com/people
- **OAuth Guide:** https://developers.google.com/identity/protocols/oauth2
- **CardDAV Guide:** https://developers.google.com/people/carddav
- **Standards:** REST/JSON; also supports CardDAV (RFC 6352)
- **Authentication:** OAuth 2.0; scopes include `contacts` and `contacts.readonly`
- **Notes:** Supports `people.connections.list`, `people.get`, `people.createContact`, `people.updateContact`, `people.deleteContact`. Delta queries supported for efficient sync. Google also exposes contacts via CardDAV for native address book clients.

---

### Microsoft Graph API (Outlook Contacts)

- **Description:** Microsoft's unified API for accessing Outlook contacts, calendar events, and people data. The primary integration target for Outlook and Microsoft 365 users seeking to import contact data into a personal CRM.
- **API Documentation:** https://learn.microsoft.com/en-us/graph/outlook-contacts-concept-overview
- **Contact Resource Reference:** https://learn.microsoft.com/en-us/graph/api/resources/contact?view=graph-rest-1.0
- **SDKs/Libraries:** Microsoft Graph SDK for JavaScript, Python, Java, Go — https://learn.microsoft.com/en-us/graph/sdks/sdks-overview
- **Standards:** REST/JSON, OData query parameters, OpenAPI spec available
- **Authentication:** OAuth 2.0 via Microsoft Entra ID (Azure AD)
- **Notes:** Supports standard CRUD operations on contact resources, change notifications (webhooks), and delta queries for incremental sync. The People API within Graph surfaces the most relevant people based on communication patterns, organisation hierarchy, and shared documents.

---

### LinkedIn Contacts API

- **Description:** LinkedIn's partner-restricted API for accessing a user's LinkedIn connections and contact data. Required for implementing automatic job change notifications and profile enrichment from LinkedIn.
- **API Documentation:** https://learn.microsoft.com/en-us/linkedin/shared/integrations/people/contacts-api
- **Developer Portal:** https://developer.linkedin.com/
- **Standards:** REST/JSON; OAuth 2.0
- **Authentication:** OAuth 2.0 (tokens expire after 60 days; refresh logic required)
- **Notes:** Access to the Contacts API requires LinkedIn Partner Programme approval — not available to independent developers without a business agreement. Many personal CRMs (Dex, Folk) use a browser extension scraping approach as an alternative to the official API, which carries ToS risk. The `contactExporterTasks` endpoint (POST to `https://api.linkedin.com/v2/contactExporterTasks`) generates an address book export.

---

## Notes

**CardDAV as a sync backbone:** Implementing a CardDAV server for the personal CRM would enable native sync with Apple Contacts, Google Contacts (via CardDAV endpoint), Thunderbird, and any other RFC 6352-compliant client. This is the cleanest interoperability path and avoids dependency on proprietary APIs. Monica v4 does not yet expose a CardDAV endpoint — this is a significant gap in the open-source personal CRM ecosystem.

**LinkedIn API access constraints:** LinkedIn's restriction of its Contacts API to approved partners is the most significant technical barrier in the personal CRM space. Browser extension approaches provide a workaround but create ongoing maintenance risk as LinkedIn updates its frontend. A personal CRM targeting LinkedIn integration should plan for this uncertainty and design the LinkedIn sync feature to be an optional enhancement rather than a core dependency.

**MCP opportunity:** At the time of research (May 2026), no personal CRM has published an MCP server. This is an emerging integration surface that would allow AI assistants to query relationship history, surface reconnect suggestions, and draft follow-up messages directly within AI chat interfaces. The first personal CRM to publish an MCP server will gain a significant distribution advantage in the AI-native tooling ecosystem.

**AGPL-3.0 constraints for hosted services:** Any hosted personal CRM built on Monica's codebase must publish its full source code under AGPL-3.0. Developers choosing to use Monica as a foundation should evaluate whether this is acceptable for their deployment model before committing to the architecture.
