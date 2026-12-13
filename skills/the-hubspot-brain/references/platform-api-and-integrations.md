# Platform, API and Integrations

As of 2026-11-02. Items marked **[verify]** come from research notes or earlier docs and were not re-read in the
official developer docs on this date; check before quoting to a client. Everything else is from
developers.hubspot.com, the developer changelog, the Product & Services catalog or the Knowledge Base.
Doc pages have Markdown twins (append `.md`); index: `https://developers.hubspot.com/docs/llms.txt`.

## Table of contents

1. Platform overview 2026
2. Authentication
3. CRM API essentials
4. Rate limits, quotas and the patterns that survive them
5. Webhooks, events and custom code
6. Integration architecture decision guide
7. Migration into HubSpot
8. Monitoring and operations
9. Deprecation radar
10. Sources

## 1. Platform overview 2026

### 1.1 Date-based API versioning (DBV)

| Item | Fact |
|---|---|
| URL format | `/YYYY-MM/` prefix: `https://api.hubapi.com/crm/2026-09/objects/contacts`; betas = next release date + `-beta` (`/2026-09-beta/`, `/2027-03-beta/`) |
| Cadence | new GA version every **March and September** |
| Lifecycle | **Current** 6 months (bugs, reliability, security) → **Supported** (critical fixes only) → **Unsupported** 18 months after GA (project uploads on that version fail; running apps may keep working) |
| Versions live | `2026-03` (Mar 30, 2026), `2026-09` (Sept 8, 2026, current; 44 APIs moved to stable); public betas on `2027-03-beta`: Lead Scoring, Contracts, AEO, Marketing Forms, Automation Workflows, Scheduler, Subscriptions Lifecycle, Activity Auto Associations |
| Legacy v1–v4 | still served at old URLs (`/crm/v3/...`) but on the end-of-support path (1.2) |
| Docs | `docs/api-reference/latest/...` = newest GA; pin the dated version in production code, review every March/September |

### 1.2 Legacy APIs and apps: what ends when

| Item | Status / date |
|---|---|
| v1–v3 APIs, legacy public apps, legacy private apps | unsupported since Sept 15, 2026; **enforcement (shutdown) Sept 2027** |
| v4 APIs | support ends **Mar 30, 2027** → `2026-09` |
| OAuth v1 token endpoints | deprecated May 12, 2026; **sunset Feb 16, 2027** → `/oauth/2026-03/token` |
| Projects platform ≤2025.2 | migrate to `2026.09` by **Mar 2027** |

### 1.3 Projects platform (the standard app model)

- Apps are **projects** (`hsproject.json`, `@hubspot/cli`, `hs project upload/deploy`), platform versions
  `2026.09` current (Sept 8, 2026), `2026.03` and `2025.2` supported, `2025.1` sunset Aug 1, 2026.
- Distribution **private** (own portal, static token) or **public** (OAuth, Marketplace). Components: app cards / UI extensions (React), **app actions** (beta; run on selected records in list views), app
  objects, webhooks, serverless functions (back since 2026.03), **`mcp-server`** (expose your remote MCP tools to
  Agent Hub agents), agent tools.
- **User-level apps** (`isUserLevel: true`, GA Sept 2026): act as the installing user; permissions enforced at
  runtime (e.g. "Edit Associations"). Required for the Sequences and Email Templates APIs.
- Cap **100 project apps + Service Keys + MCP connectors per account**. Service Keys replace legacy private apps (2.1).

### 1.4 HubSpot MCP server (mcp.hubspot.com)

| | |
|---|---|
| URL / auth / clients | `https://mcp.hubspot.com`, OAuth (PKCE) via a connector created in HubSpot (AI client handles sign-in); powers the official Claude, ChatGPT, Copilot, Gemini connectors; any MCP client can connect; write access GA Apr 13, 2026 (secondary source) |
| Can do (2026-09) | read/create/update contacts, companies, deals, tickets, custom and activatable objects, activities; manage properties and pipelines; landing pages, campaigns, marketing email, quotes; conversations read-only; acts with the signed-in user's permissions; re-authenticate to pick up new scopes |
| Cannot / caveats | no webhooks or background jobs (request-driven by the AI client); not a bulk loader (no batch/import semantics, user rate limits); Sensitive Data only via ChatGPT/Claude/Copilot connectors (public beta Oct 2026, read-only, Super Admin opt-in), Gemini and generic MCP clients get engagements only; counts toward the 100 cap |

Provenance: docs/developer-tooling/platform/versioning, docs/build-with-ai/remote-mcp-server (both read
2026-11-02); changelog "legacy APIs and legacy apps: what's going unsupported and when"; research/02 §4.

## 2. Authentication

### 2.1 Service Keys and private-distribution apps (internal integrations)

- Create: **Development → Keys → Service keys** (Super Admin or "Developer tools" permission). Granular scopes
  (`crm.objects.contacts.read`, `crm.objects.deals.write`, `crm.schemas.custom.read`, `crm.objects.custom.write`,
  `crm.lists.read|write`, `crm.import`, `crm.objects.*.sensitive_access` …), editable later.
- Use `Authorization: Bearer <key>` against `https://api.hubapi.com`; "View logs" shows recent requests. Rotation: manual "Rotate and expire now" or "Rotate and expire later" (old key dies after **7 days**); automatic
  every **3, 6 or 12 months** (off by default, e-mail warnings). HubSpot recommends six-monthly rotation.
- Limits as private apps (section 4). Cannot receive webhooks, run in UI extensions or use other platform
  features → for those build a **project app with private distribution** (static token, same scopes, plus
  webhooks/cards/serverless).
- Legacy private app tokens keep working until the Sept 2027 enforcement; migration = Service Key or project app (creation of new legacy private apps was switched off on Sept 28, 2026 for new accounts and Oct 26, 2026 for existing ones; find existing ones under Development > Legacy apps and start a migration inventory now: owner, scopes, webhook need, replacement)
  with identical scopes, swap token, delete old app.

