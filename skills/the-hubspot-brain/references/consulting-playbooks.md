# Consulting playbooks: method, discovery, audit, implementation, decisions, effort, adoption

As of 2026-11-02. Facts cite the HubSpot Knowledge Base ("KB") or pricing/catalog pages with the date seen. **[verify]** = secondary source or practitioner consensus, not confirmed in HubSpot docs. **[heuristic]** = senior-consultant rule of thumb; every effort, rate and benchmark figure in this file is a heuristic range, not a quote.

## Contents

1. The consultant's method in HubSpot projects
2. Discovery question bank
3. Portal audit framework (10 areas, Data Model Health Check, report and 30/60/90 templates)
4. Implementation playbook (6 phases, naming conventions, 7 documentation templates)
5. Decision frameworks
6. Effort and pricing guidance
7. Change management and adoption
8. Stakeholder arguments (CMO / CRO / CFO / CTO)
9. Red flags and anti-patterns
10. Sources

---

## 1. The consultant's method in HubSpot projects

### 1.1 The seven-step answer shape (use for anything bigger than a how-to)

| Step | What goes in it | HubSpot-specific discipline |
|---|---|---|
| 1 Context | Situation, tier/seats, team, record counts, deadline, assumptions stated in one line | Name the hubs and tiers you are assuming; say which objects are in play |
| 2 Diagnosis | The real problem with evidence and impact (revenue, cost, risk, compliance) | Most "workflow problems" are lifecycle/lead-status definition or data-model problems; say so |
| 3 Options | 2–3 realistic options incl. "do nothing"; per option: tier/feature gate, effort, cost, risk, reversibility | Typical axis: native feature vs workflow vs custom code vs third-party tool |
| 4 Recommendation | One option, why, trade-offs accepted | Prefer the simplest configuration that meets the goal |
| 5 Steps | Ordered, with owner, dependency, exact settings path, test plan, rollout/comms | Property internal names, workflow names, enrollment criteria, endpoints |
| 6 Risks | Data, deliverability, adoption, compliance, billing; rollback plan | Flag re-enrollment, email sends, overwrites, merges, deletions, consent |
| 7 Metrics | Success metrics, owner, review date | Build the metric as a HubSpot report where possible, not a spreadsheet |

Headline recommendation first (one sentence), then the detail. Tables for options. Source: research consensus of partner methodologies, 2025–2026; structure mirrors SKILL.md "Design or recommendation" format.

### 1.2 The clarifying-question set (max 6; ask only those that change the answer)

| # | Question | Why it changes the answer |
|---|---|---|
| 1 | Which hubs, tiers and seat types do you have (per hub)? | Gates ~60% of answers: scoring, custom objects, sequences, forecasting, datasets, sandboxes, SSO, Brands |
| 2 | How many records and users; which regions, languages, brands? | GDPR/DOI design, Brands add-on, marketing-contact cost, migration size, team hierarchy |
| 3 | What business outcome by when? | Decides scope cut-off and whether phased delivery is needed |
| 4 | What exists already and must not break (workflows, scoring, integrations, imports)? | Determines blast radius, regression tests, whether to rebuild or refactor |
| 5 | Who owns the system after the project (named admin, FTE share)? | Decides how much governance/documentation vs raw build; partner vs in-house |
| 6 | Sandbox available (Enterprise) or production changes only? Any IT/legal constraints (DNS, consent, data residency)? | Test path, deliverability work, EU hosting, who can edit DNS |

Ask at most 3–5 at once; propose defaults: "If I don't hear otherwise, I'll assume Marketing Pro + Sales Pro, EU-hosted, GDPR settings on."

### 1.3 Tone rules

- Distinguish HubSpot fact (cite KB + "updated <date>") from consultant opinion (say "my recommendation").
- Always flag: tier gate ("Enterprise only"), beta status, HubSpot Credits consumption, GDPR/consent implications for EU clients, and anything irreversible.
- Prices and limits carry "as of <month year>" and a pointer to hubspot.com/pricing or the Product & Services catalog (legal.hubspot.com).
- When HubSpot cannot do it natively, say so in the first sentence, then give the nearest workable path (workflow workaround, Data Hub custom code, iPaaS, custom app) with its cost.
- "I don't know, here is how we find out" beats a confident guess. Name the exact place to check (Settings path, report, API endpoint).
- Never let the team that benefits from a model (attribution, scoring threshold, stage probability) pick it alone.

---

## 2. Discovery question bank

Grouped by area. Each line: question → why it matters. Pick 8–15 for a first call; the rest for workshops.

**Business model and goals**
- Which revenue/pipeline/retention number must move in 12 months, and how is it measured today? → defines the success metric and the reporting layer to build first.
- Who sponsors, who decides, who owns HubSpot after go-live? → adoption risk and governance design; no named admin = red flag.
- Inbound vs outbound vs partner vs PLG share; sales cycle, ACV, deals/month? → decides Marketing-vs-Sales-heavy design, sequences vs nurtures, scoring need.
- B2B, B2C, both; multi-brand / multi-region / multi-language? → Brands add-on (MH Enterprise, $1,000/brand/mo catalog Nov 2026), subscription types, sending domains, DOI design.
- Buying committee size? → company-level lifecycle, association labels (buying roles), ABM features.

**Teams and seats**
- Users by role (SDR/AE/CSM/marketing/finance/exec)? Who only needs to read? → Core vs Sales/Service seats vs free View-Only; seats cannot be reduced before renewal (KB manage-seats, 2026-10-15).
- Renewal date and current contract? → upgrade timing, negotiation window, seat swaps for credits.
- Prior CRM failures and why; who are the sceptics? → change plan, champion selection, training format.

**Data model**
- Source systems and record counts per object (contacts, companies, deals, tickets, custom)? → migration size, tier limits, custom-object need (Enterprise).
- System of record per field (CRM vs ERP vs product DB)? → sync rules, "source-of-truth" doc, avoids two-way-everything.
- Known quality issues (duplicates, missing emails/domains, free-text countries/industries)? → clean-at-source plan before import; dedupe tooling tier (Data Hub Pro/Ent for bulk).
- Which entities have their own lifecycle (subscriptions, assets, projects, locations)? → custom object vs property decision (section 5.4).

**Marketing**
- What is an MQL/SQL in writing; who accepts/rejects and within what time? → lifecycle definitions, SLA workflow, scoring thresholds.
- Email volume, subscription purposes, consent history, double opt-in in place? → legal basis, DOI (Advanced DOI = Pro/Ent), suppression, deliverability baseline.
- Sending domains, DNS owner, SPF/DKIM/DMARC editable by whom? → authentication is a go-live blocker; bulk-sender rules.
- Website: CMS, tracking code, consent banner, UTM discipline, forms (HubSpot or third party)? → attribution quality, Forms API routing, cookie categories.
- Attribution expectation: first touch (Pro) or revenue multi-touch (MH Enterprise)? → tier decision, dashboard design.

