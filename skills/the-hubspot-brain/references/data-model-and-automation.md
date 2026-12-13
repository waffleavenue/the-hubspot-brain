# Data model and automation

As of 2026-11-02. Provenance per fact: "(KB, YYYY-MM)" = HubSpot Knowledge Base page with its last-updated month; "(catalog)" = legal.hubspot.com Product & Services Catalog / technical limits, verified 2026-11-02; "(community, date)" = HubSpot Community thread; "[verify]" = secondary source or practitioner consensus; "[not verified]" = not confirmed in research; "[heuristic]" = consultant rule of thumb. Tier gates and the full limit list live in `hubs-and-features.md`; scoring strategy in `marketing-playbooks.md`; API detail in `platform-api-and-integrations.md`.

## Contents

1. Object model and associations
2. Properties
3. Lifecycle stage, lead status and the Leads object
4. Segments (lists)
5. Workflows
6. Sequences vs workflows vs Marketing Studio / Journeys
7. Lead scoring (short form)
8. Imports, deduplication and data quality
9. Permissions and teams
10. Limits quick table
11. Anti-patterns and fixes
12. Sources

---

## 1. Object model and associations

### 1.1 Objects (KB understand-objects, 2026-10)

| Group | Objects | Notes |
|---|---|---|
| Foundational | Contacts, Companies | Always on, every tier. Company↔contact auto-association by email domain only (community, 2026-10). |
| Sales | Deals, **Leads**, Calls, Meetings, 1:1 emails, Services\*, Listings\*, Carts, Orders | Leads need Sales Hub Pro/Ent and activation (KB manage-leads). |
| Service | Tickets, Conversations, Appointments\*, Courses\* | |
| Marketing | Marketing events, Campaigns, Communications | SMS needs MH Pro/Ent. |
| Commerce (Revenue Hub) | Products, Line items, Quotes, Invoices, Subscriptions, Payments, Contracts | Quotes/CPQ need Revenue Hub Pro/Ent (catalog); check packaging, it changed mid-2026. |
| Other | Tasks, Users, Projects\*, App objects (from connected apps), **Custom objects** | Custom objects: Enterprise only (catalog). |

\* "Activatable" objects: a Super Admin switches them on in Settings → Data Management → Objects (data model tool). They behave like standard objects (pipelines, properties, imports, workflows) without consuming a custom-object slot (KB understand-objects, 2026-10). The **Data Model Overview** tab (Oct 2026) shows health issues and lets admins create properties/objects/pipelines/labels (developers changelog, 2026-10).

Pipelines: deals, tickets, leads, services, orders, appointments, courses and custom objects can have pipelines; total pipelines per account 15 / 100 / 350 (Starter / Pro / Ent, catalog). Pipeline Rules (block backward moves, block skipping, require approval) and Object Tags are GA with APIs since 2026-09 (developers changelog).

### 1.2 Associations (catalog technical limits; KB association labels, 2026-08)

- Every association has a type; contact↔company additionally has a **primary** flag (one primary company per contact; the only company whose lifecycle stage and owner sync to the contact, KB lifecycle sync).
- **Labels**: Pro/Ent of Marketing/Sales/Service/Data/Content/Smart CRM; Super Admin creates them; **50 labels per object pair** (a paired label such as Manager/Employee counts once); single label = same word both sides, paired = different word per side; usable in segment filters, workflow triggers/branches/"Edit record"/email-to-associated-contacts, custom reports (filter, axis, breakdown). Deleting a label is irreversible and requires removing it from records and assets first (KB, 2026-08). Contact-based segments only see contact↔company labels; company↔company labels need a company-based segment (community, 2026-09).
- **Per-record limits** (catalog technical limits): 10,000 associated records per association type on Free, **250,000** on paid, with exceptions: records per engagement 1,000; contacts/companies/tickets per deal 1,000 each; line items per deal 10,000; deals per contact 10,000; quotes per deal 100; form submissions per contact 1,000.
- **Custom objects**: 9 defined association types per custom object (catalog technical limits).
- **API**: associations use v4 semantics (type IDs, labels, primary flag, batch endpoints) on `/crm/v4/...` and date-based `/crm/2026-09/...`; user-level apps need "Edit Associations" to write them (developers changelog, 2026-09). Required associations are enforced in the UI only, not on API writes (changelog correction, 2026-10-27). Details in `platform-api-and-integrations.md`.
- Workflows can act on associated records ("Edit record on associated object", "Create record and associate"), including app-object associations since Aug 2026 (changelog). Appending multi-checkbox values on a *cross-object* edit is a known bug in the new builder (community, 2026-09).

### 1.3 Custom object vs pipeline vs ticket vs property: the decision tree (KB create-custom-objects, 2026-10; 05 research §6.4)

Ask in this order and stop at the first "yes":

1. **Is it one value per record?** (industry, tier, contract end date) → **property** on the existing object.
2. **Several values, but no own status/lifecycle?** (products of interest, roles in a buying group) → multi-checkbox property, or an **association label** if it describes the relationship (Decision maker, Billing contact).
3. **Is it a process with stages that a human works through?** (sales cycle, renewal, onboarding, support, procurement) → a **pipeline on an existing object**: deal (revenue outcome), ticket (service/request outcome), lead (pre-deal qualification), or an activatable object whose semantics match (Services, Orders, Appointments, Courses). One pipeline per genuinely different process, never per team/region.
4. **Many instances per contact/company with their own properties, status, reporting and associations, and none of the standard or activatable objects fit?** (subscriptions where Revenue Hub is not used, assets/devices, locations, projects, memberships) → **custom object** (Enterprise: 10 definitions, 1M records, +10/+1M per $500/mo pack, catalog).
5. **Needed only on CMS pages, not in CRM reporting or automation?** → **HubDB** (see `hubl-and-cms-development.md`).

Rules that come with it: never replicate contacts/companies as a custom object ("Student", "Partner company" → use a type property or label, KB); never model activities as objects; a custom object costs you in reporting (joins), automation (object-based workflows), integrations (every sync needs mapping) and mobile; prefer an activatable object or a second pipeline when 80% of the need is covered [heuristic]. Document each object with purpose, owner, unique key, association map and retention rule before creating it.

---

## 2. Properties

### 2.1 Field types and when to use which (KB property-field-types, 2026-09)

| Need | Use | Avoid | Why |
|---|---|---|---|
| Controlled vocabulary (status, industry, region, reason) | Dropdown select / radio (single) or multiple checkboxes | Single-line text | Text cannot be filtered or reported reliably; enumeration gives clean segments and branches. Up to 5,000 options or 512 KB per property, 3,000 chars per option (KB). For >5,000 values use text plus reference data or a related object (community, 2026-10). |
| Free narrative | Multi-line text (65,536 chars) or rich text (64 KB incl. images) | Single-line text | |
| Yes/no | Single checkbox | Dropdown "Yes/No" | Filters and workflow logic are simpler; imports accept True/Yes/False/No. |
| A day (contract end, birthday, event date) | Date picker | Date and time picker | Dates avoid time-zone shifts; API expects midnight UTC for date pickers (write validation normalises off-midnight values with a warning since 2026-09, changelog). |
| A moment (last sync, SLA breach) | Date and time picker | Date picker | |
| Money, counts, scores | Number (formatted, unformatted, percentage, currency) | Text | Formatted numbers ≤ 20 digits; unformatted ≤ 38 digits for reporting (KB). |
| Derived values from this record or associated records (ARR = MRR × 12, days since last activity) | **Calculation** property; **Rollup** (min/max/count/sum/avg across associated records); **Property sync** (copy from associated record) | Workflows writing numbers | Calculated properties are read-only, always current; limits 40 (Pro) / 200 (Ent) per account (catalog); not writable by import/API. |
| Owner | HubSpot user type (max 250 owner-type property values per object type since July 2026, changelog) | Text with names | |
| Links, files, emails | URL, File (≤ 10 files), Email (domain restriction option) | Text | |