### 2.2 OAuth (public / Marketplace apps)

```http
GET  https://app.hubspot.com/oauth/authorize?client_id=…&redirect_uri=…&scope=crm.objects.contacts.read%20crm.objects.deals.write&optional_scope=…
POST https://api.hubapi.com/oauth/2026-03/token        (application/x-www-form-urlencoded)
     grant_type=authorization_code&client_id=…&client_secret=…&redirect_uri=…&code=…
     grant_type=refresh_token&client_id=…&client_secret=…&refresh_token=…
POST /oauth/2026-03/token/introspect   |   POST /oauth/2026-03/token/revoke
```

- Response `access_token` (short-lived, ~30 min **[verify]**), `refresh_token` (lives until uninstall/revoke; store
  encrypted), `expires_in`. `/oauth/v1/*` sunsets **Feb 16, 2027**.
- Per installing account: **110 requests / 10 s** (not raised by the add-on); no daily headers for OAuth.
  Marketplace certification: <5 % error responses/day, polling no more often than every 5 minutes.

### 2.3 Which to pick

| Situation | Choice |
|---|---|
| Internal integration, one portal, REST only (ERP sync, BI extract, scripts) | **Service Key** |
| Internal integration needing webhooks, CRM cards or serverless | **project app, private distribution** |
| Product for many HubSpot customers / Marketplace | **project app, public (OAuth)**; user-level if it must act as the user |
| LLM / agent access for a user | **MCP connector**, not an API key |

Provenance: docs/apps/developer-platform/build-apps/authentication/account-service-keys and usage-guidelines
(read 2026-11-02); changelog v1-oauth-api-deprecation (research/02 §4.3).

## 3. CRM API essentials

Base `https://api.hubapi.com`; paths use the `2026-09` prefix (the same endpoints exist at `/crm/v3/...` until
the legacy sunset). `{objectType}` = `contacts, companies, deals, tickets, notes, calls, emails, meetings, tasks,
products, line_items, quotes, invoices, orders, leads` or a custom object (`p_<name>` / objectTypeId `2-12345`).

### 3.1 Objects CRUD

```http
POST /crm/2026-09/objects/contacts
{ "properties": { "email": "anna@example.de", "firstname": "Anna", "lifecyclestage": "lead" },
  "associations": [ { "to": { "id": "1234" },
      "types": [ { "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 279 } ] } ] }
GET    /crm/2026-09/objects/contacts/{id}?properties=email,firstname&associations=companies
GET    /crm/2026-09/objects/contacts/anna@example.de?idProperty=email          (lookup by unique property)
PATCH  /crm/2026-09/objects/deals/{id}   { "properties": { "dealstage": "closedwon", "closedate": "2026-11-30" } }
DELETE /crm/2026-09/objects/contacts/{id}                                       (archive; restorable 90 days)
GET    /crm/2026-09/objects/companies?limit=100&after=<cursor>&properties=name,domain
```

- `properties` is opt-in on reads (`propertiesWithHistory` for history); enumerations take the **internal** value. Dates: `YYYY-MM-DD` or epoch ms at UTC midnight; since 2026-09 off-midnight, ISO-8601 and epoch-second inputs are
  normalised and reported in `warnings[]` (3.12). Scopes `crm.objects.<object>.read|write`.

### 3.2 Batch

```http
POST /crm/2026-09/objects/contacts/batch/create   { "inputs": [ { "properties": {…} } ] }
POST /crm/2026-09/objects/contacts/batch/read     { "idProperty": "email", "properties": ["email"], "inputs": [ { "id": "a@x.de" } ] }
POST /crm/2026-09/objects/contacts/batch/update   { "inputs": [ { "id": "101", "properties": {…} } ] }
POST /crm/2026-09/objects/contacts/batch/upsert   { "inputs": [ { "idProperty": "email", "id": "a@x.de", "properties": {…} } ] }
POST /crm/2026-09/objects/contacts/batch/archive  { "inputs": [ { "id": "101" } ] }
```

- **100 records per call** for CRM object batch endpoints **[verify per endpoint on 2026-09]**; custom event
  completions batch = 500. One batch call = one request against the burst limit.
- `batch/upsert` keyed on a unique property (`email`, or a custom unique property such as `erp_customer_id`) is the
  backbone of every sync: idempotent, no pre-read. Validation errors fail the whole batch (`400` with input index):
  validate client-side, split on failure.

### 3.3 Search

```http
POST /crm/2026-09/objects/deals/search
{ "filterGroups": [ { "filters": [
      { "propertyName": "dealstage", "operator": "EQ", "value": "contractsent" },
      { "propertyName": "hs_lastmodifieddate", "operator": "GTE", "value": "1761955200000" } ] } ],
  "sorts": [ { "propertyName": "hs_lastmodifieddate", "direction": "DESCENDING" } ],
  "properties": ["dealname", "amount"], "limit": 100, "after": "0" }
```

- Operators `EQ NEQ LT LTE GT GTE BETWEEN IN NOT_IN HAS_PROPERTY NOT_HAS_PROPERTY CONTAINS_TOKEN NOT_CONTAINS_TOKEN`;
  filters in a group AND, groups OR; max **5 groups × 6 filters (18)** **[verify]**. `query` = free text.
- Pagination `paging.next.after`; page size up to **200**, hard cap **10,000 results per query** **[verify]** →
  slice by `hs_lastmodifieddate` windows. Associations filter: `"propertyName": "associations.company"`.
- Stricter separate rate limit (**4–5 req/s [verify]**), **no rate-limit headers** → throttle client-side.
- **Eventual consistency**: the index updates asynchronously; a record written seconds ago may be missing
  **[verify documented delay]**. Read-after-write = GET by id or `idProperty`, never search.