**Sales**
- Walk me through a lead from first touch to closed-won and renewal; where does it stall? → pipeline design, stage exit criteria, stale-deal automation.
- How many genuinely different sales processes (new business, renewal, upsell, partner)? → one pipeline per process, not per team.
- Forecasting today (spreadsheet? categories?) → Forecast tool (Pro+), category mapping workflow, rep cadence.
- Outreach model: 1:1 by reps, automated, both? → sequences (Pro+ seat) vs workflows vs workflow→sequence (Enterprise).
- Quotes, discounts, approvals, e-sign, invoicing in or outside HubSpot? → Revenue Hub (Pro/Ent, Revenue seat) vs ERP; packaging changed mid-2026 [verify].

**Service**
- Channels (email, chat, WhatsApp, phone, forms), volumes, priorities, SLAs promised to customers? → help desk setup, SLA rules (advanced/skills routing = Enterprise [verify]), seat count.
- Knowledge base content exists? Who owns it? → Customer Agent readiness (credits per resolution), deflection targets.
- Onboarding/renewal process after closed-won? → ticket pipelines vs deal pipelines, CS workspace, health score.

**Integrations**
- ERP/billing, support, webinar, ads, enrichment, BI/warehouse, telephony, e-signature: which, and who owns each? → native vs iPaaS vs custom matrix (section 5.3); API budget.
- Existing API/iPaaS usage and developer availability? → build vs buy, maintenance owner, date-based API versioning upkeep (2026).
- Salesforce or Dynamics stays in place? → coexistence rules, inclusion segment, field-level sync rules, one owner system.

**Reporting**
- Which 5 numbers does leadership look at weekly; which are built by hand in spreadsheets? → dashboard set per audience; shadow-spreadsheet elimination.
- Cross-system KPIs needed (CAC incl. ERP cost, NRR from billing)? → datasets/Data Studio (credits), warehouse sync (Data Hub Enterprise) or BI export.

**Compliance**
- Data hosting region (Settings → Privacy & Consent → Data Hosting)? → EU (Frankfurt) availability; migration tool for Starter+ (KB data-hosting FAQ, 2026-07-24).
- Legal basis per source, retention/deletion policy, DOI proof, cookie consent (TTDSG § 25 in DE)? → consent properties, deletion workflows, banner categories; verify with counsel.
- Sensitive data (health, financial)? → Sensitive Data (Enterprise, opt-in) with reduced feature coverage; otherwise keep it out of HubSpot.

**Budget and timeline**
- Budget for licences vs services; hard deadline (renewal, event, fiscal year)? → phase plan, MVP scope, which work moves to phase 2.
- Appetite for HubSpot Credits/AI spend; who sets limits? → credit caps (default account limit 150% of monthly allotment; alerts 75/85/90%; KB credits 2026-09-16).

---

## 3. Portal audit framework

Score each check Red / Amber / Green. Evidence first: export property CSVs (Settings → Properties → Export), workflow list, connected apps, Email Health, Data Quality overview, Data Model Health Check. Audit shape in SKILL.md "Audit" format.

### 3.1 Severity rubric

| Severity | Definition | Examples |
|---|---|---|
| Critical (Red) | Causes wrong decisions, lost revenue, legal exposure or cost leakage now | Unauthenticated sending domain; marketing email without legal basis; Won/Lost stages missing; two-way sync overwriting owners |
| High (Amber) | Degrades reporting, adoption or deliverability within a quarter | > 9 lifecycle stages; scoring with no feedback loop; 30%+ duplicates on companies; no required stage properties |
| Medium | Hygiene debt that raises every future project's cost | Property sprawl, workflows without descriptions, no naming convention, stale dashboards |
| Low | Cosmetic or best-practice gaps | Missing property descriptions, folders, unused templates |

### 3.2 The ten areas

| # | Area | What to check (where) | Typical findings | Fix |
|---|---|---|---|---|
| A | Account and governance | Settings → Users & Teams: Super Admin count (target ≤ 3–5 [heuristic]), unused paid seats, View-Only use for execs/finance (free, unlimited); teams vs org chart (hierarchical teams = Enterprise); permission sets, field-level permissions, SSO (Enterprise); Settings → Account Management → Audit Logs (Enterprise categories); Partner seat for agency | 10+ Super Admins; execs on Core seats; agency on a client paid seat | Permission sets per role; View-Only for readers; swap unassigned seats for credits at renewal (KB manage-seats 2026-10-15) |
| B | Data model and properties | Property export per object: custom vs default count, fill rate, last updated, used-in (Property Insights in Data Quality overview); duplicates of defaults (custom "Country"), free-text where enumeration needed, inconsistent options; property groups, descriptions, validation rules/automatic formatting; conditional stage properties; **Data Model Health Check** (3.3) | 400 custom contact properties, 60% under 5% fill; three "lead source" fields; no groups | Governance (request form, admin-only creation); archive after exporting history; Property Insights quarterly; validation rules |
| C | Lifecycle and lead status | Settings → Objects → Contacts → Lifecycle stage: stage list, definitions documented?, automation toggles (deal created → Opportunity, closed-won → Customer; company→contact sync) (KB lifecycle sync); Lead status values; Leads object activated and lead pipeline automation (Sales Pro/Ent) | 14 stages used as sales steps; MQL set manually; Customer never set because toggle off; Lead status with 20 values | Return to ≤ 8–9 stages [heuristic]; sub-steps via Lead status / lead pipeline / deal stages; document entry rules; turn on automation; backwards moves only via controlled workflow |
| D | Pipelines and deals | Settings → Objects → Deals → Pipelines: count vs real processes; open stages ≤ 7 [heuristic]; Won/Lost stages exist (required for sales reports; KB pipelines); probabilities realistic (defaults 20/40/60/80/90/100/0); forecast category mapping; required stage properties; approvals; stale deals (> 2× average cycle); line items vs free-typed amounts | Pipeline per rep/region; no Closed lost; 90% of deals in stage 1; amounts typed by hand | One pipeline per process + views per team; closed stages; stale-deal workflow (no activity 14 days → task); products/line items |
| E | Data quality | Data Management → Data Quality: Duplicates tool pairs (Pro/Ent; bulk + custom rules Data Hub Pro/Ent; KB duplicates 2026-10-23), formatting issues, contacts without email/owner/company, companies without domain, marketing vs non-marketing ratio | 25% duplicate companies (no domain); "n/a" placeholders; 40% contacts without owner | Enrich domains → dedupe companies → contacts; format-data workflows; owner-assignment rules; run before scoring/attribution go-live; merges are irreversible — sample first |
| F | Marketing and consent | Marketing contacts vs tier (Settings → Marketing Contacts); Settings → Content → Domains & URLs → Email Sending: DKIM + SPF + DMARC = "Authenticated" (KB 2026-09-22); Privacy & Consent: GDPR settings, legal basis fill, DOI; subscription types per purpose/brand; Email Health 30-day (bounce, spam, unsub); graymail suppression; frequency safeguard; tracking code on all domains, consent banner categories, UTM/campaign use; forms (orphan, spam, consent blocks); legacy CTAs (no new ones since 2025-11-30) | "Partially authenticated"; 60k marketing contacts, 20k unengaged; one "Newsletter" subscription type for everything; no legal basis populated | Authenticate + DMARC rollout; non-marketing automation + cap; one subscription type per purpose; re-engagement then suppress; consent properties on every form |
| G | Automation | Automations → Workflows: active with 0 enrollments in 90 days [heuristic], no description, no folder, several workflows setting the same property, re-enrollment on without suppression, nurtures without goals, company/deal/ticket workflows without unenrollment; Sequences: adoption by rep, reply rates, auto-unenroll | 180 workflows, 70 untouched; three workflows fighting over lifecycle stage; nurture sends to active opportunities | Workflow register; one owner workflow per property; goals + suppression segments; archive; naming convention |
| H | Sales and service tooling | Meetings links per rep; shared templates/snippets; playbooks (Pro+ seat); calling + recording consent (DACH two-party [legal verify]); forecast usage; ticket pipelines, SLAs, routing, help desk channels, KB articles, surveys | Reps book via Calendly; no forecast submissions; one ticket pipeline for support and onboarding; no SLA | Role-based enablement; forecast cadence; one pipeline per service process; SLA rules by priority |
| I | Integrations | Settings → Integrations → Connected apps: owner per app, sync errors, API usage vs daily limit (Pro 625k/650k discrepancy [verify], Ent 1M; catalog Nov 2026), webhook subscriptions, Private Apps with over-broad scopes, Salesforce sync health and inclusion segment, Data Sync mappings | 12 apps nobody owns; Zapier zaps failing silently; Salesforce "two-way everything"; Private App with all scopes | App owner register; integration spec per sync; field-level rules; scope minimisation; error-queue review weekly |
| J | Reporting | Dashboards per audience (exec, marketing, sales, service), stale reports, attribution model consistency, reports built on wrong properties (manual date fields), spreadsheet shadow reports | 40 dashboards, 3 used; marketing reports first-touch, sales reports last-touch; weekly pipeline review in Excel | Dashboard set per audience with owner; two attribution models side by side; run the meeting from the dashboard |