Field-type changes after creation: the KB only states that "for certain field types" the type or options can be edited later; the exact matrix could not be fetched this session [not verified]. Consultant rule: treat the type as fixed, create the property right the first time, and migrate with a workflow/export when you must change it.

### 2.2 Naming convention (practitioner standard, 05 research §1.6; HubSpot has no official rule)

| Element | Rule | Example |
|---|---|---|
| Internal name | snake_case, domain prefix, never changed after creation (internal names are immutable, KB properties overview [verify]) | `mkt_lead_source_detail`, `sales_competitor`, `int_erp_customer_id` |
| Label | Business language, object-neutral, no abbreviations the sales team does not use | "Lead source (detail)" |
| Group | By function or source system | `Marketing – Attribution`, `Sales – Qualification`, `Integration – ERP` |
| Description | Mandatory: purpose, who sets it (human / workflow name / integration), allowed values, PII class | "Set by WF `MKT | Contact | Source router`. Do not edit manually." |

Prefixes to standardise: `mkt_`, `sales_`, `cs_`, `int_<system>_`, `calc_` (calculated), `legacy_` (migrated history), `tmp_` (delete after date). Default property first: before creating "Country", "Industry", "Lead source" check the default and its options.

Property design checklist (run before creating anything):

1. Does a default property or an existing custom property already hold this? (Settings → Properties, search label *and* internal name; Property Insights for fill rate.)
2. Which object owns it? A value that describes the company (industry, ARR) lives on the company; copy to contacts with a Property sync property, not a workflow.
3. Who writes it: human, one named workflow, one integration? Write it into the description. Two writers = conflict.
4. Enumeration or text? If anyone will filter, branch or report on it, enumeration.
5. Date or datetime? If no one cares about the hour, date.
6. Required where? On create, at a stage, in a form? Validation rule?
7. PII / consent class, retention, sensitive-data flag?
8. Will it be used in reports? Then no free text, no 5,000-option lists, no multi-checkbox when a single value is meant.

### 2.3 Property groups, required and conditional properties, sensitive data

- **Groups** are per object, purely organisational; use them to make the record sidebar and the property export readable. Target ≤ 12 groups per object [heuristic].
- **Required on create**: Settings → Objects → [Object] → Record customization, "Create record" form; enforced on API since `/2026-09/` (`MISSING_REQUIRED_PROPERTY`, changelog 2026-09).
- **Conditional required (stage entry)**: pipeline settings, "Conditional stage properties"; enforced on API since `/2026-09/` (`MISSING_CONDITIONAL_REQUIRED_PROPERTY`). Use for exit criteria (Closed lost reason, Amount before Proposal).
- **Conditional options** (controlling property) and **property validation rules** (format, min/max, regex, unique value) reduce sprawl and bad data (KB automatic-formatting-for-property-rules, 05 research §5.1). Values violating validation are rejected on import (KB import, 2026-09).
- **Unique value** properties (customer ID, ERP number) serve as import/API upsert keys; a contact still needs a unique email even with a custom unique property (KB import, 2026-09).
- **Sensitive data** (Enterprise, opt-in, Sensitive Data Terms): government IDs (limited), last-4 financial, income, demographics, health; **Highly sensitive** (full SSN/IBAN, PHI) with reduced coverage: no segments, workflows, search or reporting on highly sensitive properties; API needs `*.sensitive_access` scopes; AI connectors may read sensitive properties in public beta since Oct 2026 (KB GDPR 2026-09; changelog 2026-10).

### 2.4 Property history, what cannot be changed, deletion and merge consequences

- **History**: every property keeps a value history with source (user, workflow, import, API, integration) visible on the record (View property history). "Restore from property history" lets Super Admins roll back values within ~14 days (community, 2026-10) [verify window]. Date-entered-stage / time-in-stage properties are computed from stage history and read-only; copy them into custom `legacy_` date properties before merging pipelines (community, 2026-10).
- **Cannot be changed later**: internal name; object; most field-type changes; history cannot be rewritten; closed-won/lost semantics of deal stages. Enumeration options can be added, relabelled, hidden; deleting an option leaves the stored value on records but hides it from filters and forms [verify].
- **Deletion**: a deleted property's values are gone from records; HubSpot blocks deletion while the property is used in segments, workflows, forms, reports, sequences, custom code actions (dependency list on the property's "Used in" view). Practice: export the values and dependencies first, mark `tmp_` / "Archived" in the label, set a review date, delete after a quarter. Restore window after deletion [not verified].
- **Merge consequences** (KB merge-records, 2026-09): irreversible; you pick the primary, secondary merges in; new Record ID by default (originals searchable via "Merged record IDs"); oldest create date kept; primary's property values win unless empty (you can choose per property); contact lifecycle stage keeps the **furthest** stage; conversions/forms summed; marketing status keeps the most marketable value; legal basis keeps the most recent; secondary email/domain becomes additional email/secondary domain; associations combined and the primary's primary-company label wins; the **primary stays enrolled in workflows**, the secondary is unenrolled (accounts outside the Primary ID Preservation beta unenroll both); merged contacts do not enroll in new workflows from merge-triggered changes unless "enroll merged records" is on; secondary leaves static segments; Salesforce: only the primary keeps syncing; merges fail at 250+ combined merges or when association limits would be exceeded.

---

## 3. Lifecycle stage, lead status and the Leads object

### 3.1 Mechanics (KB use-lifecycle-stages, 2026-07; KB lifecycle sync between objects)

- Default stages: Subscriber → Lead → MQL → SQL → Opportunity → Customer → Evangelist → Other. Stages can be renamed, added, reordered on contacts and companies (same stage set for both).
- Default tools (import, forms, API, Salesforce sync, workflows, scoring) move the stage **forward only**; to move back, clear `lifecyclestage` first (workflow "Clear property value", or empty string via API) and then set the new value. Manual edits in the record can move backwards.
- Automation toggles under Settings → Data Management → Objects → Contacts/Companies → Lifecycle Stage: (a) sync company stage → associated contacts (one-way, primary company only, also to new contacts), (b) set **Opportunity** when a deal is created and associated, (c) set **Customer** when a deal is closed won. Customer is not downgraded when a new deal is created. Parent/child company inheritance exists too. Nothing resets a stage when a deal is deleted or lost (community, 2026-10).
- "Date entered X" / "Latest/Cumulative time in X" calculated lifecycle properties need Pro/Ent (KB, 2026-07).

### 3.2 Lead Status (KB lead-status; 05 research §2.1, §6.6)