### 3.4 Properties

```http
GET  /crm/2026-09/properties/deals                 (definitions, options, required flags)  |  …/properties/deals/groups
POST /crm/2026-09/properties/deals
{ "name": "erp_order_number", "label": "ERP order number", "type": "string", "fieldType": "text",
  "groupName": "dealinformation", "hasUniqueValue": true, "description": "Set by ERP sync; do not edit" }
```

- Types `string number date datetime enumeration bool`; fieldTypes `text textarea number date select radio checkbox
  booleancheckbox file html` (`calculation_equation` read-only via API). `hasUniqueValue` only at creation — use it
  for every external ID. Property Validations API exposes admin rules; read before writing (3.12).
- Limits: 1,000 custom properties/object (+500 per pack to 3,000, Enterprise); calculated 40 (Pro) / 200 (Ent).

### 3.5 Associations v4

```http
PUT  /crm/v4/objects/deals/{dealId}/associations/companies/{companyId}
     [ { "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 341 } ]
PUT  /crm/v4/objects/contacts/{id}/associations/default/companies/{companyId}      (default label)
POST /crm/v4/associations/contacts/companies/batch/create
     { "inputs": [ { "from": { "id": "1" }, "to": { "id": "2" }, "types": [
         { "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 279 },
         { "associationCategory": "USER_DEFINED", "associationTypeId": 15 } ] } ] }
POST /crm/v4/associations/contacts/companies/batch/read | batch/archive     { "inputs": [ { "id": "1" } ] }
GET  /crm/v4/objects/contacts/{id}/associations/companies?limit=500
GET  /crm/v4/associations/contacts/companies/labels   |   POST …/labels { "label": "Billing contact", "name": "billing_contact" }
```

- HubSpot-defined typeIds **[verify before coding]**: contact→company 279 (1 = primary), company→contact 280,
  contact→deal 4, deal→contact 3, deal→company 341, company→deal 342, contact→ticket 15, ticket→contact 16,
  deal→line item 19. Read them from the labels endpoint rather than hard-coding.
- Custom labels Pro/Ent, 50 per account; paired labels are two typeIds. Batch size **[verify]**. Per-record limits
  10,000 (Free) / 250,000 (paid); 1,000 contacts/companies/tickets per deal; 100 quotes per deal.
- v4 support ends **Mar 30, 2027**; the 2026-09 Objects API carries the same semantics. User-level OAuth apps need
  **Edit Associations** (`CRM_ASSOCIATIONS_WRITE_ACCESS`) since 2026-09.

### 3.6 Owners and pipelines

```http
GET /crm/2026-09/owners?email=max@firma.de     → id (= hubspot_owner_id), userId, teams; read-only
GET /crm/2026-09/pipelines/deals               → pipelines, stages (stageId, displayOrder, probability)
```

- Stage IDs are strings (`appointmentscheduled` … `closedwon`; custom pipelines numeric strings): resolve via the
  API, never hard-code labels. Pipelines v1 sunsets **Dec 4, 2026**; Pipeline Rules and Object Tags APIs GA 2026-09.

### 3.7 Engagements (notes, calls, emails, meetings, tasks)

```http
POST /crm/2026-09/objects/notes
{ "properties": { "hs_timestamp": "2026-11-02T09:30:00Z", "hs_note_body": "<p>Call summary</p>", "hubspot_owner_id": "4711" },
  "associations": [ { "to": { "id": "2001" }, "types": [ { "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 202 } ] } ] }
```

- `hs_timestamp` required. Calls `hs_call_body/duration/status/direction`; emails `hs_email_direction/subject/text/html`;
  meetings `hs_meeting_start_time/end_time/outcome`; tasks `hs_task_subject/status/priority`. Engagement typeIds
  (note→contact 202, note→company 190, note→deal 214) **[verify]**. Historic activities keep the original
  `hs_timestamp`; 1,000 associations per engagement.

### 3.8 Timeline events and custom events

- Timeline events need an app: event template (`/crm/v3/timeline/{appId}/event-templates`), then `POST
  /crm/v3/timeline/events { "eventTemplateId", "email" | "objectId", "tokens" }` → timeline card, usable in segments and
  workflows; legacy v1 timeline API scheduled for change **[verify current 2026-09 path]**.
- Without an app: **custom events** (`POST /events/v3/send`, objectless allowed since 2026.09, 500 definitions
  Pro/Ent) for analytics and segments, or a plain note for human reading.

### 3.9 Imports API

```http
POST /crm/2026-09/imports        (multipart: files=<csv>, importRequest=<json>)
importRequest = { "name": "ERP customers 2026-11", "importOperations": { "0-2": "UPSERT" },
  "files": [ { "fileName": "companies.csv", "fileFormat": "CSV", "dateFormat": "DAY_MONTH_YEAR",
    "fileImportPage": { "hasHeader": true, "columnMappings": [
      { "columnName": "ERP ID", "propertyName": "erp_customer_id", "columnObjectTypeId": "0-2", "idColumnType": "HUBSPOT_ALTERNATE_ID" } ] } } ] }
GET  /crm/2026-09/imports/{importId}            (STARTED, PROCESSING, DONE, FAILED, CANCELED)
GET  /crm/2026-09/imports/{importId}/errors   |   POST /crm/2026-09/imports/{importId}/cancel
```

- Same engine as the UI import: dedupe by unique property (`HUBSPOT_ALTERNATE_ID`) or `HUBSPOT_OBJECT_ID`;
  multi-object files create associations (`associationIdentifierColumn: true` on the key column);
  `importOperations` per objectTypeId `CREATE | UPDATE | UPSERT`. File limits 1,048,576 rows / 512 MB **[verify]**.
- Use Imports for initial loads (one call per file), Batch for ongoing deltas.