### 3.3 HubSpot Data Model Health Check (all tiers; KB use-the-data-model-health-check, updated 2026-08-21)

Where: Data Management → Data Model (Overview tab, Oct 2026) or the health check entry point in the data model tool. Runs 16 checks grouped by object element; enumerated below from the KB summary [verify exact list of 16 and thresholds in the KB page]:

| Group | Checks | Consultant reading |
|---|---|---|
| Custom objects | Custom objects with few records; custom objects with no associations/low association use | Candidate for removal or replacement by property/association label (Enterprise cost) |
| Associations | Association labels with few associated records; unused labels | Labels created for a one-off report; archive |
| Properties | Low fill rate; not updated recently (inactive); likely duplicates (similar names/types); not used in lists, workflows or reports | Core of property sprawl; cross-check with Property Insights before archiving |
| Pipelines | Too many stages; missing closed (won/lost) stage; stages with few records | Fix closed stages first (reports), then collapse stages |
| Lifecycle | Lifecycle stages with low record count; custom stages unused | Evidence for returning to the default model |

Treat the health check as the starting list, not the audit: it does not see naming, consent, deliverability, integrations or reporting.

### 3.4 Audit report template

```
1. Executive summary: 5 headline findings, overall RAG per area, top 3 actions, estimated effort (ranges)
2. Scope and method: hubs/tiers, portal size, exports reviewed, date, what was not reviewed
3. Findings by area (A–J): finding → evidence (screenshot/export/count) → severity → impact → fix → effort (S/M/L) → owner
4. Data Model Health Check results (attached export) with consultant annotations
5. Quick wins (≤ 2 h each, no risk): list
6. 30/60/90 plan (3.5)
7. Risks and dependencies (DNS access, Enterprise gates, credits, legal review)
8. Appendix: property inventory, workflow register extract, connected apps list, naming convention proposal
```

### 3.5 Prioritised 30/60/90 plan template

| Window | Focus | Typical items | Exit criterion |
|---|---|---|---|
| Days 1–30: stop the bleeding | Critical/Red, no-regret hygiene | Authenticate domains + DMARC p=none; closed stages + probabilities; Super Admin cleanup; marketing-contact cap and non-marketing automation; legal basis backfill plan; freeze property creation; workflow register started | No Red findings open; weekly pipeline review runs from a dashboard |
| Days 31–60: fix the model | High/Amber structural work | Lifecycle + lead status redesign with documented definitions; pipeline consolidation; dedupe (companies then contacts); property archive wave 1; subscription types per purpose; scoring feedback loop (reject reasons) | Definitions signed by marketing + sales; duplicates < 2% [heuristic]; reports agree with each other |
| Days 61–90: make it stick | Medium/Low, governance, reporting | Dashboards per audience; integration specs and app owners; naming convention applied to new assets; admin runbook; quarterly audit calendar; training refresh; backlog triaged into phase 2 | Governance board held once; adoption KPIs (7.3) baselined; decision log in place |

---

## 4. Implementation playbook

### 4.1 Six phases (practitioner consensus; HubSpot publishes no single methodology; typical total 4–12 weeks, Pedowitz 2025–26 [verify per project])

| Phase | Duration | Deliverables | Roles | Go / no-go to next phase |
|---|---|---|---|---|
| 1 Discovery and scoping | 1–2 weeks | Discovery notes, current/target process maps, success metrics, scope doc with exclusions, RACI, tier/seat recommendation | Consultant lead, sponsor, process owners (marketing, sales, service), IT/data | Scope signed; sponsor named; admin named; tiers confirmed or ordered; access granted (Super Admin or Partner seat, DNS owner identified) |
| 2 Design | 1–2 weeks | Solution design doc (data model, lifecycle/lead status, pipelines with exit criteria, automation map, integration design, naming conventions, governance), property dictionary v1, reporting plan | Consultant/architect, process owners, developer for integrations | Design walkthrough accepted by marketing + sales + service leads; open decisions logged; no "we'll decide in build" items on core model |
| 3 Build and configure | 2–6 weeks | Configured portal (sandbox if Enterprise, else production behind "off" switches), properties, pipelines, workflows (off), templates, sequences, dashboards, forms/consent, domain authentication | Consultant/admin, HubL developer for CMS/email templates, marketing ops | Build checklist 100%; workflow register complete; test contacts/deals exist; nothing sends email yet |
| 4 Migrate and integrate (parallel to build) | 2–6 weeks | Mapping doc, cleaned source extracts, sample load (≈500 records) validated, full load, integrations tested in sandbox/with test records, reconciliation report | Data lead, developer/iPaaS owner, source-system owner | Counts reconcile by object/stage/owner; associations correct on sample; sync errors queue empty; rollback path documented |
| 5 UAT | 1–2 weeks | Test scripts per persona (SDR, AE, CSM, marketer, admin), defect log, fixes, sign-off sheet | Process owners test; consultant fixes; sponsor signs | All critical defects closed; personas sign; training materials final; go-live checklist green (domains authenticated, consent on, workflows reviewed for enrollment scope) |
| 6 Launch and hypercare | 1 week launch + 30 days hypercare, then quarterly | Role-based training (45–60 min each, recorded), SOPs, go-live comms, freeze window + cutover, adoption dashboard, office hours, backlog, handover pack, first QBR | Everyone; champions per team; admin takes the wheel | Adoption KPIs trending (7.3); no open Red defects; handover accepted; governance cadence scheduled |