Lead Status is the **working status inside SQL** (and the hand-off state between MQL and SQL), not a second funnel. Default values: New, Open, In progress, Open deal, Unqualified, Attempted to contact, Connected, Bad timing. Edit the options to your SLA vocabulary; keep ≤ 8 values; always capture an "Unqualified reason" enumeration next to it.

Reference Lead Status set (contact property `hs_lead_status`, values are editable):

| Value | Meaning | Set by |
|---|---|---|
| New | MQL handed over, no attempt yet | Lifecycle router workflow |
| Attempting | ≥ 1 touch logged, no reply | Workflow on first call/email/sequence enrolment |
| Connected | Conversation happened, qualification pending | Rep |
| Qualified | Accepted as SQL (sets lifecycle SQL via router) | Rep (checkbox) or Lead pipeline stage |
| Nurture | Fit yes, timing no; back to marketing for N months | Rep, with `sales_nurture_until` date |
| Unqualified | Rejected; `sales_unqualified_reason` required | Rep (conditional required property) |
| Open deal | Deal exists (mirror for reports) | Workflow on deal association | If Sales Hub Pro/Ent is licensed, the **Leads object** replaces most of what Lead Status did: it has its own pipeline, owner, time-in-stage properties and a prospecting workspace; keep Lead Status only as a mirror for reports if marketing-only users need it.

### 3.3 Leads object (KB manage-leads; KB set-up-lead-pipeline-automation)

- Secondary object associated to a contact and/or company; needs activation and Sales Hub Pro/Ent; default pipeline **New → Attempting → Connected → Qualified → Disqualified**; outreach (sequence/email/call) auto-advances New → Attempting on the default pipeline only; Qualified/Disqualified are manual or workflow; a lead needs an owner to appear in a rep's workspace; lead creation can be automated from lifecycle (e.g. MQL/SQL) in lead settings; Lead type inbound/outbound; "Sync lead owner with contact/company owner" must be off when rotating leads separately (KB rotation).
- Design: lifecycle = MQL → create Lead (automation) → SDR works the lead pipeline → Qualified → deal created and associated (workflow or manual) → lifecycle Opportunity by deal association → Disqualified → Lead status / reason on contact, lifecycle stays MQL or is demoted in a controlled workflow.

### 3.4 Reference design: B2B with marketing, sales and partners (template; adapt in a workshop)

| Stage | Entry rule (one automation owns it) | Exit / demotion rule | Owner |
|---|---|---|---|
| Subscriber | Newsletter opt-in only (form/subscription status) | Any other conversion → Lead | Marketing |
| Lead | Any non-newsletter conversion, imported prospect, enrichment hit, partner-registered prospect | Score threshold → MQL; 12 months without engagement → stays Lead, set non-marketing [heuristic] | Marketing |
| MQL | Combined score grid A1/A2/B1 or hand-raiser form (demo, pricing, contact) or partner deal registration accepted | Lead created; SLA 1 business day; Disqualified lead → MQL stays, `sales_unqualified_reason` set, suppression for 90 days | Marketing → SDR |
| SQL | Lead reaches Connected/Qualified **or** AE sets `sales_qualified_for_sql` = true (checkbox, single router workflow sets the stage) | Deal created → Opportunity | Sales |
| Opportunity | Deal created and associated (own workflow: "associated to any deal, create date is known") | Closed won → Customer; closed lost → stays Opportunity with `sales_last_closed_lost_date`; re-open after 6 months via lead | Sales |
| Customer | Deal closed won (own workflow) | Churn: deal stage "Churned" on renewal pipeline sets `cs_churned_date`; stage stays Customer or moves to Other per policy, never silently backwards | CS |
| Evangelist | NPS promoter + `cs_reference_customer` = true | Manual | CS/Marketing |
| Other | Partners, vendors, employees, competitors, investors (set by `contact_type` router) | Manual | Admin |

Rules that keep it clean: turn the default lifecycle automation **off** and replace it with the two explicit deal workflows above (community fix, 2026-10); exactly one workflow per stage transition, named `OPS | Contact | Lifecycle router – <stage>`; reps never edit lifecycle by hand, they tick a checkbox or move a lead/deal; partners get `contact_type` = Partner and lifecycle Other plus an association label "Partner – referred" on the deal; demotions happen only in one audited workflow that first clears the stage, then sets it, and writes `ops_lifecycle_demotion_reason`; report with the stage calculated properties and a "Lifecycle integrity" dashboard (Customers without closed-won deal, Opportunities without open deal, MQLs without lead).

Anti-patterns: adding stages for sales sub-steps (use Lead pipeline / Lead Status / deal stages); more than ~9 stages (funnel reports unreadable, [heuristic]); scoring AND workflows AND Salesforce all writing the stage.

---

## 4. Segments (lists)

- Renamed **Segments** in 2025; UI still says "Segments (Lists)"; functionality unchanged (KB segments; 02 research §0). Contact Lists API v1 is sunset (Apr 2026); use Lists v3 / `2026-09`.
- **Active** segments re-evaluate continuously (membership changes as data changes); **static** segments are a snapshot you add to/remove from manually, by import or by workflow action. Use active for automation audiences and suppression; static for one-off sends, imports, cohorts and "as of" reporting.
- Filter logic: groups of criteria combined with AND inside a group, OR between groups; criteria types include properties, associated-object properties and labels, activities, form submissions, email events, page views, segment membership, workflow enrollment, marketing events, custom events, Data Studio datasets (credits per use, catalog). Limit: **250 filters per segment, up to 60 of them associated-object filters** (KB troubleshoot-lists via 02 research §3.2).
- Limits (catalog): Starter 50 active / 1,000 static; Pro 1,200 / 1,200; Ent 2,000 / 2,000; Brands add-on +100/+100; Segments Limit Increase $200/mo +100/+100. Count unused segments toward the limit; archive quarterly.
- Common mistakes: triggering a workflow on "Added to segment date" (it resets when the primary email changes, community 2026-10; trigger on the underlying event instead); filtering on company↔company labels from a contact segment (needs company-based segment); "is known/unknown" vs "is equal to" confusion with empty strings; segments with 100+ OR groups that take minutes to process and delay workflow enrollment [verify]; segment used in a form/email/workflow cannot be deleted until dependencies are removed; using "Updated marketing email subscription status" to filter by subscription type (not supported, community 2026-10).
- Naming: `ACT – <Audience> – <Purpose> – <Owner>`, `STAT – ...`, `SUPP – ...` for suppression (05 research §1.6).

Standard segment set every B2B portal should have (active unless noted):

| Segment | Core filter | Used by |
|---|---|---|
| `SUPP – Global – Do not market` | Unsubscribed from all OR bounced OR `contact_type` in (Employee, Competitor, Vendor) OR legal basis unknown (GDPR mode) | Every marketing workflow and send |
| `SUPP – Sales – Active cycle` | Associated open deal OR lead in Attempting/Connected | Nurture suppression |
| `SUPP – Customers` | Lifecycle = Customer OR company lifecycle = Customer | Prospect nurtures |
| `ACT – MKT – Newsletter opt-in` | Subscription status Newsletter = opted in AND marketing contact | Newsletter sends |
| `ACT – OPS – Lifecycle integrity: Customer without won deal` | Lifecycle = Customer AND NOT associated deal with Is closed won = true | Weekly hygiene report |
| `ACT – OPS – MQL unassigned > 1 day` | Lifecycle = MQL AND owner unknown AND Became MQL date > 1 day ago | SLA alert workflow |
| `ACT – OPS – No email, no phone` | Email unknown AND phone unknown AND mobile unknown | Data quality |
| `STAT – Import <date> – <source>` | Added by the import | Suppression during import, rollback reference |