### 3.10 Lists / segments API (v3 → 2026-09)

```http
POST /crm/2026-09/lists                 { "name": "ERP – Active customers", "objectTypeId": "0-1", "processingType": "MANUAL" }
PUT  /crm/2026-09/lists/{listId}/memberships/add      [ "101", "102" ]   |   …/memberships/remove
GET  /crm/2026-09/lists/{listId}/memberships?limit=250&after=…
POST /crm/2026-09/lists/search          { "query": "ERP", "processingTypes": ["MANUAL"] }
GET  /crm/2026-09/lists/object-type-id/0-1/name/{name}
```

- Contact Lists v1 is gone (404 since Apr 30, 2026); Lists v3 serves all objects. `processingType`: `MANUAL` (static), `SNAPSHOT` (filter evaluated once), `DYNAMIC` (active; needs `filterBranch`,
  up to 250 filters). Only MANUAL/SNAPSHOT accept membership writes; add limit per call **[verify]**.
  Scopes `crm.lists.read|write`. Legacy v1 list IDs map via `GET /crm/v3/lists/idmapping` **[verify still available]**.

### 3.11 Custom objects and commerce objects

```http
POST /crm/2026-09/schemas
{ "name": "subscription", "labels": { "singular": "Subscription", "plural": "Subscriptions" },
  "primaryDisplayProperty": "subscription_id", "requiredProperties": ["subscription_id"],
  "properties": [ { "name": "subscription_id", "label": "Subscription ID", "type": "string", "fieldType": "text", "hasUniqueValue": true } ],
  "associatedObjects": ["CONTACT", "COMPANY"] }
GET  /crm/2026-09/schemas        → objectTypeId "2-12345";  records via POST /crm/2026-09/objects/2-12345
```

- Enterprise only: 10 definitions / 1M records (+10 / +1M per $500 pack). `PATCH /schemas/{objectType}` for changes;
  delete only after purging records. Check **activatable standard objects** first (Leads, Services, Listings,
  Appointments, Courses, Orders, Carts, Projects, Invoices, Subscriptions) and the decision tree in
  `data-model-and-automation.md`.
- Commerce via the Objects API: `products` (`price`, `hs_sku`), `line_items` (`hs_product_id`, `quantity`, `price`,
  associated to deal/quote), `quotes` (create → associate deal, line items, template, contact; publish with
  `hs_status = APPROVAL_NOT_NEEDED`; quote rules syntax), `invoices`, `orders`, `carts`, `subscriptions`, `payments`
  (`PAYMENTS_READ`). Price Books, Payment Links, Payments Account Read APIs GA 2026-09; Contracts on `2027-03-beta`;
  invoice properties writable without HubSpot Payments **[verify]**.

### 3.12 Write validation since 2026-09 (what breaks)

Enforced on all CRM API write paths under `/2026-09/` since **Sept 8, 2026**, only where an admin configured the rule:

| Rule | API behaviour | Error |
|---|---|---|
| Conditional required property (e.g. `closedate` when `dealstage = closedwon`) | `400` | `MISSING_CONDITIONAL_REQUIRED_PROPERTY`, category `VALIDATION_ERROR`, `context.propertyName` |
| Create-record required property | `POST` create `400` | `MISSING_REQUIRED_PROPERTY` |
| User-level OAuth app without Edit Associations | association create/update/delete `400` | "Missing 'Edit Associations' permission." |
| Required associations | **not** enforced on API (UI only; correction Oct 27, 2026) | — |
| Datetime inputs (off-midnight dates, ISO-8601, epoch seconds) | accepted and normalised | `warnings[]` → `PROPERTY_VALUE_NORMALIZED` with `rawValue`, `normalizedValue` |

Prepare: read `GET /crm/2026-09/properties/{objectType}` (+ Property Validations API) at start-up and poll for
changes; send controlling and dependent properties in the same write; log `warnings[]`; on `VALIDATION_ERROR` fix
the payload, never blind-retry. Typical casualty: an ERP sync that sets `closedwon` without `closedate` after an
admin made it conditionally required — the sync stalls silently on 400s.

Provenance: 2026-09 objects index `docs/_llms/apis/2026-09/crm/objects.txt` (read 2026-11-02; confirms
contacts/objects CRUD, search, batch incl. upsert, schemas, quotes, products, line items, invoices, orders pages);
changelog crm-api-write-validation-enforcement (read 2026-11-02); research/02 §4.4; association, list, import,
note and timeline shapes from earlier docs — [verify] where the number matters.

## 4. Rate limits, quotas and the patterns that survive them

### 4.1 Limits (usage guidelines and catalog, read 2026-11-02)

| Credential | Burst | Daily | Notes |
|---|---|---|---|
| Private app / Service Key, Free & Starter | 100 / 10 s per app | 250,000 per account | daily shared by all apps/keys in the account |
| … Professional | 190 / 10 s per app | 625,000 (usage guidelines; catalog says 650,000) | quote "~625–650k" |
| … Enterprise | 190 / 10 s per app | 1,000,000 | |
| API Limit Increase ($500/mo per pack, max 2) | 250 / 10 s per app | +1,000,000/day per pack | private apps/keys only |
| OAuth Marketplace app | 110 / 10 s per installing account | no daily headers | not raised by add-on; excludes Search |
| CRM Search API | 4–5 req/s **[verify]**; 10,000 results/query **[verify]** | — | no rate-limit headers |
| Webhooks | 1,000 subscriptions per app; Journal API 100 req/s **[verify]** | — | workflow webhook actions do not count against API limits |
| Custom event completions | 1,250 req/s; batch 500 | — | |