Migration load order (section 1.4 of research 05): users → companies → contacts → deals → tickets → custom objects → activities (notes, emails, calls, meetings) → associations via legacy ID properties kept on every object. Decide what not to migrate (e.g. deals closed > 3 years → archive). Rebuild automations and scoring natively; never copy Salesforce custom objects 1:1 [verify, SpotDev/SmartBug guidance]. Vendors for history (Import2, Trujay, Insycle) [verify fit].

Launch sequencing when the timeline is tight: core CRM + tracking + domain authentication first; integrations, automation and reporting in later sprints (Pedowitz [verify]).

### 4.2 Naming conventions (practitioner standard; HubSpot has no official rule)

| Asset | Pattern | Example |
|---|---|---|
| Custom property | Label `[Object] – [Business meaning]`; internal name snake_case with domain prefix | `mkt_lead_source_detail`, `sales_competitor`, `erp_customer_number` |
| Property group | By function | `Marketing – Attribution`, `Sales – Qualification`, `Integration – ERP` |
| Workflow | `[Area] \| [Object] \| [Purpose] \| [Trigger]` + version/date | `MKT \| Contact \| Nurture – Webinar follow-up \| Form: Webinar Q3 v2` |
| Segment (list) | `[ACT/STAT/SUPP] – [Audience] – [Purpose] – [Owner/Date]` | `ACT – DE – Newsletter opt-in – MKT`, `SUPP – Active sales cycle` |
| Marketing email | `[YYYY-MM] – [Campaign] – [Type] – [Audience] – [Lang]` | `2026-11 – Webinar X – Invite 1 – DACH – DE` |
| Campaign | `[YYYY] [Quarter] – [Theme] – [Region]` | `2026 Q4 – Product launch – DACH` |
| Report / dashboard | `[Audience] – [Topic] – [Period]` | `Exec – Pipeline health – Weekly` |
| Sequence | `[Team] – [Persona] – [Use case] – v#` | `SDR – CFO – Inbound demo no-show – v2` |
| Private App / integration | `[System] – [Direction] – [Purpose]` | `ERP BC – HS→ERP – Order creation` |

Rules: one folder tree per area; description field mandatory (purpose, owner, dependencies); quarterly archive review; property creation by admins only via request form; before renaming, list dependent workflows/lists/reports/integrations (BabelQuest, MediaJunction, Pedowitz guides).

### 4.3 The seven documentation templates

| # | Document | Contains |
|---|---|---|
| 1 | Solution design doc | Goals, scope/exclusions, data model diagram, object/property dictionary reference, lifecycle and lead status definitions with entry rules, pipelines with stage definitions/exit criteria/probabilities/required properties, automation inventory, integration map (direction, system of record per field), reporting plan, decisions and open items |
| 2 | Property dictionary (sheet) | Object, label, internal name, type, options, group, owner, source system, used by (lists/workflows/reports/integrations), required at stage, PII/GDPR class, retention |
| 3 | Workflow register | Name, object, trigger, goal, unenrollment, suppression, properties written, owner, last review, dependencies, status (on/off/archived) |
| 4 | Integration spec | Systems, direction, objects, field mapping + sync rule per field, unique keys, frequency, error handling and alerting, API budget, owner, runbook for failures |
| 5 | SLA / handoff agreement | MQL definition, routing time, acceptance window, touch attempts, reject reasons, SQL→Opportunity rules, sales→service handoff, who reports what monthly |
| 6 | Runbooks / SOPs | Per role "day in the life" (SDR, AE, CSM, marketer); admin runbook: user on/offboarding, seat management, property requests, quarterly audit, credit limits, renewal checklist, incident rule (subscribe to status.hubspot.com, no data or settings changes during an incident, check the status page before escalating to support) |
| 7 | Decision and change log | Date, decision, options considered, rationale, owner; change log of config changes with rollback note |

---

## 5. Decision frameworks

### 5.1 HubSpot vs Salesforce vs Microsoft Dynamics 365

| Criterion | HubSpot wins when | Salesforce wins when | Dynamics 365 wins when |
|---|---|---|---|
| Scope | Marketing + sales + service on one data model; speed to value; UX/adoption priority | Deep territory management, complex approvals/CPQ beyond Revenue Hub, heavy Apex customisation, large ISV estate | Microsoft estate (M365, Power Platform, Business Central/F&O) and ERP-centric sales; IT-led deployments |
| Team | Limited admin capacity (0.5–1 FTE admin) | Dedicated admin/dev team (> ~500 users) | Existing Power Platform skills |
| Regulated/complex | Acceptable with Enterprise (SSO, audit logs, Sensitive Data) | Industry clouds, very complex permission models | Dataverse security roles, on-tenant data |
| TCO note | Six & Flow 2026 5-year mid-market (80–150 users): ~£1.5m HubSpot vs ~£1.9m Salesforce (~21%); staffing 1.5–2 vs ~3 FTE; implementation ~£190k vs £395k; Avidly: 20–30% lower annual cost for 50–500 employees [vendor-leaning, verify] | — | No comparable public 2026 TCO found [verify] |
| Coexistence | Marketing on HubSpot + sales on Salesforce or Dynamics is common; native connectors exist (Salesforce: Pro/Ent, sync ~every 15 min + event triggers, KB 2026-08-31; Dynamics: Data-Sync-style app, all plans, custom field mappings need Data Hub, KB 2026-09-29) | | |

Rule: if the client's pain is adoption and fragmented marketing/sales data, HubSpot; if the pain is modelling an unusual sales organisation, Salesforce; if the pain is ERP-to-CRM continuity on Microsoft, Dynamics. Say which pain you heard.

### 5.2 Tier upgrade: symptoms that justify Pro → Enterprise (prices hubspot.com/pricing, Nov 2026, annual USD)