---

## 5. Workflows

### 5.1 Types and availability

Contact-, company-, deal-, ticket-, lead-, quote-, feedback-submission-, conversation-, custom-object-, activatable-object-based and (Data Hub) scheduled/webhook-triggered workflows. Pro/Ent of Marketing, Sales, Service, Data, Smart CRM, Revenue Hub; Starter gets up to 50 restricted workflows (catalog). Programmable automation (custom code, webhook triggers, scheduled triggers, Format data) needs **Data Hub Pro/Ent** (catalog). AI actions cost 10 credits per action (catalog rate sheet). A new workflow builder (beta since Sept 2026) replaces "Go to action" with drag-connecting and currently lacks the property + segment-membership combo branch (community, 2026-10).

### 5.2 Enrollment triggers

- **Filter criteria** ("when filter criteria is met"): record enrols when it **newly** meets the criteria **after** the workflow is turned on. Records that already match are enrolled only if you choose "Yes, enroll existing records" at activation (KB enrollment settings, 2026-06; SKILL.md example).
- **Event-based** ("when an event occurs": form submitted, email opened, deal stage entered, subscription status updated, custom event, webhook received): enrols only when the event fires after activation; never retroactively (community, 2026-06).
- **Schedule** (Data Hub): daily/weekly/monthly runs over a segment or filter; **Webhook trigger** (Data Hub, 10 Pro / 100 Ent; treat as immutable, create a new one to change fields, community 2026-10); **Manual** enrolment from a record, a segment or another workflow ("Enroll in another workflow"), or via API.
- Limit: **250 enrollment triggers per workflow** (KB workflows-faq, 2026-08).
- **Re-enrollment**: off by default; a record enrols once per lifetime unless re-enrollment is enabled on specific triggers and the record has completed or been unenrolled (KB, 2026-06). A record that met the **goal** can never re-enrol (community, 2026-06).
- **Suppression** (contact workflows): suppression segments and "remove contacts when they no longer meet criteria"; unenrollment triggers for other object types (setting them also prevents enrolment, KB 2026-06). "Unenroll from other workflows" is evaluated at enrolment only (community).
- **Merged records**: by default merged contacts do not enrol from merge-caused changes (KB, 2026-06).

### 5.3 Goals, branches, actions, delays

- **Goal** (contact workflows, mostly nurtures): when met, the contact is unenrolled immediately, even mid-branch; contacts already meeting the goal at enrolment are not enrolled; clearing the goal resets conversion reporting (KB use-goals). Put the goal on the real business outcome (deal created, meeting booked), not on a value an early action sets ("Owner is known" kills the task/notify steps, community 2026-10).
- **Branches**: if/then (criteria, up to many branches), "value equals" (one property, one branch per value, fastest to read), AI branch (classifies with credits, validate before writing critical properties), percentage split (A/B).
- **Actions catalogue** (headline groups; availability by tier in `hubs-and-features.md`):

| Group | Actions | Watch-outs |
|---|---|---|
| Record data | Edit record (set, clear, copy property, increment, append to multi-checkbox), Format data (Data Hub, must be followed by Edit record), Set/Rotate owner | Append on cross-object edit is a known bug (community, 2026-09); calculated properties cannot be written; rotation needs paid seats for leads/deals |
| Records and associations | Create record (deal, ticket, task, lead, custom object) and associate, Edit associated record, Associate with label, Create task/ticket from record | Required/conditional properties enforced on create (2026-09); watch association limits |
| Communication | Send marketing email, Send 1:1 email from owner [verify], Internal email, In-app/Slack/Teams notification, SMS/WhatsApp (add-ons), Enroll in sequence (Enterprise) | Subscription type, legal basis, double opt-in and frequency safeguard decide whether the send happens |
| Segments and status | Add/remove from static segment, Set marketing contact status, Manage subscription status, Set legal basis | Marketing status changes affect billing at the next update |
| Flow control | Delay (set time, until date property, until day/time, until event), If/then branch, Value-equals branch, AI branch, Percentage split, Enroll in / Unenroll from workflow, Connect action (ex "Go to") | Goals and unenrollment override everything; "unenroll from other workflows" evaluated at enrolment only |
| External | Webhook (POST/GET, Data Hub Pro+), Custom code (Data Hub Pro+), AI actions (10 credits each), Create Slack channel, Send to Salesforce campaign, Add to ads audience | Count API calls against daily limits; AI outputs need validation before writing critical properties |
- **Delays**: use "Delay until day/time" before owner/task/notify actions rather than execution-time windows; execution windows only hold *actions*, delays and branches still run (community, 2026-10). Delays based on a date property re-evaluate if the date changes before the delay ends [verify].

### 5.4 Custom code actions (Data Hub Pro/Ent)

Facts below come from the developer doc URL the KB now redirects to; it was not fetched this session, so treat runtime details as **[verify]** against https://developers.hubspot.com/docs/api/workflows/custom-code-actions.

- Languages: Node.js and Python; runtime versions rotate yearly (Node 18/20 were deprecated for chatflow code in Aug 2026, changelog; expect Node 20/22 and Python 3.x for workflows [verify]).
- Secrets: stored under the action's "Secrets" and injected as environment variables (`process.env.MY_SECRET` / `os.getenv`); never hard-code tokens; use a Service Key or project-app token with minimal scopes (legacy private app creation disabled Oct 2026, changelog).
- Input: `event.object.objectId`, `event.inputFields` (properties you map in, keep the list short); output: `callback({ outputFields: { key: value } })` / `return {"outputFields": {...}}`; output fields (string, number, boolean, datetime, enumeration, phone [verify]) become available to later actions ("Copy property value" from action output).
- Limits [verify]: 20 s execution timeout, 128 MB memory, bundled `@hubspot/api-client` and `axios` (Node) / `requests` + `hubspot-api-client` (Python); errors log in the action log for 90 days; actions are retried on 429 by HubSpot's client only if you implement it, otherwise the record is marked "action failed" and continues.
- Practice: one responsibility per action, log key values to a `tmp_`/`ops_` property for debugging, version the source in git (workflows API round-trips `sourceCode`, community 2026-10), test with the "Test action" panel on a test record, keep a counter property to detect loops, and remember each API call inside counts toward the account's daily API limit.

Skeleton (Node.js; shape per the developer doc, [verify] against the current page):