Headers `X-HubSpot-RateLimit-Max`, `-Remaining`, `-Interval-Milliseconds`, `-Daily`, `-Daily-Remaining`
(`-Secondly*` deprecated); daily reset at midnight account time. On exceed `429` with `{ "policyName": "DAILY" |
"TEN_SECONDLY_ROLLING", "message": … }`; `Retry-After` is not promised — treat as optional; handle 5xx under load
like 429; keep error responses <5 % of daily calls.

### 4.2 Engineering patterns

1. **Batch everything**: 100 records per `batch/upsert`; order companies → contacts → deals → associations.
2. **Client-side token bucket**: 190/10 s ≈ 19 req/s; run 10–15 req/s, search ≤3 req/s, one limiter per token.
3. **Backoff on 429/5xx**: exponential with jitter (1 → 60 s cap), honour `Retry-After` if present; `policyName
   = DAILY` → sleep until local midnight, do not spin.
4. **Idempotency and dedup keys**: contacts by `email` (HubSpot dedupes on create); companies by your own unique
   property (`erp_customer_id` with `hasUniqueValue` — the API does not dedupe on `domain`); deals by
   `erp_order_number`; always `batch/upsert`; store `hs_object_id` back in the source.
5. **Webhook queueing**: respond `200` within 5 s, enqueue, process async; dedupe on `eventId`; expect out-of-order
   delivery (compare `occurredAt`); HubSpot retries failed deliveries (up to 10 attempts over ~24 h **[verify]**).
6. **Delta polling** on `hs_lastmodifieddate GTE <last run>` in windows ≤10,000 results, or `propertyChange` webhooks.
7. **Nightly reconciliation**: counts per object per system, hash-compare key fields, exceptions table, alert on
   >0.5 % drift **[heuristic]** — catches missed webhooks and silent 400s.
8. **Daily budget and bulk**: keep 20 % of the quota for humans and other apps; heavy syncs on their own Service
   Key so a runaway loop shows per key; a 50,000-row import is one call, the same via batch is 500.

Provenance: usage-guidelines (read 2026-11-02); catalog technical limits and add-ons (research/02 §1.6, §4.2).

## 5. Webhooks, events and custom code

### 5.1 App webhooks (project apps / legacy public apps)

- Subscriptions in the project `webhooks` component or via `/webhooks/2026-03/{appId}/subscriptions`
  (legacy `/webhooks/v3/{appId}/subscriptions`) **[verify path for your app type]**; max 1,000 per app.
- Event types: `contact.creation | deletion | propertyChange | associationChange | privacyDeletion | merge | restore`,
  same for `company.*`, `deal.*`, `ticket.*`, `product.*`, `line_item.*`; `object.*` with `objectTypeId` for custom
  objects; `conversation.*` **[verify full 2026-09 list]**.
- Payload: array of up to 100 events `{ eventId, subscriptionId, portalId, appId, occurredAt, subscriptionType,
  attemptNumber, objectId, propertyName, propertyValue, changeSource, sourceId }`. App throttle setting
  `maxConcurrentRequests` (default 10) **[verify]**.
- **Signature v3**: `X-HubSpot-Signature-v3` = Base64(HMAC-SHA256(client secret, `METHOD + requestUri + rawBody +
  X-HubSpot-Request-Timestamp`)); reject timestamps older than 5 minutes; constant-time compare **[verify]**.
  Service Keys cannot receive webhooks.
- Retries: non-2xx/timeout → retried with backoff, up to 10 attempts over 24 h **[verify]**, then dropped →
  use the **Webhooks Journal API** (`/webhooks-journal/subscriptions/2026-03`; subscribe + replay; S3 batches
  10,000 events / 5 MB) for guaranteed-delivery designs.

### 5.2 Workflow webhook action and webhook triggers

- **Webhook action** (Data Hub Pro+): POST (record properties as JSON or custom body with property tokens) or GET to
  your URL; optional signing with the app secret **[verify]**; response fields storable as "webhook output" for later
  actions; exempt from API rate limits; endpoint must be idempotent (limited re-attempts **[verify]**).
- **Webhook triggers** (Data Hub Pro 10 / Ent 100): external POST enrols a record (payload must resolve to a record,
  e.g. by email). "ERP says invoice overdue → enrol company".

### 5.3 Custom code actions (Data Hub Pro/Ent)

| Item | Value |
|---|---|
| Runtimes | Node.js 20.x, Python 3.9 as last documented **[verify current versions; Node 18/20 were deprecated for chatflow snippets Aug 12, 2026, so expect a bump]** |
| Libraries | Node: `@hubspot/api-client`, `axios`, `lodash`, `mysql`, `mongoose`, `redis`, `googleapis`, `aws-sdk`; Python: `requests`, `hubspot-api-client` **[verify list]** |
| Auth | add a **secret** (app token or Service Key) → `process.env.MY_SECRET` / `os.getenv('MY_SECRET')` |
| Inputs | "Property to include in code" → `event.inputFields['amount']`; `event.object.objectId`, `event.origin.portalId` |
| Outputs | `callback({ outputFields: { score: 42 } })` with declared types (number, string, bool, datetime, date, enumeration, phone) → usable in later actions |
| Limits | **20 s execution**, 128 MB **[verify]**; API calls inside count against the token's limits; logs with the action logs (90 days) |
| Errors | uncaught throw fails the action; wrap 429 in try/catch + retry; keep code small, version in git, write a status property for debugging |

### 5.4 Which mechanism when

| Need | Use |
|---|---|
| Near-real-time push on record change | app webhooks (project app) + queue |
| Push only for records meeting business criteria, no developer | workflow webhook action |
| External event starts HubSpot automation | webhook trigger (Data Hub) or custom event + workflow |
| Small per-record logic (lookup, calc, external call) | custom code action |
| Bulk / scheduled sync | own job with Batch/Search/Imports and a Service Key |

Provenance: usage-guidelines (1,000 subscriptions, workflow webhooks exempt; read 2026-11-02); research/02 §3.1,
§4.4–4.7; signature/retry/custom-code specifics from earlier docs where marked [verify].