| Symptom | Enterprise feature that fixes it | Alternative before upgrading |
|---|---|---|
| Entities with own lifecycle (subscriptions, assets, projects) forced into deals/tickets | Custom objects (10 definitions, 1M records included) | Toggleable standard objects (Subscriptions, Services, Appointments, Projects…), association labels, HubDB for CMS-only data |
| Marketing asked to prove revenue influence, not just contact creation | Revenue/deal multi-touch attribution (MH Enterprise $3,600/mo) | Campaign-level pipeline reports from deals associated to campaigns; first-touch contact attribution (Pro) |
| Permission model needs regional/team hierarchies, field-level permissions, SSO | Hierarchical teams, field-level permissions, SSO, audit logs | Permission sets + views; accept flat teams |
| No safe place to test; every change hits production | Standard sandbox (1 included; +$750/mo each) | Test records, "Test action", workflows off, small imports |
| > 300 workflows / 100 pipelines / 100 custom reports / 1,200 segments | Enterprise limits (1,000 / 350 / 500 / 2,000) | Archive, consolidate, Workflows Limit Increase $200/mo per +100 |
| Multi-brand consent and sending identities | Brands add-on (MH Enterprise + $1,000/brand/mo) | "Brand" property + separate subscription types and sending domains |
| Scoring that marketing cannot maintain by hand | AI-built scores (MH Enterprise; ≥ 25 converted + 25 non-converted contacts) | Manual fit + engagement scores (Pro) with monthly recalibration |
| Cross-object reporting beyond the report builder | Datasets/Data Studio (Data Hub Enterprise; credits for some uses) | Calculated properties, warehouse/BI export |
| Workflow enrollment into sequences, deal approvals, advanced forecasting | Sales Hub Enterprise ($150/seat/mo) | Manual sequence enrollment from tasks; forecast tool (Pro) |

Say the price delta per year including seats, then the cost of the workaround (consultant hours + maintenance). Upgrade when the workaround costs more than the delta or blocks revenue; otherwise right-size first (section 6.1 of research 05).

### 5.3 Build vs buy for integrations

| Option | Use when | Cost shape | Watch-outs |
|---|---|---|---|
| Native marketplace app / Data Sync by HubSpot | Mainstream tool, standard objects, 1:1 field mapping, no transformation; custom field mappings need Data Hub Starter+ | Licence only; low effort (S) | Vendor mapping limits; check direction and dedupe keys; activity sync gated |
| iPaaS (Make, Zapier, n8n, Workato, Tray) | Light to moderate logic, several apps, non-developer owner, < ~50k ops/month [heuristic] | Per-ops pricing; effort S–M | Silent failures, token expiries, no versioning, cost at volume; name an owner and an error alert |
| Custom (Private App + API, webhooks, serverless, Data Hub custom code actions) | Custom objects, ERP/financial objects, complex transforms, high volume, SOAP/firewalled/no public API, compliance | Developer days + maintenance; effort M–L | Needs engineering ownership; date-based API versioning (2026, 18-month support windows) [verify cadence]; rate limits (Pro 625k/650k/day [verify], Ent 1M; +1M/day packs $500/mo) |

SpotDev rule [verify]: any single "build" trigger (custom objects, ERP objects, no public API) tips the decision to custom; most mid-market stacks are hybrid. One-time migration and ongoing sync are separate scopes with separate estimates.

### 5.4 Custom object decision tree (KB create-custom-objects, 2026-10-07: Enterprise only)

1. One value per record → **property**.
2. Several values, no own lifecycle → **multi-checkbox property** or **association label**.
3. Many instances per record with own status/lifecycle, reporting and associations (subscriptions, assets, locations, projects) → first check a **toggleable standard object** (Leads, Invoices, Subscriptions, Services, Appointments, Courses, Listings, Orders, Carts, Projects; activated by Super Admin), then **custom object**.
4. Needed only on CMS pages, not in CRM reporting → **HubDB**.
5. Would mirror contacts/companies ("Student", "Partner") → **no**: use a type property. Do not replace activities with objects.
Custom objects add cost to reporting, automation, integrations and mobile; limit 10 definitions/1M records, +$500/mo per extra pack (catalog Nov 2026).

### 5.5 Workflow vs sequence vs programmable automation