```javascript
// Workflow custom code action – reads the enrolled contact, looks up its primary company,
// writes an output used by the next "Copy property value" action.
const hubspot = require('@hubspot/api-client');

exports.main = async (event, callback) => {
  const client = new hubspot.Client({ accessToken: process.env.CRM_TOKEN }); // secret "CRM_TOKEN"
  const contactId = event.object.objectId;
  const erpId = event.inputFields['int_erp_customer_id'];          // mapped under "Property to include in code"

  try {
    const assoc = await client.crm.associations.v4.basicApi.getPage('contacts', contactId, 'companies');
    const primary = assoc.results.find(r => r.associationTypes.some(t => t.typeId === 1)); // typeId 1 = contact→company "Primary" [verify]
    callback({
      outputFields: {
        company_id: primary ? primary.toObjectId : '',
        has_erp_id: erpId ? 'true' : 'false'                             // enumeration/boolean output for a value-equals branch
      }
    });
  } catch (err) {
    console.error(err.message);                                          // visible in the action log (90 days)
    throw err;                                                           // marks the action failed instead of silently continuing
  }
};
```

Python equivalent: `def main(event): ... return {"outputFields": {"company_id": ..., "has_erp_id": ...}}` with `hubspot` (hubspot-api-client) and `os.getenv("CRM_TOKEN")`. Keep secrets out of `console.log`.

### 5.5 Webhook action

POST/GET to any HTTPS endpoint with request signature or custom header auth, body = all properties or a custom JSON body; responses can be written back to properties (Data Hub Pro+). The workflows API `GET` omits the webhook's custom request body and `PUT /automation/v4/flows/{id}` replaces the whole flow, so API round-tripping silently drops it; skip flows with webhook actions or use custom code instead (community, 2026-10). Secure the receiver by validating the `X-HubSpot-Signature` header.

### 5.6 Limits, logs, testing, versioning, naming, documentation

- Workflows per account: Starter 50; Pro **300**; Enterprise **1,000**; Data Hub Pro 400 / Ent 1,100; +100 per Brands; +100 per $200/mo Workflows Limit Increase, max 10,000; highest applicable limit applies (KB workflows-faq 2026-08; catalog).
- Logs: successful execution logs 100,000/day (errors always logged); action logs kept **90 days**; enrollment history **6 months** (KB, 2026-08). Sandbox: 100k enrollments/day (KB sandbox, 2026-07).
- **Testing**: "Test" in the editor dry-runs one record and shows the path; "Test action" on custom code/webhook; enrol a test contact manually; in Enterprise use the standard sandbox then deploy (≤ 300 changes per deploy). Never test marketing-email workflows with real segments; add a branch "email contains @yourdomain" during UAT.
- **Versioning/cloning**: workflows have a revision history (restore previous versions); clone before a big change, rename the old one `... – v1 (archived <date>)`, turn it off, keep 30 days, delete. Turning a workflow off does not unenrol records; records resume when turned on unless you unenrol them.
- **Naming**: `[Area] | [Object] | [Purpose] | [Trigger]` + version, e.g. `MKT | Contact | Nurture – Webinar follow-up | Form: Webinar Q3 – v2`; areas MKT, SALES, CS, OPS, INT (05 research §1.6). One folder tree per area.
- **Documentation**: description field mandatory (purpose, owner, properties written, dependencies, last review); a workflow register (name, object, trigger, goal, unenrollment, owner, last review); one "owner" workflow per property written; quarterly review of workflows with 0 enrolments in 90 days [heuristic].

Pre-publish checklist (say these out loud before "Review and publish"):

1. Trigger: filter criteria or event? Will existing records be enrolled, and is that intended (how many? check the preview count)?
2. Re-enrollment: off unless a specific trigger needs it; if on, which guard prevents duplicate sends/tasks?
3. Goal and unenrollment: who must never receive this (customers, open deals, unsubscribed, competitors)? Suppression segment attached?
4. Writes: which properties does it set, and is it the only writer? Does any write re-trigger another workflow (loop)?
5. Sends: subscription type, legal basis, double opt-in, frequency safeguard, sending domain authenticated, test send done?
6. Timing: delays vs execution window; time zone of the account; delays before branches that depend on just-written data.
7. Permissions and tier: rotation seats, Enterprise-only actions, credits for AI actions, Data Hub for code/webhooks.
8. Rollback: how do you stop it (turn off + unenrol all), what cannot be undone (emails, deletes, merges, owner overwrites)?
9. Name, folder, description, register entry, owner.

### 5.7 Troubleshooting: contacts not enrolling (most frequent first)

1. Workflow not turned on, or turned on **after** the record already met filter criteria and "enroll existing" was not chosen → check Enrollment history + revision history (activation time); fix: manual enrol or clone with "enroll existing".
2. Event trigger: the event did not occur after activation (form submitted earlier, property changed by import/API that does not fire "event" triggers [verify]) → switch to filter criteria on the resulting property or re-fire the event.
3. Re-enrollment off and the record was enrolled before, or it **met the goal** earlier (permanent block) → Enrollment history on the record; fix: enable re-enrollment on the specific trigger, or time-bound the goal.
4. Suppression segment / unenrollment criteria exclude it (setting unenrollment triggers also blocks enrolment) → check Settings tab.
5. Criteria logic: AND vs OR groups, "is known" vs "is equal to", date "is before/after" with time zones, association filter on the wrong label, segment-membership criteria pointing to a segment that is still processing → use "Test" with the record.
6. Merged record (default: no enrolment from merge-caused changes), Salesforce-synced contact without the integration window, record in a different object (company workflow expecting contact data) → merge date vs enrollment date.
7. Workflow limit reached, workflow in a Brand the record is not in, user lacks permission to see enrolment (blanks in history) → Super Admin check.
If none applies: Enrollment history tab → Test → revision history → re-enrollment settings → goal/suppression → HubSpot Support (they see non-enrollment reasons) (community, 2026-06).

### 5.8 Troubleshooting: action skipped / not executed

1. Execution time window outside business hours (actions wait, delays run) → check "Execution timing"; use "Delay until day/time".
2. Branch evaluated before data arrived (owner set by rotation a second earlier, association created by integration later) → add a 1–2 min delay before the branch (community, 2026-10).
3. Goal met mid-flow → record unenrolled before the action.
4. Marketing email skipped: contact non-marketing, unsubscribed from the subscription type, bounced, no legal basis with GDPR on, double opt-in unconfirmed (retries 24 h), frequency safeguard, email not published or in a different Brand.
5. Property action skipped: property is calculated/read-only, enumeration value no longer exists, "Append" on cross-object edit (known bug), value violates validation rule, sensitive property without permission.
6. Rotate owner: no eligible users (paid seat required for leads/deals, all users Away), "overwrite existing owner" off and owner already set.
7. Custom code / webhook failed: look at the action log (90 days), error body, 429 from API limits, secret missing, timeout.
8. Enroll in sequence: sequence not shared with the sending user, missing personalization token value, contact already in a sequence (one at a time), sender inbox disconnected (community, 2026-10).
9. Create task/ticket/deal: required or conditional properties missing (enforced since 2026-09), pipeline/stage mismatch.

---

## 6. Sequences vs workflows vs Marketing Studio / Journeys