## 6. Integration architecture decision guide

### 6.1 Decision matrix

| Option | Fits when | Cost (Nov 2026) | Maintenance | Volume | Bidirectional | Error handling |
|---|---|---|---|---|---|---|
| **Native connector** (Salesforce, Dynamics 365, QuickBooks/Xero, Slack, Stripe, shop apps) | standard objects, vendor mapping suffices | included (Salesforce needs Pro/Ent) | low, vendor-owned | high | yes; field-level rules (SF) | sync-error queue in HubSpot; no custom logic |
| **Data Sync by HubSpot** (100+ apps) | contacts/companies/deals between SaaS tools | basic free; custom field mappings and activity sync need **Data Hub Starter+** | low | medium | one- or two-way | mapping errors in app settings; no transforms |
| **iPaaS** (Make, Zapier, Workato, n8n, Tray) | 3+ apps, moderate logic, ops team owns it, < ~50k ops/month **[heuristic]** | per-task; Workato enterprise-priced | medium (auth expiry, silent failures, no versioning) | low–medium | you build each direction | scenario retries; build your own alerting |
| **Custom middleware** (Python/Node, serverless, Data Hub custom code) | ERP/financial or custom objects, complex transforms, SOAP/legacy, on-prem, high volume, audit needs | engineering + hosting; API Limit Increase if needed | you own it; DBV review every 6 months | very high | yes, with explicit conflict rules | full control: queues, DLQ, reconciliation |

One "build" trigger (custom objects, ERP master data, no public API, >1M records, audit requirements) tips the
decision to custom. Mid-market stacks are hybrid: native for Salesforce/Slack, iPaaS for marketing tools, custom
for ERP. One-time migration and ongoing sync are separate scopes.

### 6.2 Reference pattern: ERP ↔ HubSpot

| Object | System of record | Direction | Notes |
|---|---|---|---|
| Company master data (legal name, address, VAT ID, customer no., payment terms) | ERP | ERP → HubSpot | `erp_customer_id` unique; HubSpot-born companies become ERP customers on first won deal |
| Contact | HubSpot | HubSpot → ERP for billing contacts (label "Billing contact") | consent/marketing fields never leave HubSpot |
| Deal | HubSpot | HubSpot → ERP at closed-won (creates order) | ERP order no. written back to `erp_order_number` |
| Quote / pricing | HubSpot Revenue Hub **or** ERP CPQ — pick one | one-way | if ERP prices, push price book to HubSpot products nightly |
| Order, delivery status | ERP | ERP → HubSpot `orders` object or deal properties | line detail stays in ERP |
| Invoice, payment status, dunning level | ERP | ERP → HubSpot `invoices` (or custom object) | drives "overdue" workflows; read-only in HubSpot |
| Product catalogue | ERP/PIM | ERP → HubSpot products | `hs_sku` unique |

Design elements:
1. **ID mapping table** in the middleware `(object, hubspot_id, erp_id, last_synced_at, hash)`; also store the
   foreign ID in both systems (`erp_customer_id` in HubSpot, `hubspot_id` in ERP).
2. **Sync direction per field** in the integration spec; two-way only with a timestamp conflict rule
   (`hs_lastmodifieddate` vs ERP `modified_at`, later wins, ERP wins ties on master data).
3. **Triggers**: HubSpot → ERP via `deal.propertyChange` on `dealstage` with 60 s debounce; ERP → HubSpot via
   change feed or 15-min polling of `modified_at` plus nightly delta.
4. **Load order**: products → companies → contacts → deals → line items → orders/invoices → associations.
5. **Status properties** `erp_sync_status` (pending/synced/error), `erp_sync_error`, `erp_last_sync` in a read-only
   property group "Integration – ERP" (field-level permissions) — visible to sales, usable in segments/workflows.
6. **Conflicts and GDPR**: address edited in HubSpot → ERP task, no overwrite; credit limit ERP-only; transfer only
   fields with a purpose; `contact.privacyDeletion` triggers an ERP anonymisation review.

### 6.3 Reference pattern: Salesforce ↔ HubSpot (native connector)

- Needs HubSpot Pro/Ent (any hub); one Salesforce org per account; the connected SF user's permissions define what
  syncs (use a dedicated integration user).
- Sync check about **every 15 minutes** plus event triggers (form submissions, email engagement, meetings, calls,
  notes, tasks, property/owner/lifecycle changes, creation). Leads + Contacts → Contacts, Accounts ↔ Companies,
  Opportunities ↔ Deals, Tasks/Events, Cases, Campaigns. SF custom objects → HubSpot custom objects **one-way, Enterprise**.
- **Inclusion segment**: only members sync HubSpot → SF; records that leave it stop updating (typical rule:
  lifecycle ≥ MQL or owner assigned). Selective company sync with AND filters.
- **Field-level rules**: Two-way (most recent wins) / Always use Salesforce / Always use HubSpot / Use SF unless
  blank / Use HubSpot unless blank / Don't sync. One HubSpot property → one SF field.
- Source of truth split: marketing engagement, scoring, lifecycle, consent → HubSpot; opportunities, revenue,
  account hierarchy, territories → Salesforce; owner assignment in one system only.
- API budget: up to ~4 SF calls per contact per sync; segment resync ≈ 3× segment size; the SF daily API cap is the
  usual failure point — review sync health and the error queue weekly, keep picklists in parity.
- **Replace native with custom when** you need two-way custom objects, transformations (currency, hierarchies),
  multiple orgs, objects outside the connector, or sub-minute latency. Keep native for activity sync even then; use
  a Service Key + SF Platform Events / CDC for the custom part; never let both paths write the same field.

### 6.4 Webshop, marketing tools, warehouse