| Need | Tool | Gate |
|---|---|---|
| A human should reply; stop on reply/meeting | Sequence (sender = rep's inbox; business-day delays; 500/1,000 sends per user/day) | Sales/Service Pro+ seat |
| The system acts on data: property/stage/date triggers, branches, marketing emails, tasks, rotation, webhooks (send) | Standard workflow | Pro+ (Starter: 50 restricted) |
| Loops, lookups across objects, external API calls, complex math, webhook triggers, scheduled triggers | Programmable automation (custom code actions, webhook triggers 10/100) | Data Hub Pro/Ent |
| Summarise/classify/draft inside automation | AI actions / Agent Hub agents | Credits; validate outputs before writing critical properties |
| Automate hand-raiser outreach | Workflow → enroll in sequence | Sales Hub Enterprise |

Keep custom code small, log outputs to properties, version it in git.

### 5.6 Partner agency vs freelancer vs in-house admin

| Choose | When | Risk to name |
|---|---|---|
| Partner agency | Multi-hub implementation with design, copy, CMS and integrations; need bench depth and continuity; want partner-led onboarding credit; > 1 project in parallel | Day-rate premium; junior staffing; lock-in via undocumented builds; insist on documentation templates (4.3) |
| Freelancer / boutique | One clear scope (audit, data model, scoring, migration, HubL theme, ERP sync); senior hands-on needed; budget-conscious; in-house admin exists to take over | Single point of failure; availability; needs a defined handover |
| In-house admin | Ongoing operations, governance, small changes, training; always needed after go-live regardless of the above | Admins rarely have architecture or integration experience; pair with a consultant for the first design and quarterly reviews |
| Developer (in-house or contracted) | Custom integrations, UI extensions, CMS themes, serverless; anything on the API | Scope and maintain API version upkeep; hand over to someone who can run it |

Rule: the client always needs one named in-house owner (≥ 0.5 FTE for Pro, ≥ 1 FTE for Enterprise multi-hub [heuristic]); external help scales the build, not the ownership.

### 5.7 HubSpot professional onboarding vs partner onboarding

HubSpot requires onboarding on Marketing Pro/Ent ($3,000/$7,000) and Sales/Service Pro/Ent ($1,500/$3,500) (pricing pages Nov 2026); a Solutions Partner can deliver onboarding instead and HubSpot waives its fee [heuristic/common practice; verify on the order form].

| Choose HubSpot onboarding when | Choose partner onboarding when |
|---|---|
| Simple single-hub setup, in-house admin with time, budget tight, no integrations or migration | Migration, integrations, custom data model, multi-hub, GDPR/DACH specifics, CMS work, or anyone must "do it for us" rather than "show us" |
| You want guided self-implementation (calls + checklists) | You want delivered configuration with documentation and training, and a single accountable party |

Negotiate: partner-led onboarding replaces the fee; fold the fee into the partner scope.

---

## 6. Effort and pricing guidance

All ranges are **[heuristic]** consultant estimates for a competent senior; add 15–25% for testing/UAT and 10% PM; quote ranges and list exclusions (copywriting, design, DNS changes, legal review, licences).

### 6.1 T-shirt sizes (consultant hours; 1 day = 8 h)

| Deliverable | S | M | L | Assumptions |
|---|---|---|---|---|
| Portal audit and report | 8–12 h (Starter/Pro, 1 hub) | 20–30 h (Pro, 2 hubs) | 40–60 h (Enterprise, 3+ hubs, integrations) | Exports provided; interviews ≤ 3 |
| Data model: lifecycle + lead status + leads object, pipelines | 8–12 h | 20–30 h | 40–60 h (multi-brand, custom objects) | Workshop incl.; approvals/quotes = L |
| Lead scoring (fit + engagement) incl. workshop | 8–12 h | 16–24 h | 30+ h (AI scores, company scores, feedback reports) | Closed-won analysis data available |
| Migration, small (< 20k records, 3 objects, no activities) | 16–30 h | | | Clean source; import tool |
| Migration, medium (20k–200k records, 4–6 objects, basic activities) | | 40–80 h | | Legacy IDs kept; sample load first |
| Migration, large (> 200k records, history, attachments, custom objects, Salesforce) | | | 120–200 h (+ vendor tooling) | 6–8 weeks + 30-day hypercare |
| ERP integration, simple (one-way, standard objects, native/Data Sync or iPaaS) | 16–30 h | | | e.g. customer/invoice status to companies |
| ERP integration, medium (two-way companies/contacts/deals→orders, iPaaS or small custom) | | 40–80 h | | Mapping spec signed; test system available |
| ERP integration, complex (custom app, line items/products, pricing, error handling, SAP/BC/proALPHA) | | | 120–250 h developer + 20–40 h consultant | Middleware or serverless; monitoring; API budget |
| Salesforce sync setup (native connector) | 16–24 h | 40–60 h | 80–120 h (custom objects, complex ownership) | Inclusion segment, field rules, sandbox test |
| Nurture program (3–5 workflows, 10–15 emails) | 16–24 h (templates exist) | 40–60 h | 80+ h (copy, design, multilingual) | Copy excluded unless stated |
| Email domain authentication + deliverability baseline | 2–4 h (+ DNS owner) | 6–10 h (multi-domain, DMARC rollout) | 20 h (dedicated IP, ESP migration) | DNS access same week |
| Reporting suite (4 dashboards per audience) | 8–12 h | 20–30 h | 40–60 h (datasets, attribution, warehouse) | Data model clean |
| Help desk + SLAs + KB + surveys | 12–20 h | 30–50 h | 60–100 h (Customer Agent, skills routing, multi-brand) | KB content provided |
| HubL theme (new, from design) | 40–60 h (landing/blog/5 templates) | 80–140 h (full site theme, 10–15 modules) | 160–300 h (multilingual, memberships, HubDB apps, serverless) | Design delivered; content migration excluded |
| HubL module or programmable email (single) | 3–6 h | 8–16 h (HubDB-driven, fields.json complex) | 20–40 h (CMS React / UI extension) | Spec clear |
| Training (per role session) | 2 h prep + 1 h delivery | | | Recorded; materials from runbooks |

### 6.2 DACH day-rate ranges [heuristic, market observation 2025–2026; verify locally]

| Profile | Day rate (EUR, net) |
|---|---|
| Freelance HubSpot admin / junior consultant | 600–900 |
| Freelance senior consultant / architect | 900–1,400 |
| Freelance HubL/CMS or integration developer | 700–1,200 |
| Partner agency (blended) | 1,000–1,600; senior/strategy 1,400–2,000 |
| HubSpot onboarding (reference) | $1,500–$7,000 one-time per hub/tier (pricing pages Nov 2026) |

Pricing models: fixed price for audits and well-scoped designs; time and materials with a cap for migrations/integrations; retainer (4–10 days/month) for hypercare and governance. State what is excluded and what changes the price (record volume, number of source systems, Enterprise gates).

---

## 7. Change management and adoption

### 7.1 ADKAR-style plan [heuristic framework application]

| Stage | What to do in a HubSpot project | Artefact |
|---|---|---|
| Awareness | Sponsor explains why (one page: the numbers that must move, what stops today — e.g. spreadsheets) at kickoff and go-live | Kickoff deck, go-live mail from sponsor |
| Desire | Tie quota/bonus or team goals to CRM hygiene; remove double entry (integrations, logging); show "what's in it for me" per role | Incentive note; "day in the life" demo |
| Knowledge | Role-based training (45–60 min, recorded), SOPs, in-app help (playbooks, snippets, task queues) | Training recordings, runbooks |
| Ability | Office hours 4 weeks, champions per team, sandbox/test records, quick-reference cards | Office-hour log, champion list |
| Reinforcement | Run every pipeline/marketing review from HubSpot dashboards; adoption KPIs reported monthly; backlog triaged weekly; recognise top adopters | Adoption dashboard, governance minutes |

Kotter-style sponsor communication (urgency, coalition, short-term wins) for the executive layer [heuristic].

### 7.2 Training formats

| Format | For | Notes |
|---|---|---|
| Role-based live session (45–60 min, recorded) | SDR, AE, CSM, marketer, admin | Flows, not feature tours; one test record per attendee |
| Admin deep-dive (2 × 2 h) | Named admin | Properties, workflows, imports, permissions, seats, credits, quarterly audit |
| Office hours (weekly, 4 weeks) | Everyone | Capture questions into FAQ/runbook |
| Micro-videos (2–5 min) | Reps | Logging, sequences, meetings, forecast update |
| HubSpot Academy certifications | Admin, marketing ops | Free; assign as onboarding milestone |

### 7.3 Adoption KPIs (build as HubSpot reports)

% deals with next activity scheduled · % deals with close date in the future and amount set · % contacts with owner · % MQLs touched within SLA · % emails/calls logged (connected inbox + calling) · login frequency per seat · sequence enrollments and reply rate per rep · forecast submissions on time · required-property completeness per stage · marketing: % assets tagged to campaigns, % forms with consent block · data: duplicates trend, formatting issues trend.

### 7.4 Governance cadence

| Cadence | Forum | Agenda |
|---|---|---|
| Weekly (first 4–8 weeks) | Hypercare stand-up | Defects, questions, backlog triage |
| Monthly | Governance board (RevOps lead, marketing ops, sales ops, service, IT) | Property/workflow requests, naming audit, integration health, credits usage, adoption KPIs |
| Quarterly | QBR with sponsor | Outcome metrics vs goal, portal audit light (health check, Property Insights, seat review), roadmap, renewal prep |
| Annually | Renewal review | Seats, marketing contacts, add-ons, tier fit (5.2) |

### 7.5 What to hand over at the end

Solution design doc (final), property dictionary, workflow register, integration specs with runbooks, SLA/handoff agreement, role runbooks + admin runbook, decision/change log, training recordings, adoption dashboard, open backlog with priorities, access inventory (Private Apps, API keys, DNS, connected apps with owners), credit limits and alerts set, and the date of the next audit.

---

## 8. Stakeholder arguments (three sentences each)

**Lifecycle redesign**
- CMO: Our funnel reports count 14 stages nobody defines the same way, so we cannot prove which campaigns create MQLs. A documented 8-stage model with automated entry rules makes every funnel and attribution report trustworthy within a quarter. The cost is one workshop and a cleanup workflow; the risk of not doing it is arguing about numbers every board meeting.
- CRO: Sales sub-steps belong in Lead status and deal stages, not in lifecycle, so reps stop fighting a field that only moves forward. Clear MQL/SQL definitions plus an SLA give you a defensible acceptance rate and faster first touch. You keep your pipeline; we only remove the ambiguity that hides stalled leads.
- CFO: Lifecycle is the spine of pipeline forecasting and marketing ROI; today it is unreliable, so both numbers are. The redesign is a small fixed-price piece of work with no licence change. It reduces the cost of every report and audit after it.
- CTO: Lifecycle changes touch integrations (Salesforce/ERP sync of stage fields) and workflows, so we do it with a register of dependencies and a controlled backwards-move workflow. No API work is needed, but sync rules must be re-verified. The change is reversible because we log the old value in an audit property.

**Seat model (Core / Sales / Service / View-Only)**
- CMO: Marketing works on Core seats; nobody on the team needs a Sales seat unless they run sequences. Execs and finance read dashboards on free View-Only seats. That frees budget for marketing contacts, where your cost actually scales.
- CRO: Sales seats (Pro $90–100, Enterprise $150 per seat per month, Nov 2026) go only to people who sell with sequences, forecasting and playbooks; managers who review can use Core or View-Only. Unassigned paid seats are billed and cannot be reduced before renewal, so we size seats to named users. A seat review before each renewal is part of governance.
- CFO: Seat spend is the controllable line; unassigned seats are pure waste and can be swapped for credits at renewal. View-Only is free and unlimited, which covers every reader. We model seats by named role, not headcount.
- CTO: Seats also define permissions and API/AI access (View-Only cannot use credits); partner and developer seats are free. SSO and field-level permissions require Enterprise, so the seat model and the tier decision are linked. We document the role-to-seat map in the admin runbook.

**Enterprise upgrade**
- CMO: Enterprise unlocks revenue attribution, AI-built scores, Brands and adaptive testing; if you must prove revenue influence or run several brands with separate consent, Pro cannot do it. If you only need first-touch attribution and manual scoring, stay on Pro and spend the delta on content. I will show both numbers side by side.
- CRO: Enterprise adds custom objects, hierarchical teams, deal approvals, workflow-to-sequence enrollment and advanced forecasting. The trigger is structural: territories with hierarchy, approvals, or entities that do not fit deals. Without those symptoms the upgrade buys little for sales.
- CFO: The question is whether the workaround (consultant hours plus maintenance plus lost reporting) costs more than the annual delta including per-seat increases. I will quantify both and recommend only if the delta pays back inside the contract term. Sandboxes and audit logs also reduce risk cost, which belongs in the comparison.
- CTO: Enterprise gives us a sandbox, SSO, audit logs, custom objects and higher API/workflow limits; it is the tier for a governed platform. If we are building integrations against custom objects, Pro is a dead end. Otherwise we can defer and revisit at renewal with usage data.

**Custom integration (vs native/iPaaS)**
- CMO: A native connector or iPaaS gets you the standard fields fast; custom only when the data (ERP orders, pricing, custom objects) has no native path. Either way marketing gets the same clean fields; the difference is maintenance owner and cost. We scope one-time migration separately from ongoing sync.
- CRO: Reps need ERP status and order history on the record without re-keying; that is the business case. Custom gives exact mapping and error handling; iPaaS is cheaper but fails silently without an owner. We choose by the complexity of the objects, not by preference.
- CFO: Native: licence only. iPaaS: per-operation fees plus a few consultant days. Custom: developer days plus a maintenance budget (API versioning changes every six months). I will give you the three-year cost of each, not just the build.
- CTO: Custom means a Private App with minimal scopes, idempotent writes on unique keys, rate-limit awareness (daily limits by tier), monitoring and an owner in your team. iPaaS is acceptable under ~50k ops/month with alerts. Whichever we pick, the integration spec and runbook are deliverables.

**Data cleanup before migration**
- CMO: Migrating duplicates and free-text fields moves your reporting problems into a new tool and makes the first campaign look worse than the last. Cleaning at source (dedupe, picklists, consent evidence) is the only point where it is cheap. Attribution and scoring are only as good as the data they start from.
- CRO: Reps judge the new CRM on day one by whether their accounts and contacts are right. Dedupe and owner mapping before load means no "my data is missing" revolt. Deals closed years ago go to an archive, not the pipeline.
- CFO: Cleanup is 20–40% of migration effort and prevents paying marketing-contact tiers for dead records. It also prevents re-migration, which costs more than the original. The reconciliation report is your acceptance evidence.
- CTO: Clean source data makes mapping deterministic: unique keys, legacy IDs on every object, associations rebuilt from IDs. Merges in HubSpot are irreversible, so we dedupe before import and sample-load 500 records first. Source automations are switched off during export to avoid drift.

---

## 9. Red flags and anti-patterns (with the consultant's response)

| # | Red flag / anti-pattern | Symptom | Consultant's response |
|---|---|---|---|
| 1 | No named in-house owner | "The agency runs it" | Make a named admin a go/no-go for phase 1; scope handover and runbook explicitly |
| 2 | Lifecycle stages used as sales steps (> 9 stages) | Funnel reports unreadable; backwards moves blocked | Return to ≤ 8–9; Lead status / lead pipeline / deal stages; controlled backwards workflow |
| 3 | Scoring without a feedback loop | MQLs ignored; "MQL" meaningless | Reject reasons, monthly recalibration, score-band conversion report, decay |
| 4 | Workflows without goals, suppression or unenrollment | Nurture emails during active sales cycle; duplicate sends | Goals + suppression segments (active cycle, customers, competitors) + unenrollment triggers |
| 5 | Several workflows writing the same property | Flapping values, loops | One owner workflow per property; register and descriptions |
| 6 | Property sprawl and duplicates of defaults | Reports disagree; imports break | Governance, Property Insights, health check, archive waves, validation rules |
| 7 | Pipelines per rep/region; missing Won/Lost | Fragmented, wrong sales analytics | One pipeline per process; views per team; closed stages and probabilities |
| 8 | Marketing-contact bloat | Overpaying tier for unengaged contacts | Non-marketing automation, cap, re-engagement then suppress |
| 9 | Unauthenticated sending domain, no DMARC | Bounces/blocks at Gmail/Yahoo | DKIM + SPF + DMARC p=none → quarantine → reject over weeks; Email Health monitoring |
| 10 | Marketing email without legal basis / DOI evidence (EU) | Compliance exposure; cannot prove consent | GDPR settings on, legal basis backfill, DOI, consent text/timestamp/source properties; legal review |
| 11 | Salesforce/ERP "two-way everything" | Overwrites, loops, API exhaustion | Field-level rules, inclusion segment, system-of-record doc, one owner system |
| 12 | Custom objects mirroring contacts/companies | Reporting and automation pain, Enterprise cost | Type property + association labels; decision tree 5.4 |
| 13 | Shadow spreadsheets for pipeline/marketing reviews | Low adoption, double entry | Build the review dashboard, required stage properties, run the meeting from HubSpot |
| 14 | "Copy our old CRM 1:1" | Migrating technical debt and Salesforce objects into HubSpot | Redesign to HubSpot's model; migrate data, rebuild automation natively; archive old deals |
| 15 | Scope with no exclusions or success metric | Endless change requests, no acceptance | Scope doc with exclusions, metrics, UAT sign-off, change log |
| 16 | Changing production with no test path | Mass email accidents, overwritten properties | Test contacts, "Test action", workflows off until UAT, sandbox (Enterprise), small import first |
| 17 | AI agents/credits switched on without limits | Surprise credit overage | Feature-level and account credit limits, alerts (75/85/90%), measure deflection before scaling |
| 18 | Over-broad Private App scopes and unowned connected apps | Security and audit findings | Scope minimisation, app owner register, quarterly review, audit logs (Enterprise) |
| 19 | Beta features on the critical path (Marketing Studio, Data Studio, Work) | Scope slips when behaviour changes | Use for pilots only; document fallback (e.g. workflows) for go-live; Journeys sunset 2026-11-30 (KB 2026-10-02) |
| 20 | Attribution model chosen by the team it flatters | Marketing and sales report different truths | Two models side by side (first touch + Empirical/W-shaped/full path per portal); check the portal dropdown (KB 2026-08-18 vs 2026-06-21 differ) |

---

## 10. Sources

HubSpot KB (dates = "updated" stamp seen 2026-11-02): data model health check (2026-08-21) https://knowledge.hubspot.com/data-management/use-the-data-model-health-check · data quality overview https://knowledge.hubspot.com/data-management/data-quality-command-center · duplicates (2026-10-23) https://knowledge.hubspot.com/records/manage-duplicate-records · lifecycle stages (2026-07-17) https://knowledge.hubspot.com/records/use-lifecycle-stages · lifecycle sync https://knowledge.hubspot.com/object-settings/manage-how-lifecycle-stages-sync-between-objects · lead pipeline automation https://knowledge.hubspot.com/object-settings/set-up-lead-pipeline-automation · pipelines https://knowledge.hubspot.com/object-settings/set-up-and-customize-pipelines · seats (2026-10-15) https://knowledge.hubspot.com/account-management/manage-seats · marketing contacts (2026-09-14) https://knowledge.hubspot.com/records/marketing-contacts · credits (2026-09-16) https://knowledge.hubspot.com/account-management/understand-hubspot-credits-and-billing · sending domain (2026-09-22) https://knowledge.hubspot.com/domains-and-urls/connect-your-email-sending-domain · deliverability (2026-10-05) https://knowledge.hubspot.com/marketing-email/email-deliverability-best-practices · double opt-in (2026-08-27) https://knowledge.hubspot.com/marketing-email/set-up-double-opt-in-for-emails · GDPR settings (2026-09-11) https://knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account · data hosting FAQ (2026-07-24) https://knowledge.hubspot.com/account-security/hubspot-cloud-infrastructure-and-data-hosting-frequently-asked-questions · custom objects (2026-10-07) https://knowledge.hubspot.com/object-settings/create-custom-objects · scoring (2026-09-02) https://knowledge.hubspot.com/scoring/understand-the-lead-scoring-tool · AI scores (2026-08-14) https://knowledge.hubspot.com/scoring/build-lead-scores-with-ai · attribution (2026-06-21) https://knowledge.hubspot.com/reports/understand-attribution-reporting · attribution reports (2026-08-18) https://knowledge.hubspot.com/reports/create-attribution-reports · sequences (2026-08-17) https://knowledge.hubspot.com/sequences/create-and-edit-sequences · workflow goals https://knowledge.hubspot.com/workflows/use-goals-in-contact-based-workflows · workflows FAQ (2026-08-03) https://knowledge.hubspot.com/workflows/workflows-faq · journeys sunset (2026-10-02) https://knowledge.hubspot.com/workflows/use-journeys · Salesforce plan (2026-10-16) https://knowledge.hubspot.com/integrations/plan-your-hubspot-salesforce-implementation · Salesforce sync triggers (2026-08-31) https://knowledge.hubspot.com/salesforce/salesforce-integration-sync-triggers · Dynamics 365 (2026-09-29) https://knowledge.hubspot.com/integrations/connect-hubspot-and-microsoft-dynamics-365 · sandboxes (2026-07-27) https://knowledge.hubspot.com/account-management/set-up-a-hubspot-standard-sandbox-account · Brands (2026-10-05) https://knowledge.hubspot.com/account-settings/manage-brands-with-business-unit · audit logs (2026-04-23) https://knowledge.hubspot.com/account-security/view-and-export-account-activity-history

Pricing and catalog (seen 2026-11-02): https://www.hubspot.com/pricing/marketing · /pricing/sales · /pricing/service · /pricing/data · /pricing/content · /pricing/revenue · Product & Services catalog https://legal.hubspot.com/hubspot-product-and-services-catalog (seats, limits, add-ons) · EUR prices: HubSpot DE blog (Stand 2025) https://blog.hubspot.de/marketing/hubspot-marketing-hub-pricing [verify for 2026]

Developer: versioning https://developers.hubspot.com/docs/developer-tooling/platform/versioning · legacy CTA sunset https://developers.hubspot.com/changelog/update-for-legacy-cta-editor-sunset

Secondary / practitioner (all [verify]): Pedowitz implementation duration https://www.pedowitzgroup.com/how-long-does-a-typical-hubspot-implementation-take · Pedowitz SF→HubSpot 47 steps https://pedowitzgroup.com/blog/salesforce-to-hubspot-migration-checklist-47-steps-before-you-go-live · Vantage Point adoption roadmap https://vantagepoint.io/blog/hs/building-your-hubspot-adoption-roadmap-a-phased-approach-to-crm-success · Six & Flow TCO 2026 https://www.sixandflow.com/hubspot-vs-salesforce-tco-report-2026 · Avidly pricing https://www.avidlyagency.com/blog/hubspot-vs.-salesforce-pricing-the-real-cost-for-mid-market-companies · SpotDev integration methods https://www.spotdev.co.uk/blog/hubspot-integration-methods-native-datasync-ipaas-custom · Axon Garside audit https://www.axongarside.com/blog/hubspot-audit · INSIDEA audit checklist https://insidea.com/blog/hubspot/hubspot-crm-audit-checklist/ · BabelQuest property sprawl https://www.babelquest.co.uk/en/hubspot-hacks/the-hidden-cost-of-property-sprawl-how-to-safely-clean-up-your-hubspot-portal · MediaJunction naming https://www.mediajunction.com/blog/how-to-establish-naming-conventions-and-folder-systems-in-hubspot · Pedowitz list naming https://www.pedowitzgroup.com/how-does-inconsistent-list-naming-cause-confusion · HubSpot blog workflow mistakes https://blog.hubspot.com/customers/5-biggest-workflow-mistakes-how-to-avoid-them · Lexware DOI (DACH legal frame) https://www.lexware.de/wissen/marketing-vertrieb/double-opt-in-verfahren/

Effort tables and day rates: consultant heuristics (040data), not HubSpot data.
