# HubSpot Hubs, Tiers, Seats, Credits and Limits

As of 2026-11-02. Verify prices and limits on hubspot.com/pricing and knowledge.hubspot.com before contract decisions.

Provenance tags: `(catalog, 2026-11)` = legal.hubspot.com product & services catalog, read 2026-11-02; `(pricing page, 2026-11)` = hubspot.com/pricing/*; `(KB, YYYY-MM)` = knowledge.hubspot.com article, last updated month; `(dev docs/changelog, 2026-11)` = developers.hubspot.com; `(secondary)` = partner blog or trade press, treat as unverified. USD list prices, monthly billing unless "annual" is stated; prices exclude tax. EUR figures are from HubSpot's German blog (Oct 2025) and must be re-quoted.

## Contents

[Naming map](#naming-map-2025-2026) · [Smart CRM](#smart-crm-and-free-tools) · [Marketing Hub](#marketing-hub) · [Sales Hub](#sales-hub) · [Service Hub](#service-hub) · [Content Hub](#content-hub) · [Data Hub](#data-hub) · [Revenue Hub](#revenue-hub) · [Agent Hub and Breeze](#agent-hub-and-breeze) · [AEO](#hubspot-aeo) · [HubSpot Work](#hubspot-work) · [Bundles](#customer-platform-bundles)
[Seats and pricing logic](#seats-and-pricing-logic) · [Credits and AI pricing](#hubspot-credits-and-ai-pricing) · [Add-ons](#add-ons) · [Platform limits](#platform-limits-by-tier) · [Hosting and compliance](#hosting-data-residency-compliance) · [Consultant notes](#consultant-notes) · [Open items](#open-and-unverified-items) · [Sources](#sources)

## Naming map 2025–2026

Use the current name; recognise the old one when the user says it. Property internal names and some UI labels still carry old names.

| Old name | Current name | When | Note / source |
|---|---|---|---|
| Operations Hub | **Data Hub** | INBOUND Sept 2025 (beta), GA pricing 2026 | Data Studio, Data Quality, Data Agent added (pricing page, 2026-11; cmswire secondary) |
| Commerce Hub | **Revenue Hub** | ~June 16, 2026 [verify date] | CPQ + billing + payments; new Revenue Seat (catalog, 2026-11; lyntonweb/webdew secondary for date) |
| Breeze Agents | **Agent Hub** | July 23, 2026 public beta [verify date] | Central place to activate/monitor agents (KB, 2026-10; cmswire secondary for date) |
| Breeze Studio | **Agent Builder** | July 2026 | No-code custom agents inside Agent Hub (KB, 2026-10) |
| Breeze Copilot | **Breeze Assistant** | INBOUND 2025 (secondary); rebuilt Fall 2026 | Delegates work to agents since Sept 2026 (Fall 2026 Spotlight) |
| Breeze Intelligence (separate SKU) | Enrichment features inside **Smart CRM**, paid with HubSpot Credits | retired by 2026 | Old $30–45/mo credit packs no longer sold (catalog, 2026-11) |
| Breeze Intelligence credits | **HubSpot Credits** | June 2, 2025 | Single AI currency across hubs (ir.hubspot.com, 2025-06) |
| Business Units | **Brands** (add-on) | 2025–2026 | Property names still say "business unit" (KB, 2026-10) |
| Lists | **Segments** | ~Sept 2025 (secondary) | UI shows "Segments (Lists)"; functionality unchanged; APIs still say lists (KB segments/*) |
| CMS Hub | **Content Hub** | 2024 | — |
| INBOUND (conference) | **UNBOUND** | Sept 16–18, 2026 | Fall 2026 Spotlight published around it |
| Journeys (beta tool) | **Marketing Studio** campaign automation | Journeys sunset 2026-11-30 | (KB, 2026-10) |
| Datasets (Reports) | **Data Studio** datasets (Data Hub) | 2025–2026 | Legacy KB page still exists (research 02 §3.10) |
| Private Apps (legacy, Settings → Integrations) | **Projects-based apps** + **Service Keys** | creation disabled Aug–Oct 2026; unsupported Sept 2027 | (dev changelog, 2026-11) |
| v1–v4 semantic API versions | **Date-based versions** `/2026-03/`, `/2026-09/` | since Mar 30, 2026 | v4 support ends Mar 30, 2027 (dev docs, 2026-11) |
| Legacy "HubSpot Score" properties | **Lead scoring tool** (Engagement / Fit / Combined) | legacy scores froze Aug 31, 2025 | (KB, 2026-09) |
| Attribution U/W/J/Inverse-J models | **Empirical** model in report builder (one KB page) | 2026 | Two KB pages disagree; the portal UI is the truth [verify] (research 05) |

Non-existent names to push back on: "HubSQL", "Workflow webhooks v4", "Breeze Salesforce connector" — none found in HubSpot documentation (research 02 §7).

## Smart CRM and free tools

What it is for: the shared object model (contacts, companies, deals, tickets, activities and more) every hub sits on; free CRM tools for small teams; the base for a standalone seat-only purchase.

- Free: unlimited users on free tools, 1,000 contacts (catalog, 2026-11), 10 dashboards, 50 active / 1,000 static segments [free vs Starter split not fully verified], Breeze Assistant on every plan incl. Free (secondary). Free users cannot use HubSpot Credits.
- Starter: from $20/Core Seat/mo ($15 annual; promo "from $7") (catalog + pricing page, 2026-11).
- Professional: from $50/Core Seat/mo. Enterprise: from $75/Core Seat/mo (catalog, 2026-11).
- Enrichment ("Enrichment Features", Smart properties, intent) is listed under Smart CRM and billed in credits (catalog, 2026-11). Whether standard record enrichment costs credits is [unverified]; intent = 10 credits/company/month per rate sheet.
- Enterprise of any hub unlocks: custom objects (10 definitions, 1M records), 1 standard sandbox, Audit Logs categories beyond login/security, Sensitive Data (opt-in), multi-account Unify (up to 30 accounts, same region) (catalog + KB, 2026-11).
- Agent Hub and HubSpot Work need Smart CRM **Professional+** when Smart CRM is the only purchase (Starter+ suffices for Marketing/Sales/Service/Data/Content Hub) (KB, 2026-10).
- Fall 2026: self-updating Smart CRM (auto-captures calls/emails/meetings), Context Home with context completeness score (Fall 2026 Spotlight).

You need Pro when: lead scoring, custom reports, calculated properties, association labels, forecasting, help desk — i.e. almost any real automation. You need Enterprise when: custom objects, sandbox, team hierarchy, field-level permissions, SSO, sensitive data, audit logs via API.

## Marketing Hub

What it is for: marketing contacts, email, forms, ads, landing pages, campaigns, attribution, lead scoring, Marketing Studio, AEO.

| Tier | List price USD (catalog/pricing page, 2026-11) | EUR (Oct 2025 DE blog, verify) | Included | Onboarding (required) |
|---|---|---|---|---|
| Starter | from $20/Core Seat/mo ($15 annual; promo from $7) | 9 €/seat annual, 15 € monthly | 1,000 marketing contacts, 500 credits | none |
| Professional | **$890/mo** monthly, **$800/mo** annual | 792 €/mo annual (880 € monthly) | 3 Core Seats (+$50 monthly / $45 annual each; +45 €), 2,000 marketing contacts, 3,000 credits | **$3,000** (2,930 €) |
| Enterprise | **$3,600/mo** annual | 3,530 €/mo | 5 Core Seats (+$75 each; +75 €), 10,000 marketing contacts, 5,000 credits | **$7,000** (6,830 €) |

Consultant-relevant gates (catalog + KB, 2026-11):
- Starter: simple email/forms/ads (3 connected ad accounts, 2 audiences, 5 conversion events), 50 "limited" workflows, 5× contacts email sends/month, 1,000 static / 50 active segments.
- Professional: full workflows (300), contact lead scoring (5 scores) and company scores, campaigns (5,000), contact-create attribution, A/B testing, custom report builder (100 reports), SMS via add-on, transactional email and Dedicated IP eligibility, Salesforce connector, HubSpot AEO included, 10× contact-tier sends/month, 5 ad audiences, 50 conversion events.
- Enterprise: 1,000 workflows, 50 scores incl. AI-built scores (needs ≥25 converted + 25 non-converted contacts), multi-touch revenue attribution (10k interactions/contact), customer journey analytics, campaigns 10,000, Brands add-on eligibility, 15 ad audiences, 100 conversion events, 20× sends/month, custom objects, sandbox.
- Ads networks now include Google, Meta, Microsoft Advertising, TikTok, Reddit, LinkedIn and **ChatGPT Ads** (Fall 2026 Spotlight).
- Journeys sunset 2026-11-30 → Marketing Studio campaign automation (KB, 2026-10).

You need Pro when: any lead scoring, multi-step nurture, attribution, custom reports, A/B tests, Salesforce sync. You need Enterprise when: revenue attribution, journey analytics, AI scoring, several brands/sending identities, >300 workflows, custom objects.

Sources: https://www.hubspot.com/pricing/marketing; https://legal.hubspot.com/hubspot-product-and-services-catalog/products; https://blog.hubspot.de/marketing/hubspot-marketing-hub-pricing (EUR, secondary).

## Sales Hub

What it is for: pipelines, sequences, meetings, calling, playbooks, forecasting, Leads object, prospecting workspace, Prospecting Agent, Deal Progression.

| Tier | List price USD (catalog/pricing page, 2026-11) | EUR (secondary, verify) | Included | Onboarding (required) |
|---|---|---|---|---|
| Starter | from $20/Core Seat/mo ($15 annual; promo from $7) | [not verified] | 500 credits | none |
| Professional | **$100/Sales Seat/mo** monthly, $90 annual | 90 €/seat annual, 100 € monthly (hublead/chatarmin) | 1 Sales Seat, 3,000 credits | **$1,500** (1,470 €, secondary) |
| Enterprise | **$150/Sales Seat/mo** annual | [not verified] | 1 Sales Seat, 5,000 credits | **$3,500** |

Consultant-relevant gates (catalog, 2026-11):
- Starter: 15 pipelines total, 50 limited workflows, sequences sends 500/user/day, 5 playbooks, 500 calling min/month, 1 phone number, custom views 50.
- Professional: **Leads object** and prospecting workspace, sequences (5,000/account, 1,000 sends/user/day), playbooks 5,000, forecasting (limited), 3,000 calling min, 3 numbers, transcription 750 h/month, custom views 600, 300 workflows, 100 pipelines, deal and company scores, Customer-facing quotes via Revenue Hub free tools.
- Enterprise: full forecasting, deal approvals (up to 30 approvers since Oct 2026), lead form routing, 12,000 calling min, 5 numbers, transcription 1,500 h, 1,000 workflows, 350 pipelines, 500 custom reports, team hierarchy, custom objects, sandbox.
- Note: the Sales pricing page lists "5 lead scores (Starter) / 10 (Pro)" while the catalog says 5 (Pro) / 50 (Ent) for the scoring tool; treat the catalog as the limit and [verify] on the page (research 05 §6.1 vs 02 §3.3).
- Sequences and Email Templates APIs are GA (2026-09) but require user-level auth (dev changelog, 2026-11).

You need Pro when: sequences at volume, Leads object, forecasting, playbooks, call transcription, >15 pipelines. You need Enterprise when: deal approvals, lead form routing, team hierarchies, >100 pipelines, custom objects. Pipeline caps count all object types together and exclude each object's default pipeline; on the Flexible Seats & Credits pricing model Professional already gets 350 (KB set-up-and-customize-pipelines).

Source: https://www.hubspot.com/pricing/sales; catalog /products (Sales Hub table).

## Service Hub

What it is for: help desk (shared inbox + tickets), knowledge base, customer portal, surveys, SLAs, Customer Agent, WhatsApp.

| Tier | List price USD (catalog/pricing page, 2026-11) | Included | Onboarding (required) |
|---|---|---|---|
| Starter | from $20/Core Seat/mo ($15 annual) | 500 credits | none |
| Professional | **$100/Service Seat/mo** monthly, $90 annual (EUR 90 €/100 € secondary, verify) | 1 Service Seat, 3,000 credits | **$1,500** |
| Enterprise | **$150/Service Seat/mo** annual | 1 Service Seat, 5,000 credits | **$3,500** |

Consultant-relevant gates (catalog, 2026-11):
- Professional: help desk and help desk spaces, macros 500, skills-based routing, SLAs (research 05 lists SLAs at Pro; conditional SLAs are Ent), knowledge base 1 KB / 2,000 articles, KB SSO access groups 2, customer portal, CSAT/NPS/CES + 100 custom surveys, Customer Agent (14-day trial on a Pro/Ent seat, then credits).
- Enterprise: macros 1,500, conditional SLAs, 100 knowledge bases / 10,000 articles, KB SSO access groups 100, custom objects, sandbox.
- Tier not stated in research: AI ticket QA scoring, WhatsApp 1,000 messages/month, custom channels API [tier not verified]. AI QA scoring is unavailable on Sensitive Data accounts (KB, 2026-09).
- Conversations API GA 2026-09 (dev changelog).

You need Pro when: help desk with tickets + SLAs, knowledge base, customer portal, surveys, Customer Agent. You need Enterprise when: conditional SLAs, several knowledge bases/brands, 1,500 macros, team hierarchy.

Source: https://www.hubspot.com/pricing/service; catalog /products (Service Hub table).

## Content Hub

What it is for: website and landing pages, blogs, HubDB, memberships, themes/modules (HubL), serverless functions, Content Remix, Brand Voice, Content Agent.

| Tier | List price USD (catalog/pricing page, 2026-11) | Included | Onboarding |
|---|---|---|---|
| Starter | from $20/Core Seat/mo | 500 credits | none listed |
| Professional | **$500/mo** monthly, $450 annual | 3 Core Seats, 3,000 credits | none listed |
| Enterprise | **$1,500/mo** | 5 Core Seats, 5,000 credits | none listed |

Consultant-relevant gates (catalog + technical limits, 2026-11):
- Starter: 30 website pages, 1 blog, 50 languages, 1 root domain, 50 videos.
- Professional: 10,000 website pages + 10,000 landing pages, 100 blogs, unlimited languages, 1 root domain (more via Domains Limit Increase on Ent only), HubDB (1,000 tables / 10,000 rows per table / 1M rows total), Custom SSL eligibility, Content Remix, Design manager 5,000 files, URL mappings 1,500 flexible / 10,000 static.
- Enterprise: core domain + 9 root domains, serverless functions (100 endpoints), 10 HubL data-function invocations per page, Brand identity/Brand Voice (beta), sandbox, custom objects. Memberships (gated content) listed without a tier in the research [tier not verified; historically Pro+].
- Content agent costs 1,000 credits per piece (beta) (catalog rate sheet, 2026-11).
- HubSpot-hosted domains require TLS 1.2+ since Oct 14, 2026 (dev changelog).

You need Pro when: more than 30 pages or 1 blog, HubDB, multi-language, themes with custom modules. You need Enterprise when: multiple root domains, serverless functions, memberships at scale, dev sandboxes for a team.

Source: https://www.hubspot.com/pricing/content; catalog /technical-limits.

## Data Hub

What it is for: data sync with external apps, data quality, duplicate management, programmable automation (custom code, webhook and scheduled triggers), Data Studio datasets, data warehouse sync.

| Tier | List price USD (catalog/pricing page, 2026-11) | Included | Onboarding |
|---|---|---|---|
| Starter | from $20/Core Seat/mo | 500 credits; custom field mappings in Data Sync | none listed |
| Professional | **$800/mo** ($720 promo on pricing page) | 1 Core Seat (+$45 annual per research 05), **5,000 credits** | none listed |
| Enterprise | **$2,000/mo** | 1 Core Seat (+$75), **10,000 credits** | none listed |

Consultant-relevant gates (pricing page + catalog + technical limits, 2026-11):
- All tiers: basic Data Sync (one-/two-way, near real-time) is free; **custom field mappings and activity sync need Data Hub Starter+**.
- Professional: programmable automation (custom code actions, scheduled triggers, **10 webhook triggers**), formatting actions, bulk duplicate management, data quality automation, workflows 400, Data Studio (beta; 200 datasets, 150 columns, 100 property columns, 25 AI columns, 25 formula columns, 10M external rows, ≤5 joined sources), daily data quality scans (research 05 shows daily scans already at Starter [verify]).
- Enterprise: **100 webhook triggers**, workflows 1,100, data warehouse integrations Snowflake / BigQuery / AWS S3, Data Studio columns 250 / 150 property / 50 AI / 50 formula, 30M external rows, real-time data quality.
- Data Studio activation (dataset used in workflow/segment/sync/export) costs 25 / 75 / 200 credits per use by source size; reports on datasets are free (catalog rate sheet, 2026-11).
- Data Studio sources: Google Sheets, Snowflake, data sync apps, FILE/JSON ingestion API, webhook data sources (Aug 2026).

You need Data Hub Pro when: custom-coded workflow actions, webhook-triggered workflows, scheduled jobs, dedupe at scale, datasets joining external data. You need Enterprise when: warehouse sync, >10 webhook triggers, >400 workflows, large external data volumes.

Source: https://www.hubspot.com/pricing/data; catalog /products and /technical-limits.

## Revenue Hub

What it is for: quotes/CPQ, contracts, invoices, subscriptions, payments, e-signature, unified sales + billing reporting. Formerly Commerce Hub.

| Tier | List price USD (catalog/pricing page, 2026-11) | Included | Onboarding |
|---|---|---|---|
| Free tools | $0 + payment processing fees | billing/payments basics | — |
| Professional | **$95/Revenue Seat/mo** monthly, $85 annual (promo $57 with Sales Hub) | 1 Revenue Seat, 3,000 credits | none listed |
| Enterprise | **$140/Revenue Seat/mo** (promo $98 with Sales Hub) | 1 Revenue Seat, 5,000 credits | none listed |

No Starter tier (catalog, 2026-11). Gates and fees:
- Professional: quotes, AI-generated quotes, quote templates (CMS React modules), quote rules (compatibility/pricing/quantity), standard approvals (10 approvers, AND-logic), e-signature 25/user/month, products (15M), price books, tiered/flat pricing, contracts (auto-created on quote acceptance; imports beta), invoices, e-invoices (beta), credit memos (beta), automated sales tax, subscriptions with retries, QuickBooks Online / Xero (beta).
- Enterprise: advanced approvals (5 steps), e-signature 50/user/month.
- Platform fees: HubSpot Payments 0.5% (waived first year; ACH capped $10; US/CA/UK only); Stripe processing 0.75% platform fee; card 2.9% (+$0.30 Stripe), ACH 0.8%, BNPL 5.99% (pricing page, 2026-11).
- Connected CPQ/Billing/Payments GA Oct 2026 (one quote → multiple invoices); Payment Links, Price Books and Payments Account Read APIs GA 2026-09 (dev changelog).
- Agents: Closing agent (quote page Q&A), Revenue agent 500 credits per invoice outreach (beta).

You need Revenue Hub Pro when: quote rules, approvals, contracts, invoicing/subscriptions inside HubSpot. Enterprise when: multi-step approvals or >25 e-signatures per user/month. For EU clients: HubSpot Payments is US/CA/UK only — Stripe route is the default [verify current country list].

Source: https://www.hubspot.com/pricing/revenue; catalog /products.

## Agent Hub and Breeze

- **Breeze** = HubSpot's AI brand. **Breeze Assistant** (ex Copilot) is the chat layer on every plan incl. Free via Core Seat; since Fall 2026 it delegates to agents and produces proposals/reports/campaign plans (Fall 2026 Spotlight; catalog, 2026-11).
- **Agent Hub** = where pre-built and custom agents and agentic workflows are viewed, activated, configured and monitored. **Agent Builder** (ex Breeze Studio) = no-code custom agents. Public beta July 23, 2026 [verify date].
- Availability (KB understand-agent-hub, 2026-10): Marketing/Sales/Service/Data/Content Hub **Starter+**; Smart CRM or Revenue Hub **Professional+**. Agentic workflows and some HubSpot-built agents need Pro/Ent.
- Pay-per-result since Apr 14, 2026: Customer Agent $0.50 per resolution, Prospecting Agent $1 per lead, both with free trials (Spring 2026 Spotlight).
- Apps can expose tools to agents via an `mcp-server` project component (platform 2026.09); Breeze Assistant agent building and Scheduled Prompts are beta (Fall 2026 dev changelog).
- Retired July 2026 per one secondary source [unverified]: Social Post, ABM Landing Page, RFP, Cross-Sell/Upsell, Sales-to-Marketing agents.

Pre-built agents and credit cost (catalog rate sheet + KB, 2026-11):

| Agent | Does | Credits | Status |
|---|---|---|---|
| Customer agent | Resolves chat/email/form/WhatsApp/Messenger conversations; voice beta | 50 per resolved text conversation (= $0.50); voice 50/minute (beta). Resolution judged 72 h after last visitor reply | GA; 14-day trial on Pro/Ent seat |
| Prospecting agent | Researches companies, 40+ signals, buying group, drafts outreach | 100 per lead recommendation (= $1) | GA; 28-day trial |
| Data agent | Enriches/maintains records, answers prompts per record | 10 per prompt per record | GA |
| Content agent | Generates content pieces | 1,000 per piece | Beta |
| Knowledge Base agent | Writes/edits KB articles | 200 per new article | Beta |
| Nurture agent | Personalised emails | 10 per email | Beta |
| Revenue agent | Invoice collection outreach | 500 per invoice outreach | Beta |
| Deal progression | Transcripts → CRM updates, follow-ups, deal plans | not in rate sheet | GA (revamped Fall 2026) |
| Campaign agent | Campaign planning in Marketing Studio | not in rate sheet | Beta |
| Closing agent | Answers buyer questions on quote page | not listed | Revenue Hub |
| Custom agents (Agent Builder) / Work agents | Your own agents; HubSpot Work tasks | 1 per "action unit" | Beta |
| Workflow AI actions | AI step inside a workflow | 10 per action | GA |
| Intent | Intent signals; monitor one company one month | 10; custom signal 50 per company/month | GA / Beta |
| Data Studio activation | Dataset used in workflow/segment/sync/export | 25 / 75 / 200 by source size (<500k / 500k–5M / >5M rows); reports free | Beta |

Source: https://knowledge.hubspot.com/ai/understand-agent-hub; catalog rate sheet.

## HubSpot AEO

Answer Engine Optimization: tracks brand visibility in AI answer engines and recommends content fixes. Launched Apr 14, 2026 (Spring 2026 Spotlight).
- Standalone **$50/mo**: 25 tracked prompts, 3 engines, 2,500 answers/month. Included in **Marketing Hub Pro/Ent** (catalog add-ons, 2026-11).
- **AEO Limit Increase $20/mo**: +10 prompts, +1,000 answers/month.
- AEO score surfaces in Marketing Studio (Fall 2026 Spotlight); AEO API in public beta on `2027-03-beta` (dev changelog, 2026-11). Nav still shows a Beta label.

## HubSpot Work

AI-first work management inside the CRM (public beta): workspaces → projects → tables, documents, forms, work agents; AI generates tables/forms/automations from a prompt (KB set-up-hubspot-work, 2026-10).
- Available with any paid hub: Starter+ for Marketing/Sales/Service/Data/Content; Pro+ for Smart CRM/Revenue Hub. Users need a Core, Sales or Service seat; a Super Admin opts the account into the beta.
- AI actions consume credits (1 per action unit); rule-based automations do not.
- Read/write APIs exist for projects and records (used by the HubSpot MCP connector).

## Customer Platform bundles

Starter / Professional / Enterprise bundles of all hubs (catalog, 2026-11). List prices are **not published statically**; third parties cite ~$1,170–1,300/mo Pro and $4,300–4,700/mo Ent [unverified]. Bundle credits: 500 / 5,000 / 10,000 (same as Data Hub). "AI Growth Bundle" promo: up to 65% off Starter (Sept 2026, secondary). A Starter bundle is usually cheaper than two or more single Starter hubs for a <5-person team; always request the quote.

## Seats and pricing logic

Seat types (catalog HubSpot Seats table, 2026-11; KB seat rules 2026-10 via research 05):

| Seat | Starter | Professional | Enterprise | Rules |
|---|---|---|---|---|
| Core Seat | $20/mo | $50/mo | $75/mo | Edit access to all purchased products, Breeze Assistant, enrichment data, Smart CRM. **Priced at the highest tier you own** (one Enterprise hub → all Core Seats at $75). |
| Sales Seat | — | $100/mo ($90 annual) | $150/mo | Full Sales Hub Pro/Ent; includes Core Seat access |
| Service Seat | — | $100/mo ($90 annual) | $150/mo | Full Service Hub Pro/Ent; includes Core access |
| Revenue Seat | — | $95/mo ($85 annual) | $140/mo | Full Revenue Hub Pro/Ent (advanced CPQ) |
| View-Only Seat | free | free | free | Unlimited; read-only; **cannot use credits** |
| Partner Seat | free | free | free | Active Solutions Partners only |
| Developer Seat | free | free | free | (KB via research 05) |

Contract mechanics (KB, 2026-10 via research 05; catalog):
- Seat model applies to accounts created after 2024-03-05; older accounts may still be on legacy "paid users" terms — check the order form.
- Seats cannot be reduced before renewal; **unassigned seats are still billed**; unassigned seats can be swapped for credits (KB, 2026-10).
- Hub prices include seats: Marketing Pro 3 / Ent 5 Core Seats; Content Pro 3 / Ent 5; Data Pro 1 / Ent 1; Sales, Service, Revenue 1 specialist seat each. Extra Core Seats on Marketing/Content: $50 (monthly) / $45 (annual) Pro, $75 Ent.
- Annual commitment is cheaper (Sales/Service Pro $90 vs $100; Marketing Pro $800 vs $890); Starter promos ("from $7") apply to new customers only.
- A "flexible seats-and-credits" pricing supplement exists for some customers (no Core/Sales/Service seats; marketing contacts counted as records) — not publicly detailed [unverified].

Marketing contacts (catalog, 2026-11):

The increments differ by tier: Starter adds per 1,000, Professional per 5,000, Enterprise per 10,000. Quote the
right band for the tier the client is actually on (a common error is pricing Pro overage at the Enterprise rate).

| Professional range | Price per additional 5,000 / month |
|---|---|
| 0–2,000 | included in Professional base |
| 2,001–22,000 | $250 |
| 22,001–42,000 | $225 |
| 42,001–62,000 | $200 |
| 62,001–82,000 | $175 |
| 82,001+ | $150 |

| Enterprise range | Price per additional 10,000 / month |
|---|---|
| 0–10,000 | included in Enterprise base |
| 10,001–50,000 | $100 |
| 50,001–100,000 | $90 |
| 100,001–200,000 | $80 |
| 200,001–500,000 | $70 |
| 500,001+ | $60 |

Starter: 1,000 included, additional contacts priced per 1,000 (see catalog for the current band). Contact tiers upgrade
automatically when the cap is exceeded and never downgrade mid-term (catalog "Marketing Contacts Pricing").

- Non-marketing contacts are free up to 15M total contacts (50M with CRM Contact Record Limit Increase).
- Email send limit per month: Starter 5× contacts; Pro 10× contact tier; Ent 20× contact tier; Dedicated IP add-on = unlimited.
- Upgrades of the contact tier bill immediately at a blended rate; **downgrades only at renewal**. Set a marketing-contact cap and automate non-marketing status for bounced/unengaged/internal contacts before the billing update (KB marketing-contacts, 2026-09).

## HubSpot Credits and AI pricing

How credits work (catalog + KB understand-hubspot-credits-and-billing, 2026-09):
- One currency for all AI usage (agents, workflow AI actions, enrichment/intent, Data Studio activation). Introduced June 2, 2025, replacing Breeze Intelligence credits.
- 1 credit = **$0.01** pay-as-you-go. Pay-per-result prices are just credit counts (Customer Agent 50 credits = $0.50).

Included credits per month (not additive across products; the highest allotment wins; reset monthly; **no rollover**):

| Product | Starter | Professional | Enterprise |
|---|---|---|---|
| Smart CRM, Marketing, Sales, Service, Content, Revenue Hub | 500 | 3,000 | 5,000 |
| Data Hub or Customer Platform bundle | 500 | 5,000 | 10,000 |

Buying more:
- **Pay-as-you-go**: $0.010/credit, invoiced in 10-credit increments; default for packs bought on/after Sept 16, 2026.
- **Capacity Pack**: $10 per 1,000 credits/month; packs bought before Sept 16, 2026 keep auto-upgrade behaviour (check the contract).
- **Agent packs** (add-ons page): Base $25/mo (2,500), Growth $400/mo (40,000), Scaled $1,500/mo (150,000); one agent pack per account.
- Free users and View-Only seats cannot consume credits.

Rate sheet: see the agent table in [Agent Hub and Breeze](#agent-hub-and-breeze). Rough budgeting: 3,000 Pro credits = 60 Customer Agent resolutions or 30 Prospecting leads or 300 workflow AI actions per month.

Warn clients about:
1. Credits do not roll over; included amounts are per account, not per seat or per hub.
2. Pay-as-you-go has no hard cap by default — set account and feature credit limits and review usage monthly (Settings → Credits usage).
3. Conversational context limits (50 / 250 / 350 records per seat per month) gate AI features separately from credits.
4. Customer Agent counts a resolution 72 h after the last visitor reply — define deflection vs resolution before reporting ROI.
5. Data Studio activations are charged per use, per dataset size — a segment refreshing against a 1M-row dataset burns credits silently.
6. Whether standard enrichment consumes credits is [unverified]; intent monitoring does (10/company/month).
7. Legacy contracts may still carry Breeze Intelligence packs or auto-upgrading capacity packs — read the order form.

Sources: https://knowledge.hubspot.com/account-management/understand-hubspot-credits-and-billing; https://legal.hubspot.com/hubspot-product-and-services-catalog/add-ons; https://ir.hubspot.com/news-releases/news-release-details/hubspot-credits.

## Add-ons

(catalog /add-ons, 2026-11)

| Add-on | Adds | Price | Eligibility |
|---|---|---|---|
| API Limit Increase | +1M daily calls; burst 250 req/10 s (private apps / service keys only) | $500/mo per pack, max 2 | any paid |
| Custom Objects Limit Increase | +10 definitions, +1M records (max 50M) | $500/mo per pack | Enterprise |
| Custom Properties Limit Increase | +500 properties (max 3,000/object) | $220/mo | — |
| Workflows Limit Increase | +100 workflows (max 10,000) | $200/mo | — |
| Segments (Lists) Limit Increase | +100 active, +100 static | $200/mo | — |
| Reporting Limit Increase | +300 dashboards, +3,000 custom reports | $200/mo | Pro/Ent |
| Teams Limit Increase | +100 teams | $200/mo | — |
| Brands (ex Business Units) | +1 brand: own domain, tracking code/cookie banner, subscription types, +100 active & 100 static segments, +100 workflows; max 100 | $1,000/mo per brand | Marketing Hub Enterprise |
| Transactional Email | transactional sending (receipts, account emails) | $600/mo | Marketing Hub Pro/Ent |
| Dedicated IP | own sending IP; unlimited sends | $300/mo | Marketing Hub Pro/Ent |
| Custom SSL | custom certificate | $100/mo | Marketing/Content Pro/Ent |
| Domains Limit Increase | +1 root domain | $100/mo | Enterprise Marketing/Service/Content |
| Standard Sandbox Limit Increase | +1 standard sandbox | $750/mo | Enterprise |
| CRM Contact Record Limit Increase | +1M contacts (max 50M) | $1,700/mo | Enterprise |
| Calling Minute Limit Increase | +1,000 min/month | $50/mo | — |
| Phone Number Limit Increase | +5 numbers | $25/mo | — |
| Transcription Limit Increase | +400 h/month | $250/mo | Enterprise Sales/Service |
| Video Limit Increase | +50 videos | $50/mo | — |
| HubSpot AEO (standalone) | 25 prompts, 3 engines, 2,500 answers/month | $50/mo | included in MH Pro/Ent |
| AEO Limit Increase | +10 prompts, +1,000 answers/month | $20/mo | — |
| Agent packs | 2,500 / 40,000 / 150,000 credits per month | $25 / $400 / $1,500 per mo | one per account |
| Calculated Properties, E-signature, WhatsApp Message, Ads, Conversational Context Limit Increases | referenced in catalog | price not listed [unverified] | — |

Source: https://legal.hubspot.com/hubspot-product-and-services-catalog/add-ons.

## Platform limits by tier

Highest applicable limit wins when several hubs are owned. (catalog /products + /technical-limits; KB workflows-faq 2026-08; KB lead-scoring 2026-09; dev usage guidelines; all read 2026-11-02)

| Item | Free / Starter | Professional | Enterprise |
|---|---|---|---|
| Workflows | 50 (Starter, limited) | 300 (MH/SH/ServH); **400** Data Hub | 1,000; **1,100** Data Hub; +100 per Brands add-on or pack, max 10,000 |
| Enrollment triggers per workflow | 250 | 250 | 250 |
| Workflow webhook triggers | — | 10 (Data Hub) | 100 (Data Hub) |
| Workflow logs | success logs 100k/day; action logs 90 days; enrollment history 6 months | same | same |
| Custom properties per object | 1,000 | 1,000 | 1,000 (+500/pack, max 3,000) |
| Calculated properties | — | 40 | 200 |
| Association labels | — | 50 | 50 |
| Custom objects | — | — | 10 definitions / 1M records (+10 / +1M per pack); 9 association types per custom object |
| Custom events | — | 500 definitions, 10M completions/mo | 500 definitions, 30M completions/mo |
| Pipelines (all objects) | 15 | 100 | 350 |
| Segments (lists) | 50 active / 1,000 static | 1,200 / 1,200 | 2,000 / 2,000 (+100/100 per Brands or pack) |
| Filters per segment | 250 (≤60 associated-object filters) | same | same |
| Dashboards | 10 (Free) / 30 (Starter) | 75 | 100 (50 reports each) |
| Custom reports | — | 100 (10M events/query) | 500 (100M events/query) |
| Lead scores (scoring tool) | — | 5 (contact scores need MH Pro; company MH/SH Pro; deal SH Pro) | 50 incl. AI-built (MH Ent) |
| Sequences | — | 5,000/account; 1,000 sends/user/day (Starter 500) | 5,000; 1,000 sends/user/day |
| Playbooks / templates / snippets / documents | 5 / 10,000 / 5,000 / 5,000 | 5,000 / 10,000 / 5,000 / 5,000 | same as Pro |
| Calling minutes / phone numbers | 500 / 1 | 3,000 / 3 | 12,000 / 5 |
| Transcription | — | 750 h/mo | 1,500 h/mo |
| Teams | — | 10 | 300 + hierarchy |
| Users with owner values | 250 owner values per object type (raised from 50, July 2026) | same | same |
| Conversational context (AI) | 50 | 250 | 350 records/seat/month |
| Contacts (total) | 1,000 Free; 15M paid | 15M | 15M (50M with add-on) |
| Associations per record per type | 10,000 (Free) / 250,000 paid | 250,000 | 250,000 |
| Association exceptions | records per engagement 1,000; contacts/companies/tickets per deal 1,000 each; line items per deal 10,000; deals per contact 10,000; quotes per deal 100; form submissions per contact 1,000 | | |
| Sandboxes | — | — | 1 standard (copies 5,000 recent contacts; 200k records/object manual import; 100k enrollments/day; deploy ≤300 changes) |
| Multi-account (Unify) | — | — | up to 30 accounts, same data region |
| API daily (private apps / service keys, per account) | 250,000 | **625,000** (usage guidelines) vs **650,000** (catalog) [discrepancy, verify] | 1,000,000 |
| API burst (per app) | 100 / 10 s | 190 / 10 s | 190 / 10 s; add-on → 250 / 10 s and +1M/day per pack (max 2) |
| Public/OAuth apps | 110 req / 10 s per installing account; not raised by add-on | same | same |
| CRM Search API | separate stricter limit (4–5 req/s [unverified]); 10,000 results max per query, page size 200 | same | same |
| Apps + service keys + MCP connectors | 100 per account combined | same | same |

Other platform facts (dev docs, 2026-11): date-based API versions each March and September, Current 6 months → Supported → Unsupported at 18 months; v1–v3 APIs and legacy apps enforced off Sept 2027; v4 support ends Mar 30, 2027; Pipelines API v1 sunset Dec 4, 2026; OAuth v1 token endpoints sunset Feb 16, 2027; Contact Lists v1 sunset Apr 30, 2026. Record merges keep the primary record enrolled in workflows since Aug 2026.

Sources: https://legal.hubspot.com/hubspot-product-and-services-catalog/technical-limits; https://knowledge.hubspot.com/workflows/workflows-faq; https://developers.hubspot.com/docs/developer-tooling/platform/usage-guidelines.

## Hosting, data residency, compliance

(KB cloud-infrastructure FAQ 2026-07; KB GDPR 2026-09; KB audit logs 2026-04; dev changelog Oct 2026)

- Infrastructure runs on AWS in five regions: **EU (Frankfurt, Germany)**, US East (Virginia), US West (Oregon), Canada (Montreal), Australia (Sydney). DR replication stays within the region.
- Region is assigned by IP geolocation at sign-up; Starter/Pro/Ent can migrate region with a self-serve tool, Free must upgrade first. Check: Settings → Privacy & Consent → Data Hosting, or the order form. Multi-account Unify requires the same region.
- Data that leaves the region regardless: product analytics/usage data (US), listed sub-processors (starred ones avoidable), marketplace apps and betas, Solutions Partners, HubSpot consulting and enrichment data, staff support access. The KB does not state where Breeze/AI inference runs — say so when asked [unverified].
- HubSpot itself is not ISO 27001 certified; it relies on AWS ISO 27001 and SOC 2 Type 2 and publishes its own SOC 2 via the Trust Center. The DPA covers EU-US / Swiss-US / UK Data Privacy Framework plus SCCs.
- GDPR features (all plans, on by default for EU-hosted accounts): cookie banner (per brand), form notice/consent blocks, legal basis + communication consent properties, "send marketing email only with consent" switch, no tracking without legal basis, sequence/sales unsubscribe links, restorable delete (90 days) vs permanent delete, data privacy request page. Subscription types and opt-outs are scoped per brand.
- **Sensitive Data** (Enterprise, opt-in, Sensitive Data Terms): gov IDs (limited), last-4 financial, income, demographics, health. **Highly Sensitive** (full SSN, IBAN, tax returns, PHI where available) excludes lists, workflows, search and reporting on those properties; AI ticket QA scoring is off on Sensitive Data accounts. AI connectors (ChatGPT, Claude, Copilot) can read Sensitive Data properties in a Super Admin opt-in beta since Oct 2026 (Gemini and remote MCP: engagements only).
- Audit logs (Settings → Account Management → Audit Logs): Starter/Pro see login + security activity (30 days); **Enterprise** adds Approval, Content, Workflow and other categories; Audit Logs API is Enterprise-only; login history 90 days; user actions only, no form submissions.
- HubSpot Payments is available in US/CA/UK only; EU accounts use Stripe processing (pricing page, 2026-11).

Sources: https://knowledge.hubspot.com/account-security/hubspot-cloud-infrastructure-and-data-hosting-frequently-asked-questions; https://knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account; https://knowledge.hubspot.com/account-security/view-and-export-account-activity-history.

## Consultant notes

1. **One Enterprise hub reprices every Core Seat to $75.** Before adding Sales Enterprise to a Marketing Pro portal, count the Core Seats; the seat delta is often larger than the hub delta.
2. **Specialist seats include Core access.** Reps on a Sales Seat do not need a second Core Seat; marketers who only need CRM editing need a Core Seat, not a Sales Seat. Execs, finance and read-only stakeholders go on free View-Only seats (but they cannot run AI).
3. **Unassigned seats are billed until renewal.** Audit seat assignment quarterly (Settings → Users & Teams; `GET /seats` API) and swap unassigned seats for credits where the KB allows it.
4. **Marketing contacts are the usual over-spend.** Automate non-marketing status for bounces, unsubscribes, internal and partner contacts, set the maximum marketing-contact cap, and check which forms/imports auto-set marketing status. Downgrades only take effect at renewal, so fix it before the renewal date.
5. **Starter bundle vs single hubs:** for teams under five with newsletters plus a simple pipeline, the Customer Platform Starter bundle (promo-priced) typically beats two single Starter hubs; get the quote because bundle list prices are not published [unverified].
6. **Under-licensing that hurts:** buying Marketing Pro without Data Hub Pro and then needing webhook triggers or custom code; buying Sales Pro and expecting custom objects; buying Content Pro and expecting serverless functions or multiple root domains. Each of these is an Enterprise or Data Hub gate.
7. **Over-licensing that hurts:** Data Hub Enterprise for a single Snowflake export that a Data Sync app or scheduled export covers; the Brands add-on when a "Brand" property plus separate subscription types would do; Transactional Email when the volume fits sequences or a third-party sender.
8. **Credits budgeting:** translate the plan into credits (resolutions × 50, leads × 100, AI workflow actions × 10) and compare with the included allotment; buy a Capacity Pack or agent pack only when usage is predictable, otherwise stay pay-as-you-go with account limits set.
9. **Limits that force upgrades early:** 15 pipelines and 50 workflows (Starter), 40 calculated properties and 100 custom reports (Pro), 10 webhook triggers (Data Hub Pro). Archive and consolidate before buying a limit-increase pack ($200/mo for +100 workflows is cheaper than Enterprise, but only once).
10. **What to check in an existing contract:** account creation date (legacy paid-user model vs seat model), hosting region, renewal date and notice period, included onboarding already paid, credit pack type (auto-upgrade vs pay-as-you-go), legacy Breeze Intelligence packs, marketing-contact tier vs actual count, which hubs are on annual vs monthly, promo expiry.
11. **Onboarding fees are mandatory on Marketing/Sales/Service Pro and Enterprise** unless a Solutions Partner delivers onboarding; partner-led onboarding often waives the fee [heuristic].
12. **Always date your numbers.** Prices changed at least four times in 2025–2026 (credits June 2025, Data Hub, Revenue Hub June 2026, pay-as-you-go Sept 2026); write "as of Nov 2026" and link the pricing page.

## Open and unverified items

Copied from research 02 §7 and 05; flag, do not assert.

1. EUR list prices for Nov 2026 — only the Oct 2025 HubSpot DE blog and third-party numbers exist [verify].
2. Customer Platform bundle list prices (~$1,170–1,300 Pro, $4,300–4,700 Ent from third parties) [unverified].
3. Exact CRM Search API rate limit in 2026 (4 vs 5 req/s) and per-endpoint batch sizes on `2026-09` [verify].
4. Professional daily API limit: 625,000 (usage guidelines) vs 650,000 (catalog technical limits) [verify].
5. Exact launch dates and press releases for the Revenue Hub rename (June 16, 2026 per partners) and Agent Hub (July 23, 2026 per press) [verify].
6. Whether standard record enrichment consumes credits; availability of legacy Breeze Intelligence packs [unverified].
7. "Workflow webhooks v4" and "HubSQL" — no such named products found [not found].
8. Which agents were retired in July 2026 (single secondary source) [unverified].
9. Marketplace app count ("1,700+", undated) [unverified].
10. hubspot.com/product-updates redirects to the Community Resources hub; use community.hubspot.com/t5/Resources or the Spotlight pages for release notes.
11. Lead score counts on the Sales pricing page (5 Starter / 10 Pro) vs catalog (5 Pro / 50 Ent) [verify].
12. Data quality scan cadence at Starter (daily per pricing page per research 05) vs Pro daily / Ent real-time (research 02) [verify].
13. Attribution model naming: "Empirical" model vs U/W/J splits documented on two KB pages [verify in portal].
14. Memberships tier in Content Hub and tiers for Service Hub AI ticket QA / WhatsApp [tier not verified].
15. Terminology dates (Lists → Segments, Business Units → Brands) [verify exact dates].

## Sources

Pricing and catalog (read 2026-11-02):
- https://www.hubspot.com/pricing/marketing · /sales · /service · /content · /data · /revenue
- https://legal.hubspot.com/hubspot-product-and-services-catalog (seats, credits, rate sheet)
- https://legal.hubspot.com/hubspot-product-and-services-catalog/products
- https://legal.hubspot.com/hubspot-product-and-services-catalog/add-ons
- https://legal.hubspot.com/hubspot-product-and-services-catalog/technical-limits
- https://blog.hubspot.de/marketing/hubspot-marketing-hub-pricing (EUR, Oct 2025, secondary)

Knowledge Base (knowledge.hubspot.com):
- /account-management/understand-hubspot-credits-and-billing · /ai/understand-agent-hub · /ai/set-up-hubspot-work · /workflows/workflows-faq
- /workflows/use-journeys · /campaigns/automate-your-campaign-in-marketing-studio · /records/marketing-contacts · /account-settings/manage-brands-with-business-unit · /object-settings/create-custom-objects
- /account-security/hubspot-cloud-infrastructure-and-data-hosting-frequently-asked-questions · /privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account · /account-security/view-and-export-account-activity-history

Company news and developer docs:
- https://www.hubspot.com/company-news/spring-2026-spotlight · https://www.hubspot.com/company-news/fall-26-spotlight · https://ir.hubspot.com/news-releases/news-release-details/hubspot-credits
- https://developers.hubspot.com/docs/developer-tooling/platform/versioning · /docs/developer-tooling/platform/usage-guidelines
- https://developers.hubspot.com/changelog/legacy-apis-and-legacy-apps-whats-going-unsupported-and-when · /changelog/fall-2026-spotlight

Secondary (unverified):
- https://martech.org/hubspot-july-2026-updates-agent-hub-arrives-and-more-ways-to-control-what-you-see/
- https://www.lyntonweb.com/library/hubspot-revenue-hub
- https://www.rakacreative.com/blog/hubspot-segments-vs-lists
- cmswire.com INBOUND 2025 / Agent Hub coverage; hublead.io and chatarmin.com (EUR Sales/Service prices)