- **Webshop** (Shopify, WooCommerce, Shopware, Magento): Marketplace apps sync customers → contacts, orders → deals or
  `orders`/`carts`, products → products, abandoned carts → workflows. Decide early: order = deal (sales-led B2B) or
  `orders` record (B2C volume; deals would wreck pipeline reports). Keys `hs_sku`, order number; marketing consent
  only from explicit checkout opt-in (double opt-in in the EU).
- **Marketing tools**: prefer native apps that write marketing/custom events (attribution, segments work); never let an
  iPaaS flow move `lifecyclestage` backwards. **Warehouse / BI**: Data Hub Enterprise sync (Snowflake, BigQuery, S3)
  beats polling; otherwise nightly delta via Search on `hs_lastmodifieddate` or the Exports API.

Provenance: research/05 §3.7, §6.2 (KB Salesforce pages 2026-08-31 / 2026-10-16; SpotDev framework); research/02
§5.1–5.5.

## 7. Migration into HubSpot

### 7.1 Method

1. **Inventory** objects, fields, counts, activities, attachments, users, automations; decide what not to migrate
   (deals closed > 3 years, contacts without consent, dead fields).
2. **Mapping doc**: source object → HubSpot object; field → property (type, options, internal name); owner → owner
   ID; stage → stage; lifecycle derivation; picklist map. Salesforce: Leads + Contacts → Contacts (`sf_lead_id`,
   `sf_contact_id`), Accounts → Companies, Opportunities → Deals, Cases → Tickets, Campaigns → Campaigns/segments
   (no 1:1), Activities → notes/calls/emails/meetings/tasks.
3. **Cleanse at source** (dedupe, countries, phones, picklists, encodings; freeze source automations), then **build
   target**: properties (`legacy_id` per object, `hasUniqueValue`), pipelines, owners, custom objects, labels — in a
   sandbox (Enterprise) first.
4. **Test load** 500–2,000 records per object through the production path; validate counts, associations, owners,
   dates, umlauts, lifecycle.
5. **Full load** in order (7.2), then **delta load**; **zero-downtime cutover**: source read-only → final delta
   (modified since export) → switch users → keep source read-only 30 days.
6. **QA** (7.5), 30-day hypercare, rebuild automations natively (never copy workflows 1:1).

### 7.2 Load order and ID preservation

| Step | Object | Key / notes |
|---|---|---|
| 1 | Users / owners | invite first; map owner e-mails → `hubspot_owner_id` via Owners API |
| 2 | Products | `hs_sku` unique |
| 3 | Companies | `legacy_company_id` unique; `domain` filled for dedupe |
| 4 | Contacts | `email` + `legacy_contact_id` (+ `legacy_lead_id`); set legal basis / subscription status; non-marketing unless consent |
| 5 | Deals, tickets, custom objects | `legacy_deal_id` unique; stage IDs from Pipelines API; `createdate`/`closedate` writable on create |
| 6 | Associations | import with both object columns, or Associations batch via the mapping table; labels (primary company, buying roles) |
| 7 | Activities | notes/calls/emails/meetings/tasks with original `hs_timestamp`, associated to contact + company + deal |
| 8 | Attachments | Files API upload → `hs_attachment_ids` on notes **[verify limits]** |

ID preservation makes every step re-runnable (`batch/upsert` by legacy ID) and association files buildable after the fact.

### 7.3 Activity and history options

| Option | Pros | Limits |
|---|---|---|
| CSV import of engagements | one call per file; associations by email/legacy ID | limited engagement properties; HTML bodies and attachments awkward |
| Objects API per engagement | full control, attachments | call volume; 1,000 associations per engagement |
| Migration vendors (Import2, Trujay, Insycle) | activity history, attachments, e-mail threading **[verify vendor fit]** | cost; still needs your mapping doc |
| No history; archive source read-only / export to warehouse | cheapest, cleanest timeline | sales loses context; keep a link property |

Property history (old values) cannot be imported. Lifecycle automation only moves forward: set `lifecyclestage`
explicitly on create and disable "set stage when deal is created/won" during the load.

### 7.4 Source-specific pitfalls

- **Salesforce**: Lead/Contact duplicates (same email) → merge in mapping; Account hierarchies → parent company;
  multi-currency deals need Enterprise multi-currency; Opportunity contact roles → association labels; Person
  Accounts → contact + company.
- **Dynamics 365**: option sets are integers → map labels; the native connector (all plans) can carry the delta.
- **Pipedrive / Zoho**: organisations without domain fail company dedupe; persons with several e-mails → pick
  primary; lookup fields → associations; multi-select picklists need `;`-separated values.
- **ERP** (SAP B1, Business Central, Odoo): customer number is the key; ship-to vs bill-to → address properties or
  child companies; never migrate open invoices as deals.

### 7.5 Validation checks (after every load)

- Counts per object, pipeline/stage, owner vs source; `legacy_id` fill rate 100 %.
- Orphans: contacts without company (expected share), deals without contact, activities without association.
- Dates: `createdate` preserved, `closedate` on won/lost, no 1970/2038 artefacts (seconds vs ms; check `warnings[]`).
- Owners: nothing left on the migrating admin; inactive users mapped to a queue owner.
- Lifecycle distribution and marketing-contact count (cost!); 20 records per object checked end-to-end by a business
  user before cutover.

Provenance: research/05 §1.4 (KB plan-your-hubspot-salesforce-implementation 2026-10-16; Pedowitz 47-step list);
research/02 §3.2, §5.2; section 3 for endpoints.

## 8. Monitoring and operations

- **API usage**: Settings → Integrations → Connected Apps → app → Connection insights (historical usage chart since
  July 2026); Service Key "View logs"; rate-limit headers on every non-search response. Alert at 80 % of daily quota.