| | Sequences | Workflows | Marketing Studio campaign automation (beta) / Journeys |
|---|---|---|---|
| Purpose | 1:1 sales outreach from a rep's connected inbox | Data and process automation, marketing nurtures | Campaign-level orchestration across channels on a canvas |
| Sender | The user (sales email templates) | HubSpot marketing email (subscription types apply) or internal | Marketing email / ads / SMS inside a campaign |
| Tier | Sales/Service Hub Pro+ with a Sales/Service seat; individual inbox, not a team inbox (KB sequences, 2026-08) | Marketing/Sales/Service/Data Pro+ (Starter limited) | Marketing Hub Pro+ [verify]; **Journeys sunset 2026-11-30** (KB use-journeys, 2026-10) |
| Enrolment | Manual, bulk (max 3 emails/min), from a record, workflow action (Enterprise), API (`automation.sequences.write`, user-level auth, 2026-09) | Triggers, manual, API | Campaign builder |
| Unenrolment | Automatic on reply, meeting booked, bounce (contact or whole company); one sequence per contact at a time (community, 2026-08) | Goal, unenrollment criteria, suppression segments, manual, "unenroll from other workflows" | Campaign exit rules |
| Limits | 5,000 sequences/account (Pro/Ent); **500 (Pro) / 1,000 (Ent) automated sends per user per rolling 24 h**, Starter 500 (catalog); 10 email templates per sequence; delays up to 90 business days; provider caps still apply (Gmail ~350–2,000/day, M365 ~1,000/day, community 2026-02) | 300 / 1,000 workflows; 250 triggers; marketing email monthly send limit 10×/20× contact tier (catalog) | [not verified] |
| Extras | Business days, send windows, task steps that pause, LinkedIn steps, A/B on steps | Branches, custom code, webhooks, rotation, AI actions | AEO score, campaign agent (credits) |

Rules: if a human should reply, use a sequence; if the system acts on data, use a workflow; use workflow → sequence (Enterprise) for hand-raiser outreach; batch enrol 25–30 contacts to avoid provider blocks and create an M365 outbound anti-spam policy (community, 2026-02); manual enrolment blocks on empty personalization tokens even with fallbacks, automatic enrolment uses the fallback (community, 2026-10).

Sequence unenrolment rules (KB sequences, 2026-08; sequence settings):

| Event | Default | Configurable |
|---|---|---|
| Contact replies to any sequence email | Unenrolled | Can extend to "unenroll all contacts at the same company" |
| Meeting booked via HubSpot meetings link | Unenrolled | Same company option |
| Email bounces or contact unsubscribes (sales unsubscribe link) | Unenrolled | — |
| Task step not completed | Sequence pauses until the task is done | Task due date, auto-skip [verify] |
| Contact enrolled in a second sequence | Blocked (one sequence at a time) | Unenrol first |
| Deal created / lifecycle changed | Not automatic | Workflow action "Unenroll from sequence" (Enterprise) or manual |

Check the Enrollments tab on the contact record for the unenrol reason (community, 2026-10).

---

## 7. Lead scoring (short form; strategy in `marketing-playbooks.md`)

- New scoring tool (KB understand-the-lead-scoring-tool, 2026-09): **Engagement**, **Fit** and **Combined** scores for contacts and companies; deals combined only. Contact scores need Marketing Hub Pro/Ent; company scores MH or SH Pro/Ent; deal scores SH Pro/Ent. Combined grid labels A1–C3 (letter = fit, number = engagement). Score counts: 5 (Pro) / 50 (Ent) (catalog); AI-built scores MH Enterprise with ≥ 25 converted + 25 non-converted contacts (KB build-lead-scores-with-ai, 2026-08).
- **Decay**: linear, per engagement event group, 1/3/6/12-month intervals, retroactive; not available on segment-membership criteria (use date filters). Group caps and min/max totals; records re-evaluated on activation.
- Legacy "HubSpot Score" properties stopped updating **2025-08-31** (KB); Lead Scoring API in public beta on `2027-03-beta`.
- Data-model hooks: score properties are read-only; trigger MQL with a filter-criteria workflow on the combined label, not with an event; hand-raisers bypass scoring; store `sales_unqualified_reason` for the feedback loop; report MQL→SQL by score band.

---

## 8. Imports, deduplication and data quality

### 8.1 Import rules (KB format-import-files, 2026-09)

| Rule | Detail |
|---|---|
| File | .csv/.xlsx/.xls, one sheet, header row matching property labels or internal names, < 1,000 columns, UTF-8 |
| Limits (paid) | 512 MB per file; 1,048,576 rows per file; 500 imports and 10M rows per rolling 24 h (80M via Imports API); 3 simultaneous imports (max 2 over 10,000 rows). Free: 20 MB, 50 imports, 500k rows. |
| Dedup keys | Contacts: email, Record ID or custom unique-value property (email must still be unique); companies: domain, Record ID or unique property (duplicate domains allowed only with a custom unique key); secondary emails match existing contacts; other objects: Record ID or unique property. No identifier → duplicates. |
| Update vs create | Choose "Create and update", "Create only" or "Update only"; updates need Record ID or a unique property; **blank cells are ignored** (they never clear values; use bulk edit or a workflow to clear). |
| Associations in one file | Each row carries identifiers of every object (`Record ID - Contacts`, `Record ID - Companies`); one row per association; identical object data across rows = one record in create-and-update mode; same-object associations need a checkbox and at least one existing record per pair; "Association label" column (Pro/Ent; labels must exist; `Primary` sets primary company; `;` separates several); parent/child companies via separate import. |
| Owner | Column `[Object] owner` with user email or internal owner value (names break on duplicates); assigned owners get no notification. |
| Values | Enumerations must match label or internal value (default enumerations: English); multi-checkbox `a;b;c`, leading `;` appends; dates in d-m-y / m-d-y / y-m-d with /, - or . ; date-time `hh:mm` or UNIX ms; phone `+4940...`; values that break validation rules are not imported; company domain keeps only the top-level domain. |
| Required per object | Contacts: email; Companies: name or domain; Deals: name, pipeline, stage; Tickets: name, pipeline, status; Line items: name, quantity, price + deal; activities: body/notes + Activity date (else import time). |

Lifecycle stage on import only moves forward; marketing contact status is set by the import option (watch the tier cost); legal basis can be imported (GDPR mode).

### 8.2 Duplicate management (KB manage-duplicate-records, 2026-10)

HubSpot dedupes on create by email (contacts), domain (companies), Record ID and unique-value properties. The Duplicates tool (Pro/Ent) scans daily comparing name/email/IP country/phone/zip/company (contacts) and domain/name/country/phone/industry (companies); shows 10k pairs; bulk merge needs Data Hub Pro (30k) / Enterprise (100k); custom rules 2 per object with up to 9 exact-match properties (Data Hub Pro/Ent); merge rules up to 5 criteria + 20 property overrides; rejected pairs can be rolled back 14 days; merges are irreversible (see §2.4); merge history export 90 days (Data Quality tool only). Similarity score ≥ 90 is safe to bulk-merge [heuristic, community 2026-10]. Shared email domains (gov.uk, gmail.com) auto-associate contacts to the wrong company: exclude them in Settings → Objects → Companies → "Automatically create and associate companies" domain blocklist and map form company fields to the contact `company` property, not the company object (community, 2026-10).

### 8.3 Formatting and data quality automation

Data Quality overview (Data Hub): daily scans (Starter), real time + anomalies (Pro/Ent); formatting issues (casing, whitespace, placeholders like "n/a") accept/reject/automate (KB data-quality-command-center); workflow **Format data** action (capitalise, trim, date/number formats, custom formulas) paired with Edit record (KB format-your-data-with-workflows); property validation and automatic formatting rules; Data Model health check (16 checks: low-fill/inactive/duplicate properties, pipelines without closed stage, low-count lifecycle stages; KB 2026-08); weekly data quality digest; Data agent enrichment consumes credits (set limits).

### 8.4 Common import disasters and how to avoid them

| Disaster | Prevention |
|---|---|
| 40,000 duplicate contacts because the file had no email or used a name column | Always include email / Record ID / unique key; run "Create only" never without a key. |
| Owners overwritten for the whole base | Remove the owner column unless assignment is intended; never overwrite owner blindly; use "Update only" with a filtered file. |
| Lifecycle jumped to Customer for prospects | Omit lifecycle in the file; let the router workflows set it. |
| Marketing contact tier exceeded overnight | Choose "Set as non-marketing" on import; cap marketing contacts (KB marketing-contacts, 2026-09). |
| Enumeration values created as free text / mismatched options | Map to existing options; export the property's options first; fix picklists at source. |
| Dates shifted by one day | Use y-m-d and the account time zone; test 20 rows and check property history. |
| Workflows fired on the import (welcome emails to 10k legacy contacts) | Pause event-based workflows or exclude via a `STAT – Import <date>` suppression segment; import in a maintenance window. |
| No way back | Backup export of the affected objects (all properties) before every import; keep the import file; use "View import" to undo (HubSpot can delete records *created* by an import, not restore overwritten values). |
| Associations missing | Keep legacy IDs as unique properties on each object and associate in a second pass; test with 20 rows → 500 rows → full load. |

---

## 9. Permissions and teams

- Roles: **Super Admin** (everything incl. billing, Audit Logs, data model, sensitive data, labels), **Admin/permission sets** (reusable bundles of permissions, Pro/Ent), users with seat types Core / Sales / Service / Revenue / View-Only / Partner (catalog). Keep Super Admins ≤ 3–5 (05 research §1.3).
- **Teams**: Pro 10 teams; Enterprise 300 with **hierarchy** (parent/child teams; "Team only" permissions include child teams), +100 per Teams Limit Increase (catalog). Teams drive record visibility, rotation pools, report filters, meeting round-robin, help desk routing.
- **Record-level permissions** per object: All records / Team only / Owned only (view, edit, delete separately), plus "unassigned records" visibility; communicate/bulk delete/import/export/merge are separate toggles; **field-level permissions** (hide/read-only per property for teams or users) are Enterprise; Audit Logs (workflows, content, approvals) Enterprise (KB audit logs, 2026-04).
Reference permission matrix (adapt per client; "Team" = team only incl. child teams on Enterprise):

| Role | Contacts/Companies | Deals | Tickets | Import / Export / Bulk delete / Merge | Workflows & segments | Settings |
|---|---|---|---|---|---|---|
| SDR | View all, edit team | View all, edit owned | View | None | View | None |
| AE | View all, edit team | View all, edit owned (+ delete owned) | View | None | View | None |
| Sales manager | View/edit all | View/edit all, delete team | View | Export | View | Forecast, sequences for team |
| CSM | View all, edit team | View all | View/edit team | None | View | None |
| Marketing | View all, edit all | View | View | Import, export | Edit (marketing folder) | Marketing settings |
| RevOps admin | All | All | All | All | All | Super Admin or near |
| Finance / exec | View-Only seat | View | View | Export (finance) | View | None |
| Partner agency | Partner seat | per SOW | per SOW | per SOW | Edit | Super Admin only if contractually agreed |