- **Error handling expectations**: log request ID, endpoint, status, `category`, `errors[].code`, `errors[].context`,
  `warnings[]` (PII redacted, 90-day retention); separate retryable (429, 5xx, network) from fatal (400–404);
  dead-letter queue with replay; surface failures via `*_sync_status` properties and a daily digest.
- **Alerting**: 429 share > 1 %; any 4xx validation error after an admin change (property made required, enum option
  renamed, stage deleted); webhook endpoint non-2xx; reconciliation drift; OAuth refresh failures; key rotation due.
- **Sandbox vs production**: Enterprise standard sandbox (1 included, $750/mo each extra) copies assets and up to
  5,000 recent contacts, manual import 200k per object, deploy ≤300 changes; own keys/app installs → `HUBSPOT_ENV`
  switch in the middleware. Without a sandbox: `is_test = true` records in a suppression segment, dry-run mode.
- **Change management**: the integration spec is the contract (direction, mapping, rules, frequency, owner); admins
  announce property/pipeline/validation changes in a change log before go-live; mapping is versioned; DBV review
  every March/September; quarterly Connected Apps review for orphaned keys and over-scoped tokens; key rotation every
  6 months; app ownership changes in the Connected-app Activity Log (2026.09). Runbook minimum: pause the sync,
  replay a day, re-sync one record, rotate the key.

Provenance: research/02 §3.11, §4.3, §4.7; usage-guidelines headers (read 2026-11-02); consultant practice.

## 9. Deprecation radar (as of 2026-11-02)

| What | Sunset / date | Replacement | Action |
|---|---|---|---|
| Contact Lists API v1 | gone Apr 30, 2026 (404) | Lists 2026-09 (v3) | migrate list IDs, rewrite membership calls |
| Legacy CTA editor | no new legacy CTAs since Nov 30, 2025 | new CTA tool | rebuild CTAs used in templates |
| Legacy standard sandboxes | unsupported Apr 30, 2026 | new standard sandbox | re-create, re-install apps |
| Journeys (marketing) | **Nov 30, 2026** | Marketing Studio campaign automation / workflows | rebuild journeys |
| Pipelines API v1 | **Dec 4, 2026** | Pipelines 2026-09 | check old scripts and iPaaS modules |
| OAuth v1 token endpoints | **Feb 16, 2027** | `/oauth/2026-03/token`, `/introspect`, `/revoke` | update SDKs / token code |
| Projects platform ≤2025.2 | migrate by **Mar 2027** | 2026.09 | bump `platformVersion`, re-upload |
| v4 APIs (associations, automation v4 …) | support ends **Mar 30, 2027** | 2026-09 | move association calls |
| v1–v3 APIs, legacy public and private apps | unsupported since Sept 15, 2026; **enforcement Sept 2027** | DBV + Projects apps + Service Keys | inventory every `/v3/` call and Private App; swap in H1 2027 |
| Legacy private app creation | disabled Aug 27 / Sept 28 / Oct 26, 2026 | Service Keys, project apps | — |
| Legacy public app creation | disabled June 23, 2026 | Projects public apps | migrate or face delisting |
| Chatflow custom code Node 18.x/20.x | deprecated Aug 12, 2026 | newer runtime | update snippets |
| HubSpot-hosted domains TLS < 1.2 | blocked Oct 14, 2026 | TLS 1.2+ | check legacy clients hitting forms/CTAs |
| Legacy "HubSpot Score" properties | stopped updating Aug 31, 2025 | new scoring tool | fix workflows/segments on old score |

Provenance: research/02 §0 and §4.6 (changelog pages verified 2026-11-02); research/05 header (Journeys KB 2026-10-02).

## 10. Sources

Read 2026-11-02 (developers.hubspot.com, Markdown twins): `docs/llms.txt` (index) ·
`docs/developer-tooling/platform/versioning.md` · `docs/developer-tooling/platform/usage-guidelines.md` ·
`docs/build-with-ai/remote-mcp-server.md` · `docs/apps/developer-platform/build-apps/authentication/account-service-keys.md` ·
`changelog/crm-api-write-validation-enforcement` · `docs/_llms/apis/2026-09/crm/objects.txt` (2026-09 object index; pages
under `docs/api-reference/latest/crm/objects/`: contacts/guide, objects/search/search-objects, contacts/batch/upsert-contacts,
schemas/guide, quotes/guide, products/guide, line-items/guide).
OpenAPI specs listed in llms.txt but not fetchable on 2026-11-02 (re-check): `docs/specs/2026-09/crm-lists-`,
`crm-imports-`, `webhooks-webhooks-`, `auth-oauth-`, `crm-crm-owners-`, `crm-pipelines-`, `crm-notes-v2026-09.json`;
`docs/specs/legacy/v4/crm-associations-v4.json`; `docs/specs/legacy/v3/crm-timeline-v3.json`.

From the research notes (verified there 2026-11-02): developers.hubspot.com/changelog
legacy-apis-and-legacy-apps-whats-going-unsupported-and-when, fall-2026-spotlight, v1-oauth-api-deprecation,
pipelines-api-v1-sunset, extension-contact-lists-api-v1-sunset, july/august/october-2026 rollups ·
legal.hubspot.com/hubspot-product-and-services-catalog (technical limits, add-ons) · knowledge.hubspot.com
/integrations/plan-your-hubspot-salesforce-implementation (2026-10-16), /salesforce/* (2026-08-31),
/integrations/connect-hubspot-and-microsoft-dynamics-365 (2026-09-29), /workflows/workflows-faq (2026-08-03),
/account-management/set-up-a-hubspot-standard-sandbox-account (2026-07-27), /workflows/use-journeys (2026-10-02) ·
spotdev.co.uk/blog/hubspot-integration-methods-native-datasync-ipaas-custom (secondary) ·
`research/02-product-landscape-2026.md` §4–5 · `research/05-marketing-sales-consulting-playbooks.md` §1.4, §3.7, §6.2