- Day-one setup for a consultant: (1) named Super Admins and a technical admin user for integrations (not a person's login); (2) teams mirroring the org with hierarchy where Enterprise; (3) permission sets per role (SDR, AE, CSM, Marketing, Finance view-only, Partner); (4) default record permissions "Team only" for sales edit, "All" for view unless territories require otherwise; (5) export/import/bulk-delete/merge reserved for ops; (6) field-level protection on integration-owned and consent properties; (7) SSO + 2FA enforcement (Enterprise SSO); (8) Partner seat for the agency; (9) quarterly seat/permission review; (10) property/workflow creation only by admins via request form.

---

## 10. Limits quick table (catalog + KB, verified 2026-11-02; full list in `hubs-and-features.md`)

| Item | Starter | Professional | Enterprise |
|---|---|---|---|
| Workflows | 50 (restricted) | 300 (Data Hub 400) | 1,000 (Data Hub 1,100); +100/pack, max 10,000 |
| Enrollment triggers per workflow | 250 | 250 | 250 |
| Webhook triggers (Data Hub) | — | 10 | 100 |
| Action log / enrollment history | 90 days / 6 months | same | same |
| Custom properties per object | 1,000 | 1,000 | 1,000 (+500/pack, max 3,000) |
| Calculated properties | — | 40 | 200 |
| Enumeration options per property | 5,000 / 512 KB | same | same |
| Association labels | — | 50 per object pair | 50 per object pair |
| Associations per record per type | 250,000 (Free 10,000) | 250,000 | 250,000 |
| Custom objects | — | — | 10 definitions / 1M records (+10/+1M per pack) |
| Pipelines (all objects) | 15 | 100 | 350 |
| Segments active / static | 50 / 1,000 | 1,200 / 1,200 | 2,000 / 2,000 |
| Filters per segment | 250 (≤ 60 associated-object) | same | same |
| Teams | — | 10 | 300 + hierarchy |
| Lead scores | 5 (Sales Starter, pricing page) | 5 (catalog) / 10 (Sales pricing page) [discrepancy] | 50 |
| Sequences / sends per user per day | — / 500 | 5,000 / 500 | 5,000 / 1,000 |
| Import file / rows per day | 512 MB / 10M | same | same |
| Duplicate pairs (view / bulk merge) | — | 10k / 30k (Data Hub Pro) | 10k / 100k |
| Sandbox | — | — | 1 standard (+$750/mo); 100k enrollments/day |
| Owner-type property values per object | 250 | 250 | 250 |

---

## 11. Anti-patterns and fixes

| # | Anti-pattern | Symptom | Fix |
|---|---|---|---|
| 1 | Lifecycle stages as sales sub-steps (12+ stages) | Funnel unreadable, backwards moves blocked | ≤ 8–9 stages; Lead pipeline, Lead Status and deal stages for sub-steps |
| 2 | Default lifecycle automation + scoring + Salesforce all writing the stage | "Customers" without closed-won deals, Opportunities without deals | Turn defaults off; one router workflow per transition; integrity dashboard |
| 3 | Free-text where an enumeration belongs ("Industry" with 400 spellings) | Segments and reports disagree | Enumeration with validation; Format data clean-up; conditional options |
| 4 | Custom "Country"/"Lead source" next to the default property | Imports and integrations write to different fields | Use the default; migrate values with a workflow; archive the duplicate |
| 5 | Custom object mirroring contacts/companies ("Partner", "Student") | Double reporting, broken associations | `contact_type` property + association labels |
| 6 | Several workflows setting the same property | Flapping values, loops | One owner workflow per property; document in description |
| 7 | Nurture without goal, suppression or unenrollment | Prospects get drip emails during a sales cycle, customers get prospect content | Goal on the outcome, suppression segments (open deal, customer, competitor), unenrollment triggers |
| 8 | Re-enrollment on without guard rails | Duplicate emails/tasks every property flap | Re-enrol only on the specific trigger; add "last enrolled" timestamp branch |
| 9 | Triggering on "Added to segment date" | Welcome flow fires when an email address changes | Trigger on the subscription/form event; short delay; branch on membership |
| 10 | Import without keys or with owner/lifecycle columns | Duplicates, overwritten owners, wrong stages | Keys, 20-row test, backup export, columns only for intended changes |
| 11 | Pipelines per rep/region, missing Won/Lost | Fragmented reports, no win rates | One pipeline per process; views per team; closed stages with 100/0 % |
| 12 | Merging without checking dependencies | Lost sync IDs, wrong primary company, unenrolled workflows | Pick the primary deliberately, review property overrides, merge before scoring/attribution go-live |
| 13 | Custom code for things a native action does, or a 300-line script in one action | Timeouts, undebuggable failures, API limits burned | Native first; small single-purpose actions; log outputs; version in git |

---

## 12. Sources

- Catalog and technical limits (verified 2026-11-02): https://legal.hubspot.com/hubspot-product-and-services-catalog/products · https://legal.hubspot.com/hubspot-product-and-services-catalog/technical-limits · https://legal.hubspot.com/hubspot-product-and-services-catalog/add-ons
- KB objects (2026-10-02): https://knowledge.hubspot.com/object-settings/understand-objects · custom objects (2026-10-07): https://knowledge.hubspot.com/object-settings/create-custom-objects · association labels (2026-08-31): https://knowledge.hubspot.com/object-settings/create-and-use-association-labels
- KB property field types (2026-09-29): https://knowledge.hubspot.com/properties/property-field-types-in-hubspot · automatic formatting/validation: https://knowledge.hubspot.com/properties/automatic-formatting-for-property-rules · merge records (2026-09-05): https://knowledge.hubspot.com/records/merge-records
- KB lifecycle stages (2026-07-17): https://knowledge.hubspot.com/records/use-lifecycle-stages · lifecycle sync: https://knowledge.hubspot.com/object-settings/manage-how-lifecycle-stages-sync-between-objects · lead status: https://knowledge.hubspot.com/articles/kcs_article/contacts/how-can-i-use-the-lead-status-property-in-my-sales-process · leads: https://knowledge.hubspot.com/records/manage-leads · lead pipeline automation: https://knowledge.hubspot.com/object-settings/set-up-lead-pipeline-automation · rotation: https://knowledge.hubspot.com/workflows/assign-and-rotate-record-owners-using-workflows
- KB workflows FAQ (2026-08-03): https://knowledge.hubspot.com/workflows/workflows-faq · enrollment settings (2026-06-23): https://knowledge.hubspot.com/workflows/manage-workflow-enrollment-settings · goals: https://knowledge.hubspot.com/workflows/use-goals-in-contact-based-workflows · format data: https://knowledge.hubspot.com/workflows/format-your-data-with-workflows · custom code (developer doc, not fetched): https://developers.hubspot.com/docs/api/workflows/custom-code-actions · journeys sunset (2026-10-02): https://knowledge.hubspot.com/workflows/use-journeys · Marketing Studio automation: https://knowledge.hubspot.com/campaigns/automate-your-campaign-in-marketing-studio
- KB sequences (2026-08-17): https://knowledge.hubspot.com/sequences/create-and-edit-sequences · sales send limits: https://knowledge.hubspot.com/connected-email/sales-email-send-limits
- KB scoring (2026-09-02): https://knowledge.hubspot.com/scoring/understand-the-lead-scoring-tool · AI scores (2026-08-14): https://knowledge.hubspot.com/scoring/build-lead-scores-with-ai
- KB import file format (2026-09-11): https://knowledge.hubspot.com/import-and-export/set-up-your-import-file · duplicates (2026-10-23): https://knowledge.hubspot.com/records/manage-duplicate-records · format issues: https://knowledge.hubspot.com/records/manage-property-format-issues · data quality: https://knowledge.hubspot.com/data-management/data-quality-command-center · data model health check (2026-08-21): https://knowledge.hubspot.com/data-management/use-the-data-model-health-check · marketing contacts (2026-09-14): https://knowledge.hubspot.com/records/marketing-contacts
- KB segments: https://knowledge.hubspot.com/segments/ · sandbox (2026-07-27): https://knowledge.hubspot.com/account-management/set-up-a-hubspot-standard-sandbox-account · GDPR/sensitive data (2026-09-11): https://knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account · audit logs (2026-04-23): https://knowledge.hubspot.com/account-management/view-and-export-account-activity-history · seats (2026-10-15): https://knowledge.hubspot.com/account-management/manage-seats
- Developer changelog (verified 2026-11-02): write validation enforcement https://developers.hubspot.com/changelog/crm-api-write-validation-enforcement · Fall 2026 Spotlight https://developers.hubspot.com/changelog/fall-2026-spotlight · July/Aug/Oct 2026 rollups https://developers.hubspot.com/changelog
- Community threads (2026): not enrolling https://community.hubspot.com/t/why-did-these-contacts-not-enroll-in-this-workflow/151163 · goals kicking out early https://community.hubspot.com/t/workflow-goals-kicking-contacts-out-too-early-and-what-it-did-to-our-lead-routing/162582 · Added-to-segment reset https://community.hubspot.com/t/primary-email-changes-triggers-an-added-to-segment-event/160738 · lifecycle drift https://community.hubspot.com/t/5-777-customers-with-no-closed-won-deal-untangling-lifecycle-stages-that-had-drifted-for-years/162576 · stage calculated properties https://community.hubspot.com/t/migrate-date-stage-calculated-properties-to-new-pipeline/163484 · workflow API webhook body https://community.hubspot.com/t/workflow-api-is-missing-webhook-custom-body-properties/162489 · sequences and M365 blocks https://community.hubspot.com/t/sequences-causing-microsoft-to-block-inbox-enterprise-plan/145844 · sequence tokens https://community.hubspot.com/t/why-do-sequences-require-values-at-enrollment-in-hubspot/161961 · duplicate companies https://community.hubspot.com/t/duplicate-companies/147203 · shared domains https://community.hubspot.com/t/contacts-on-a-shared-email-domain-wont-associate-to-the-right-company-heres-what-worked-for-us/162571 · labels in segments https://community.hubspot.com/t/association-labels-in-segments-not-showing-up/157646 · dropdown limits https://community.hubspot.com/t/when-your-dropdown-needs-more-options-than-hubspot-allows-reporting-falls-out-of-reach/162973
- Practitioner conventions [verify]: MediaJunction naming https://www.mediajunction.com/blog/how-to-establish-naming-conventions-and-folder-systems-in-hubspot · BabelQuest property sprawl https://www.babelquest.co.uk/en/hubspot-hacks/the-hidden-cost-of-property-sprawl-how-to-safely-clean-up-your-hubspot-portal · HubSpot blog workflow mistakes https://blog.hubspot.com/customers/5-biggest-workflow-mistakes-how-to-avoid-them
