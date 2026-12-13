# Marketing, Sales and Service Playbooks (HubSpot)

As of 2026-11-02. Facts carry a provenance tag: "(KB, YYYY-MM)" = HubSpot Knowledge Base article with its last-updated month; "(catalog)" = legal.hubspot.com Product & Services Catalog; "(pricing)" = hubspot.com/pricing pages; URL = other source. Tags: [verify] = secondary source or not confirmed in docs; [heuristic] = consultant rule of thumb; [vendor claim] = HubSpot marketing statement; [not verified] = number not checked this cycle. Prices in USD list, subject to change; always point the user to the portal and catalog.

## Table of contents

1. Marketing Hub playbooks
   1.1 Campaign setup · 1.2 Email marketing · 1.3 Deliverability · 1.4 Forms, CTAs, landing pages · 1.5 DACH double opt-in and consent · 1.6 Lead scoring · 1.7 Nurturing · 1.8 SEO and AEO · 1.9 Ads · 1.10 Social · 1.11 Marketing Studio vs Journeys
2. Reporting and attribution
3. Sales Hub playbooks
4. Service Hub playbooks
5. RevOps and data operations
6. Templates
7. Anti-patterns and fixes
8. Sources

Naming shift to keep in mind (2025–2026): Lists → Segments (UI: "Segments (Lists)"), Operations Hub → Data Hub, Commerce Hub → Revenue Hub, Business Units → Brands, Breeze Agents → Agent Hub, Breeze Studio → Agent Builder. (research 02/05, secondary dates [verify])

---

## 1. Marketing Hub playbooks

### 1.1 Campaign setup

Rule: no asset without a campaign. Campaign is the join key for attribution, budget and the influenced-pipeline reports.

| Step | What to do | Notes |
|---|---|---|
| 1. Create campaign | Marketing → Campaigns → Create; name `[YYYY] [Q] – [Theme] – [Region]` (e.g. `2026 Q4 – Product launch – DACH`) | Limits: 5,000 campaigns Pro / 10,000 Ent (catalog) |
| 2. Goals and budget | Set goal metrics (sessions, new contacts, influenced deals/revenue) and budget + spend items | Budget vs spend feeds campaign ROI |
| 3. Attach assets | Emails, landing pages, forms, CTAs, social posts, ads, workflows, sequences (Pro+) | Only attached assets count toward campaign reports |
| 4. UTMs | Use the campaign UTM builder for every external link; `utm_campaign` = campaign name slug, `utm_source`/`utm_medium` per channel; keep a shared UTM sheet | HubSpot's own emails/social/ads tag automatically; external placements do not |
| 5. Hidden form fields | Capture `utm_*` and `campaign_id` into contact properties on non-HubSpot pages | See 1.4 |
| 6. Review | Campaign dashboard: attributed contacts, influenced deals, budget vs spend, per-asset performance | Pull into exec dashboard monthly |

Marketing Studio (beta) adds a canvas for campaign planning, AEO score and campaign agent (Fall 2026 Spotlight, hubspot.com/company-news/fall-26-spotlight) [beta, verify availability in portal].

### 1.2 Email marketing

**Subscription types** (KB, 2026-06): preferences are tied to the email address, not the contact record. Design one type per distinct purpose (Newsletter, Product updates, Events, Partner); per brand if the Brands add-on is used. One-to-one, customer service and transactional types cannot be assigned to brands.

**Sending limits** (catalog; KB send-limit article):

| Tier | Marketing email sends per calendar month |
|---|---|
| Starter | 5× marketing-contact tier |
| Professional | 10× marketing-contact tier |
| Enterprise | 20× marketing-contact tier |
| Dedicated IP add-on ($300/mo, Pro/Ent) | unlimited sends |

**Frequency safeguard** (KB): cap marketing emails per contact per period (does not cover sequences or 1:1). Set it before the first multi-nurture launch; typical cap 2–3 per week [heuristic].

**Send-time**: schedule in the recipient's time zone (Pro+ "send in contact's time zone"); use send-time optimisation only after 3+ months of engagement data [heuristic]. Avoid Monday 08:00 batch sends into B2B DACH inboxes [heuristic].

**A/B testing** (KB smart content/AB): Pro+ on emails and pages; adaptive testing on Enterprise. Test one variable; stop at a winner only above roughly 1,000 sends per variant [heuristic].

**Personalisation**: personalisation tokens with default values; smart content rules max 256 per module, first match wins, email smart rules only by segment or lifecycle stage (KB). Nurture agent (Agent Hub) personalises automated emails at 10 credits per email (catalog rate sheet) [beta].

**Programmable email** (HubL + HubDB/custom objects in email, Marketing Hub Pro/Ent, catalog lists as beta): see `hubl-and-cms-development.md`. Use for per-contact dynamic tables (order lines, event agenda); test with the "preview as contact" view before send.

### 1.3 Deliverability

**Authentication** (KB, 2026-09): Settings → Content → Domains & URLs → Email Sending → Connect sending domain.

| Record | Form | Rule |
|---|---|---|
| DKIM | 2 CNAME records | required for "Authenticated" status |
| SPF | TXT, add HubSpot `include:` to existing SPF | exactly one `v=spf1`, one `-all` |
| DMARC | TXT at root domain (subdomains inherit) | start `p=none` with `rua=`; review 4–6 weeks; `p=quarantine`; `p=reject` [heuristic, HubSpot does not prescribe] |

Statuses: Not / Partially (DKIM only) / Authenticated (all three). Up to 2,000 sending domains; Cloudflare: disable proxy and CNAME flattening; propagation 10–70 min, up to 48 h (KB, 2026-09). Envelope sender is HubSpot's, so DMARC alignment rides on DKIM [verify SPF alignment behaviour in portal].

**Gmail/Yahoo bulk-sender rules** (support.google.com/a/answer/81126, not re-fetched this cycle): ≥ 5,000 messages/day to Gmail = bulk sender; SPF + DKIM + DMARC (min `p=none`), From alignment; spam rate < 0.3%, target < 0.1% (Postmaster Tools); one-click unsubscribe (RFC 8058 `List-Unsubscribe` headers), honour within 2 days; valid PTR; TLS. HubSpot marketing email adds RFC 8058 headers and an unsubscribe link automatically (KB opt-out article; [verify] for your email type).

**Warm-up**: dedicated IP = automated 40-day warm-up; new domain or ESP migration ramp 30–60 days (KB deliverability best practices, 2026-10). Start with the most engaged segment (opened in last 30 days) and double volume every 2–3 sends [heuristic].

**List hygiene and suppression** (KB, 2026-10): double opt-in; graymail suppression ("Sends since last engagement"); re-engagement campaign then set non-marketing; HubSpot auto-suppresses hard bounces and global unsubscribes; spam complaints remove the contact from sends. Suppression segments to keep: `SUPP – Bounced`, `SUPP – Unengaged 180d`, `SUPP – Active sales cycle`, `SUPP – Competitors/Internal`.

**Metric thresholds** (Email Health tool, 30-day view):

| Metric | Healthy | Act now |
|---|---|---|
| Hard bounce rate | < 1% [heuristic] | > 2% pause and clean |
| Spam complaint rate | < 0.1% (Google target) | > 0.3% (Google enforcement line) |
| Unsubscribe rate | < 0.5% [heuristic] | > 1% review frequency/content |
| Open rate (post-MPP, directional only) | compare against own 90-day baseline | drop > 20% relative |

### 1.4 Forms, CTAs, landing pages

- **Forms** (new editor): multi-step, conditional logic, Breeze form shortening with enrichment, spam protection, GDPR consent blocks. **Progressive fields** (Pro+): show new questions to known contacts; queue 2–3 fields per stage [heuristic]. **Hidden fields** for `utm_*`, `campaign`, `gclid`, page URL. **Non-HubSpot forms**: tracking code captures submissions when the form has standard inputs; otherwise use the Forms API (Marketing Forms API on `2027-03-beta`, developers changelog Fall 2026) so attribution and DOI apply.
- **Consent fields**: legitimate-interest vs consent checkbox per subscription type plus separate processing consent (KB form notice & consent); never pre-tick; store consent text version (see 1.5).
- **CTAs**: new CTA tool (pop-ups, banners, embedded, audience rules, analytics). Legacy CTA editor stopped creating new CTAs 2025-11-30; existing ones keep running (developers.hubspot.com/changelog/update-for-legacy-cta-editor-sunset). A/B parity gaps reported [verify in portal].
- **Landing pages**: Content Hub/Marketing Hub pages; A/B Pro+; smart content by segment/lifecycle/country/device (one category per module). Limits: 10,000 landing pages Pro/Ent (catalog).

### 1.5 DACH double opt-in and consent (DSGVO + UWG)

Legal frame (not HubSpot docs; confirm with counsel): Art. 6(1)(a) + Art. 7 DSGVO (consent + burden of proof); § 7 Abs. 2 Nr. 2 UWG (email advertising needs prior express consent); § 7 Abs. 3 UWG existing-customer exception (own similar products, opt-out notice at collection and in every mail); BGH I ZR 164/09 (2011) accepts DOI as proof mechanism; § 25 TTDSG for cookies. DOI is market standard, not statute (lexware.de DOI overview).

**HubSpot mechanics** (KB, 2026-08):

| Item | Basic DOI (Free/Starter) | Advanced DOI (Pro/Ent) |
|---|---|---|
| Scope | one global confirmation email for all forms | per form/page settings, custom confirmation page, follow-up email |
| Covers | HubSpot forms, non-HubSpot forms, lead ad forms, Forms API | same |
| Manual/import contacts | opt-in email sent from the record | same |
| Unconfirmed contacts | receive no marketing email; workflow emails retry 24 h | same |
| Brands add-on | per-form DOI not supported with Brands [verify current state] | same limitation |
| Reset | DOI status resets if the primary email changes | same |

Build steps:
1. Settings → Privacy & Consent → turn on data privacy settings (on by default for EU-hosted accounts, KB 2026-09); enable "only send marketing email to contacts with consent".
2. Define subscription types (1.2) in German with purpose text; DOI confirmation email per brand/language.
3. Properties to populate on every consent: `Legal basis for processing contact data`, communication consent per subscription type, plus custom `mkt_consent_text_version`, `mkt_consent_timestamp`, `mkt_consent_source_form`, `mkt_consent_ip` (set via workflow from form submission).
4. Cookie banner: categories (necessary, analytics, marketing) aligned with consent-mode; per-brand banners when Brands is used.
5. Transactional emails (order, password) via the Transactional Email add-on ($600/mo, catalog), never via marketing subscription types.
6. Imports: never set "Opt in" for lists without documented consent; use "Not opted" and run DOI.

### 1.6 Lead scoring strategy

**Tool facts** (KB, 2026-09): score types Engagement, Fit, Combined for contacts and companies; deals combined only. Contact scores need Marketing Hub Pro/Ent; company scores Marketing or Sales Pro/Ent; deal scores Sales Pro/Ent. Combined grid labels A1–C3 (letter = fit, A high; digit = engagement, 1 high). Decay: linear per event, 1/3/6/12 months, retroactive; not on segment-membership criteria (use date filters). Group caps, min/max totals; retroactive evaluation on activation. AI-built scores: Marketing Hub Enterprise, needs ≥ 25 converted and 25 non-converted contacts (catalog). Score counts: catalog 5 (Pro) / 50 (Ent); pricing page shows Sales Starter 5, Pro 10 [verify which applies to your hub]. Legacy "HubSpot Score" stopped updating 2025-08-31 (KB).

**Model** (fit + engagement):

| Grid | Engagement 1 (hot) | Engagement 2 | Engagement 3 (cold) |
|---|---|---|---|
| Fit A (ICP) | A1 → MQL, route < 5 min | A2 → MQL | A3 → nurture, ABM ads |
| Fit B (near ICP) | B1 → MQL | B2 → nurture, SDR review weekly | B3 → nurture |
| Fit C (poor) | C1 → manual review only | C2 → nurture low cadence | C3 → suppress / non-marketing |

Build steps:
1. Fit score from closed-won analysis: industry, employees, country, job function, tech stack (Breeze enrichment). Negative fit: students, free-mail domains (B2B), competitors.
2. Engagement score with intent weighting: pricing page, demo request, quote view high; blog view low; decay 3 months for most groups, 1 month for page views [heuristic].
3. Thresholds: MQL = A1, A2, B1; hand-raiser forms bypass scoring via `Lifecycle stage = MQL` directly.
4. Properties: `hs_v2_*` score properties created by the tool; custom `mkt_mql_reason` (enumeration: score, hand-raiser, event), `sales_reject_reason` (enumeration), `sales_reject_date`.
5. Workflow `MKT | Contact | MQL promotion | Score ≥ threshold`: set lifecycle MQL, set `mkt_mql_reason`, rotate owner, create task, notify.
6. Feedback loop: Lead status = Unqualified + reason required (conditional property); monthly review of MQL→SQL by score band (Enterprise score performance reporting); recalibrate weights quarterly.
7. Company fit score for ABM tiering; deal combined score for at-risk flags.

### 1.7 Nurturing

Workflow structure by lifecycle stage (research 05, KB goals/enrollment):

| Stage | Pattern | Cadence | Goal / exit |
|---|---|---|---|
| Subscriber | Welcome: 3 emails over 10 days | day 0, 3, 10 | CTA click or became Lead |
| Lead | Content nurture by topic: 4–6 emails over 4–6 weeks, branch on engagement | 1 per 7–10 days | Became MQL |
| Lead (event) | Post-webinar: attended vs no-show branches | day 1, 4 | Meeting booked |
| MQL | Hand-raiser: notification + task + rotation + 1 confirmation; no drip while sales active | immediate | Deal created |
| Unengaged | Re-engagement: 2–3 emails, then non-marketing | 3 emails over 3 weeks | Click → remove; else suppress |
| Customer | Onboarding + NPS day 30/90 | milestone-driven | Onboarding complete |

Cadence rules [heuristic]: max one nurture per contact at a time (suppression branch on "currently in workflow X"); goals only in workflows that send marketing email; re-enrollment off unless the trigger is a repeatable event; unenrollment on deal created or lifecycle ≥ SQL; frequency safeguard as backstop. Workflow limits: Pro 300, Ent 1,000, Data Hub Pro 400 / Ent 1,100 (KB workflows FAQ, 2026-08).

### 1.8 SEO and AEO

- **SEO tools** (Content Hub): SEO recommendations, topic clusters/pillar pages, on-page checks in the editor, sitemap and canonical management; combine with Google Search Console connection.
- **HubSpot AEO** (launched 2026-04-14): tracks brand visibility in ChatGPT, Gemini, Perplexity answers, share of voice, citation recommendations; standalone $50/mo with 25 prompts, 3 engines, 2,500 answers/month; included in Marketing Hub Pro/Ent (catalog; hubspot.com/company-news/hubspot-aeo). Add-on $20/mo for +10 prompts (catalog). Pricing claims conflicted ($50 vs free) in secondary sources [verify].
- **AEO playbook**: publish `llms.txt` and clean Markdown-renderable pages; answer-first structure (question heading, 40–60 word direct answer, then detail); FAQ and Organization/Product schema; author entities; cite primary data; refresh dates on pages. Track prompts per cluster monthly and tie citations to campaign goals. Marketing Studio shows an AEO score (Fall 2026 Spotlight).

### 1.9 Ads

- Connect Google, Meta, LinkedIn, Microsoft Advertising, and ChatGPT Ads (Fall 2026 Spotlight; catalog network list also includes TikTok, Reddit). Starter: 3 connected accounts; audiences 2/5/15 and conversion events 5/50/100 by tier (catalog).
- Enable conversion sync: lifecycle events (MQL, SQL, Customer) as offline conversions back to the networks.
- Audiences from segments and target accounts (LinkedIn matched audiences from ICP tier; KB ads audiences). Lead-ad forms honour DOI (KB, 2026-08).
- Attribution: ad clicks are an interaction type; cost data flows into campaign ROI and CPL by channel.

### 1.10 Social

Publish and monitor LinkedIn, X, Facebook, Instagram; social clicks count as attribution interactions; associate posts to campaigns. Social post agent reported retired July 2026 [verify].

### 1.11 Marketing Studio vs Journeys (sunset 2026-11-30)

Journeys sunset on 2026-11-30 (KB, 2026-10). Migration path: campaign automation in Marketing Studio (beta) (KB automate-your-campaign-in-marketing-studio) or standard workflows. Actions: export each Journey's logic into a workflow register, rebuild as contact workflows with goals and suppression, verify enrolment counts in a sandbox (Enterprise) or with a test segment, switch off the Journey the week before sunset so reporting history stays readable.

---

## 2. Reporting and attribution

### 2.1 Dashboards per role

| Audience | Dashboard | Core reports |
|---|---|---|
| Exec | `Exec – Growth – Weekly` | Pipeline created vs goal, win rate, NRR, marketing-sourced revenue (attribution), CAC by channel |
| Marketing | `MKT – Funnel & velocity` | Lifecycle funnel (contact + company), conversion by source, time in stage, MQL volume vs goal, score-band distribution |
| Marketing | `MKT – Acquisition` | Sessions and new contacts by source/campaign, CPL, form conversion, top landing pages |
| Marketing | `MKT – Engagement & health` | Email by subscription type, bounce/spam/unsub trend, nurture goal conversion, marketing contacts vs tier |
| Sales | `Sales – Pipeline health` | Stage conversion, stale deals, forecast category totals, next-activity coverage, rep activity |
| Service | `Service – Ops` | Ticket volume by channel, SLA attainment, FCR, backlog age, CSAT/NPS, deflection |
| RevOps | `RevOps – Hygiene` | Duplicates, format issues, unassigned MQLs, SLA breaches, property fill rates |

Dashboard limits: Starter 30 (Free 10), Pro 75, Ent 100 with 50 reports each; custom reports Pro 100 / Ent 500; Reporting Limit Increase +300 dashboards/+3,000 reports for $200/mo (catalog).

### 2.2 KPI table per funnel stage

| Stage | KPIs |
|---|---|
| Traffic → Lead | Sessions, conversion rate by source, CPL, form conversion |
| Lead → MQL | Lead→MQL %, time to MQL, score band distribution |
| MQL → SQL | Acceptance %, time to first touch, reject reasons |
| SQL → Opportunity | Deal creation rate, by rep and source |
| Opportunity → Customer | Win rate, stage conversion, cycle length, average deal size, forecast accuracy, pipeline coverage 3–4× quota [heuristic] |
| Customer | Onboarding time, NPS/CSAT/CES, tickets per customer, NRR/GRR, churn, expansion pipeline |
| Marketing ROI | Attributed pipeline and revenue per campaign, CAC by channel, ROI = (attributed revenue − cost) / cost, sourced vs influenced |

Benchmarks (vendor estimates, not HubSpot data): MQL→SQL 20–30% B2B typical (attention.com, pedowitzgroup.com) [verify per segment].

### 2.3 Attribution models

Report types (KB, 2026-06 and 2026-08): Contact create (Marketing/Content Hub Pro+), Deal create and Revenue (Marketing Hub Enterprise). Revenue needs closed-won deals with associated contact, Amount, Create date, Close date.

| Model | Credit split | Use for |
|---|---|---|
| First touch | 100% first | demand creation |
| Last touch | 100% last | conversion trigger |
| Linear | equal | sanity check |
| Time decay | 7-day half-life | short cycles |
| U-shaped | 40/40/20 (first, lead create, middle) | contact create |
| W-shaped | 30/30/30/10 (first, lead create, deal create) | deal based |
| Full path | 22.5×4 + 10% middle | revenue only |
| J / Inverse-J | 20/60/20, 60/20/20 | lead-create emphasis |
| Empirical | data-driven weights by interaction-type frequency | replaces U/W/J/Inverse-J per KB 2026-08 |

**Known KB conflict**: "Create attribution reports" (KB, 2026-08) lists First/Last/Linear/Time decay/Empirical and says Empirical replaces U/W/J/Inverse-J; "Understand attribution reporting" (KB, 2026-06) still documents U/W/J splits. Tell the user to open the report builder dropdown in their portal and treat that as the truth; advise with both names.

Interactions counted: ad click, event registered/attended, call connected, CTA click, form submission, marketing email click, page view, social click. W/Full-path return null when deal create date precedes contact create date (KB). Multi-touch revenue attribution caps at 10,000 interactions per contact (catalog).

Consulting rule [heuristic]: show two models side by side (First touch for demand creation, Empirical or W/Full-path for revenue influence); never let one team pick the model that flatters it.

### 2.4 Data sets and report builder

- Layers: standard analytics suites → custom report builder (primary + related objects; refresh roughly 2 h [verify]) → datasets/Data Studio (Data Hub Enterprise for datasets; Data Studio beta joins up to 5 sources incl. Snowflake, Google Sheets, webhook sources; credits per use except reports, catalog) → warehouse export (Snowflake/BigQuery/S3, Enterprise) for cross-system KPIs.
- Report builder gaps (KB custom report builder): no feedback survey, scheduling page or lead-gen form data; "time since/until" properties not in datasets. Customer journey analytics = Enterprise.

### 2.5 Common reporting gaps and the data-model fix

| Gap | Root cause | Fix |
|---|---|---|
| Revenue attribution empty | deals without associated contact or missing Amount/Close date | required properties at Closed won; association required in UI; backfill script |
| Funnel conversion looks wrong | lifecycle stage moved backwards or skipped; stage set by import | lifecycle automation settings, "clear then set" only in one audited workflow |
| Source unknown for 40%+ contacts | offline imports, API creates without `hs_analytics_source`; missing UTMs | set `Original source` drill-down on import; hidden UTM fields; `mkt_lead_source_detail` enumeration |
| Campaign ROI blank | assets not attached to campaign; no budget | campaign hygiene check in monthly review |
| Rep activity unreportable | activities logged outside HubSpot | connected inbox + calling + meetings; adoption KPI |
| Win rate by segment impossible | segment lives on company, deal report uses contact | company property copied to deal by workflow (`deal_icp_tier`) |

---

## 3. Sales Hub playbooks

### 3.1 Pipeline design

One pipeline per genuinely different process (new business, renewal, upsell, partner), never per team or region (use views/filters). Limits: 15 / 100 / 350 pipelines by tier (catalog). 5–7 open stages, each a buyer-verified event. Won and Lost stages mandatory for reports. Defaults: Appointment scheduled 20% → Qualified 40% → Presentation 60% → Decision maker bought-in 80% → Contract sent 90% → Won 100 / Lost 0 (KB pipelines). A manually edited deal probability stops auto-updates until closed.

| Stage | Exit criteria (to advance) | Required properties on entry | Probability | Forecast category |
|---|---|---|---|---|
| Discovery | Pain, champion, timeline confirmed; discovery playbook logged | Deal type, Lead source, Amount (est.), Close date | 10–20% | Pipeline |
| Qualified | Budget, authority, need, timeline documented | Decision maker, Budget confirmed, Competitor | 30–40% | Pipeline |
| Solution / Demo | Demo done; success criteria agreed | Line items added, Use case | 50–60% | Best case |
| Proposal / Quote | Quote sent from HubSpot; procurement path known | Quote, Expected signature date | 70–80% | Best case |
| Negotiation / Verbal | Verbal yes; redlines in progress | Contract owner, Legal status | 85–90% | Commit |
| Closed won / lost | Signed / loss reason | `closed_lost_reason` (required), Won reason | 100 / 0 | Closed won / Not forecasted |

Tooling: conditional stage properties (required on move), Pipeline Rules (backward movement, skipping, approvals; GA 2026-09, up to 30 deal approvers per Oct 2026 rollup), deal approval stages (KB pipeline approvals), AI deal score (KB use-deal-scores), object tags for colour-coded flags.

**Weighted pipeline and forecasting** (KB, 2026-09): Sales/Service Pro+; categories default Most likely / Best case / Pipeline / Commit; map each stage to Not forecasted / Pipeline / Best case / Commit / Closed won; "Automate forecast categories" creates a cloneable workflow; amount options Weighted (amount × probability, default), Total, legacy Forecast amount; submission reminder default 8 days (max 31); changing the forecast period resets goals; AI projections available; team hierarchies on Enterprise. Cadence: reps update category + close date weekly; manager reviews Commit deals without next activity; track submitted vs actual by rep per quarter.

**Deal hygiene automation** (workflows):
- `SALES | Deal | Stale alert | No activity 14d` → task to owner, Slack/notification; 30 days → flag `deal_stale = true` and show on dashboard.
- `SALES | Deal | Close date passed` → task "update close date"; weekly digest to manager.
- `SALES | Deal | Amount = sum of line items` → set amount calculation to line items in pipeline settings instead of a workflow.
- `SALES | Deal | Copy company ICP tier` → `deal_icp_tier` for reporting.
- Lifecycle automation on: deal created → Opportunity, closed-won → Customer (KB lifecycle sync).

### 3.2 Sequences

Facts (KB, 2026-08; catalog): Sales/Service Pro+ seat with an individual connected inbox (not team inbox); 5,000 sequences per account; up to 10 email templates per sequence [verify step count]; delays up to 90 business days; auto-unenroll on reply or meeting booked (contact or whole company); business-day sending, send windows, task steps that pause, LinkedIn Sales Navigator steps; Enterprise: enrol via workflow. Daily sends per user: KB says Pro seat 500 / Enterprise 1,000 rolling 24 h; catalog says Starter 500, Pro/Ent 1,000 [verify in your portal]; bulk enrol max 3 emails/min; provider limits still apply (Gmail free ~350/day, Workspace/O365 ~1,000/day). Sequences and Email Templates APIs GA with user-level auth (2026-09).

Enrollment rules: never enrol contacts in an active deal or in another sequence; respect `Legal basis` and sales unsubscribe links (GDPR settings); one sequence per persona and trigger, versioned (`SDR – CFO – Inbound demo no-show – v2`).

When sequences beat workflows: a human should reply and stop on reply; outreach from a rep's identity; task and call steps interleaved. When workflows beat sequences: system acts on data, marketing email with subscription types, branching, property edits, rotation, webhooks, custom code. Combine: workflow (Enterprise) enrols hand-raisers into a sequence within minutes.

### 3.3 Tasks, queues, playbooks, meetings

- **Tasks/queues**: queues per rep (Follow-ups today, Hot MQLs); workflow-created tasks with due dates; Task Series API GA 2026-09; report task completion by rep.
- **Playbooks** (KB, 2026-09): Sales/Service Pro+ seat; open-text questions; answer lists and property-updating questions = Enterprise; recommend by stage; limits 5 (Starter) / 5,000 (Pro/Ent) (catalog). Use to enforce MEDDPICC/BANT properties at Qualified.
- **Meetings**: personal, round-robin (paid seats), group links; embed on pages; booking creates contact and optional deal via workflow; Scheduler API on `2027-03-beta`.
- **Calling**: pooled minutes 500 / 3,000 / 12,000 per month (catalog); transcription 750 h (Pro) / 1,500 h (Ent); recording consent: DACH two-party consent, announce recording [legal verify].

### 3.4 Quotes, products, line items (Revenue Hub)

Revenue Hub (ex Commerce Hub, renamed ~June 2026 [verify date]): quotes, AI-generated quotes, quote templates (CMS React), quote rules (compatibility, pricing, quantity), standard approvals (10 approvers) and advanced approvals Ent (5 steps), e-signature 25 (Pro) / 50 (Ent) per user/month, products 15M, price books, tiered pricing, contracts, invoices, subscriptions, payments; Revenue Seat $95 (Pro) / $140 (Ent) (catalog). Up to 500 line items per quote (KB CPQ) [verify]. Packaging changed mid-2026: which quote features still ship with a Sales seat vs need a Revenue seat must be checked in the catalog before promising [verify]. Practice: deal amount = sum of line items; ARR/MRR via calculated properties; discount approval via quote rules + deal approvals.

### 3.5 Leads object and prospecting workspace

KB manage-leads and lead pipeline automation: Leads = secondary object associated to contact/company, Sales Hub Pro/Ent, must be activated; default pipeline New → Attempting → Connected → Qualified → Disqualified; outreach auto-advances New → Attempting (custom pipelines are not eligible for default automation); Qualified/Disqualified manual; lead needs an owner to appear in a rep's workspace; lead creation from lifecycle (MQL/SQL) via lead settings; Lead type inbound/outbound. Rotation: "Rotate record to owner" needs Sales Pro/Ent and users with paid seats; distribution round robin / load balanced / random; "assign to available users only" skips Away users; turn off "Sync lead owner with contact/company owner" for leads (KB rotation).

Workspace: Prospects tab with saved views (Open leads, Not in sequence), tasks, scheduled sequences, feed; Prospecting agent at 100 credits per lead recommendation (= $1, catalog). Design: auto-create lead when lifecycle = MQL; disqualify reasons as enumeration; Qualified → deal created with associations; report lead conversion by source and SDR.

### 3.6 Salesforce coexistence rules

KB plan-your-hubspot-salesforce-implementation (2026-10); sync triggers KB (2026-08):
- Pro/Ent of any hub; one Salesforce org per account; sync roughly every 15 min plus event triggers; connected-user permissions define scope; test in both sandboxes first.
- Inclusion segment (HubSpot → SF, e.g. only MQLs) plus selective sync (SF → HubSpot); records outside the segment stop updating.
- Field-level rules: Two-way (most recent wins), Always use SF, Always use HubSpot, Use SF unless blank, Use HubSpot unless blank, Don't sync. Never map one property to several SF fields.
- Source of truth by domain: engagement, scoring, lifecycle → HubSpot; opportunities, revenue, account hierarchy → Salesforce; owner assignment in one system only. Lifecycle Customer on closed-won needs account sync + lifecycle sync settings on.
- Watch the Salesforce API call budget (up to 4 calls per contact, segment resync ≈ 3× segment size), sync-error queue weekly, picklist parity, SF Lead vs Contact handling, custom objects one-way SF → HubSpot (Enterprise).

### 3.7 Sales–marketing SLA

| Party | Commitment | HubSpot measurement |
|---|---|---|
| Marketing | N MQLs/month at agreed definition; data completeness (email, company, country, job title); routing within 5 min | `Became MQL date`, unassigned-MQL report, rotation workflow |
| Sales | Accept/reject within 1 business day (hand-raisers 1 h; demo requests 5 min in high-velocity motions); 5–8 touches over 10–14 business days before "Unqualified – no response"; reject reason mandatory | Lead status, `sales_first_touch_date` (workflow copies first activity), SLA-breach task + notification, acceptance rate by rep |
| Both | Monthly MQL quality review; quarterly definition update | MQL→SQL by score band and source |

---

## 4. Service Hub playbooks

### 4.1 Help desk setup

Help desk workspace (Pro/Ent, catalog): channels email, chat, WhatsApp (1,000 messages/mo), calling, forms, Messenger, custom channels API; macros 500 (Pro) / 1,500 (Ent); views by SLA; help desk spaces; AI ticket QA scoring (not on Sensitive Data accounts). Setup order: channels → ticket pipelines → properties → SLAs → routing → views → KB → surveys → Customer Agent.

### 4.2 Ticket pipelines

One pipeline per process (Support, Onboarding, Renewals/Success, Bugs). Statuses New → Waiting on contact → Waiting on us → Closed. Required properties: `ticket_category`, `priority`, `product`, `channel`; `close_reason` on close. Pipeline count shares the tier limit (15/100/350, catalog).

### 4.3 SLAs

KB set-sla-goals-in-help-desk: types time to first reply, time to next reply, time to close; apply to all tickets or by property (priority, tier, channel); working hours; statuses Due soon / Overdue / Completed on time / Completed late; coaching page shows % first response in SLA and % closed in SLA. Conditional SLAs and skills-based routing = Enterprise (catalog; [verify] conditional SLA gate). Example targets [heuristic]: P1 first reply 1 h / close 8 h; P2 4 h / 2 business days; P3 1 business day / 5 business days.

### 4.4 Routing

KB route-tickets-in-help-desk (2026-09): per channel route to Customer Agent, specific users/teams, team only, assignment workflow, contact owner, or unassigned; distribution load balanced / round robin / random; "assign to available users only" default; skills-based routing per article (Enterprise). Pattern: Customer Agent first on chat/email → unresolved to team round robin by `product` skill → P1 override by workflow to on-call queue.

### 4.5 Knowledge base

Limits conflict across sources: research 05 cites pricing page Starter 1 KB/2,000 articles, Pro/Ent 25 KBs/10,000 articles; catalog (research 02) shows 1 KB/2,000 (Pro) vs 100 KBs/10,000 (Ent) [verify in catalog]. Structure categories by job-to-be-done; article feedback on; multi-language; SSO access groups 2/100; KB agent drafts articles from resolved conversations at 200 credits per new article (catalog) [beta].

### 4.6 Surveys

| Survey | Scale | When | Cadence |
|---|---|---|---|
| NPS | 0–10; score = % promoters − % detractors | relationship | quarterly or semi-annual |
| CSAT | 0–2 Unhappy/Neutral/Happy (KB) | after interaction / ticket close | per interaction, capped 1 per contact per 30 days [heuristic] |
| CES | 1–7 | after ticket close or onboarding | per event |
| Custom | any | onboarding complete, renewal | per milestone |

Limits: research 05 cites 50 NPS, 50 CES, 100 CSAT on paid tiers; catalog lists 100 custom surveys [verify]. Trigger via workflow; detractor → task to CSM; feedback properties feed segments and health score.

### 4.7 Customer Agent (Agent Hub)

KB set-up-the-customer-agent; catalog rate sheet: 50 credits per resolved text conversation (= $0.50); voice 50 credits/minute [beta]; resolution evaluated 72 h after last visitor reply; 14-day free use with ≥ 1 Pro/Ent seat; testing is free; feature-level credit limits available. Vendor-claimed ~65% resolution [vendor claim].

Set-up steps: 1) audit KB coverage for the top 20 ticket categories; 2) add knowledge sources (KB, website URLs, docs, snippets); 3) write guidelines (tone, do-not-answer topics, pricing policy); 4) define handoff rules (sentiment, keyword, "agent" request, SLA breach) and audience segments with distinct knowledge/handoff; 5) actions (lead qualification, ticket property updates); 6) % rollout on one channel; 7) measure deflection, CSAT on bot-resolved tickets, credit spend per resolution weekly. Guardrails: no access to Sensitive Data properties, no commitments on refunds, mandatory handoff for legal/complaint keywords, credit cap per month.

### 4.8 Customer health signals

Customer success workspace health score (KB customize-a-health-score): inputs usage (product events/custom events), ticket volume and SLA breaches, NPS/CSAT, email engagement, invoice status (Revenue Hub), days to renewal. Thresholds drive `renewal_risk` enumeration and a CSM task; review in a weekly CS pipeline meeting.

---

## 5. RevOps and data operations

### 5.1 Duplicate management

KB manage-duplicate-records (2026-10): dedupe on create by email (contacts), domain (companies), object ID, unique-value properties; Duplicates tool compares name/email/IP country/phone/zip/company and domain/name/country/phone/industry; daily scans; Pro/Ent manage pairs (10k shown); Data Hub Pro bulk 30k, Enterprise 100k; custom rules 2 per object, 9 properties (Data Hub Pro/Ent); merge rules up to 5 criteria + 20 property overrides; merges irreversible; rejected pairs rollback 14 days; since Aug 2026 the primary record stays enrolled in workflows after merge (developers changelog). Practice: mark customer ID unique, enrich domains before company dedupe, run dedupe before scoring and attribution go-live.

### 5.2 Formatting automation

Data Quality overview (Data Hub; Starter daily scans, Pro/Ent real time; Anomalies tab Pro/Ent): accept/reject/automate format fixes. Workflow "Format data" action (capitalize, trim, date/number formats, custom formulas) must be paired with "Edit record" to write back (KB format-your-data-with-workflows). Weekly data quality digest email (KB). Data agent 10 credits per prompt per record (catalog).

### 5.3 Data quality dashboards

Reports: contacts without owner/company/email; companies without domain; property fill rate for required properties; duplicates open; format issues open; marketing vs non-marketing ratio; unengaged marketing contacts; workflows with 0 enrollments in 90 days [heuristic]. Data model health check (KB, 2026-08; 16 checks) run monthly; Property Insights quarterly.

### 5.4 Credits budgeting

HubSpot Credits (KB, 2026-09; catalog): included per month Starter 500 / Pro 3,000 / Ent 5,000 (Data Hub or Customer Platform bundle 5,000 / 10,000); not additive across products; no rollover; View-Only seats cannot use credits. Overage: pay-as-you-go $0.010/credit (default for purchases after 2026-09-16) or Capacity Pack $10 per 1,000/month; agent packs Base $25 / Growth $400 / Scaled $1,500 per month. Account limit default 150% of monthly credits; alerts at 75/85/90%. Budget method: list credit-consuming features (Customer Agent 50/resolution, Prospecting 100/lead, Nurture 10/email, AI workflow actions 10/action, Data Studio 25–200/use, intent 10/company/month), estimate monthly units, set feature-level limits, review usage in the monthly RevOps meeting.

### 5.5 Brands (formerly Business Units)

Marketing Hub Enterprise add-on, $1,000/mo per brand, max 100 (catalog; KB, 2026-10). Each brand: own domain, tracking code and cookie banner, subscription types and opt-outs, +100 active/100 static segments, +100 workflows; one-to-one/service/transactional types stay account-level; per-form DOI not supported with Brands [verify]. Use the add-on only when brands need separate sending identities and consent; otherwise a `brand` property + separate subscription types.

### 5.6 Governance cadence

| Cadence | Checks |
|---|---|
| Weekly | Unassigned MQLs, SLA breaches, sync errors (Salesforce/ERP), bounce/spam spikes, credit burn vs plan, stale deals |
| Monthly | RevOps review (template 6), credit usage, marketing contacts vs tier, workflow register changes, attribution model consistency, Data model health check |
| Quarterly | Property Insights archive, segment and workflow archive, scoring recalibration, dashboard owner review, seat audit (unassigned paid seats), consent/DOI audit, API version and deprecation check |

---

## 6. Templates

### 6.1 30/60/90 marketing plan skeleton

```
Day 0–30  Foundation
  - Sending domain authenticated (DKIM/SPF/DMARC p=none), GDPR settings, subscription types, DOI
  - Lifecycle definitions signed off; lead status values; MQL definition in writing
  - Campaign naming, UTM sheet, hidden form fields, tracking code on all domains
  - Dashboards: Funnel, Acquisition, Engagement (v1)
Day 31–60  Activation
  - Fit + engagement scores live; MQL workflow + rotation; SLA with sales
  - Welcome + 1 content nurture + re-engagement workflow with goals and suppression
  - Ads connected, conversion sync, 1 LinkedIn ICP audience
  - First A/B test; frequency safeguard
Day 61–90  Optimisation
  - Attribution reports (contact create + deal/revenue if Enterprise), two models side by side
  - Score recalibration from reject reasons; nurture branch tuning
  - AEO baseline (25 prompts), llms.txt, answer-first content refresh for 5 pages
  - Governance: workflow register, property dictionary, monthly review installed
Owners / dependencies / risks per line; tier gates noted
```

### 6.2 Lead-scoring spec table

| Score | Group | Criterion (property / event) | Points | Cap | Decay | Note |
|---|---|---|---|---|---|---|
| Fit | Firmographic | Industry in [ICP list] | +20 | 40 | — | from closed-won analysis |
| Fit | Firmographic | Employees 50–1,000 | +15 | | — | |
| Fit | Geo | Country in DACH | +10 | | — | |
| Fit | Role | Job function in [Marketing, Sales, Ops] | +15 | 15 | — | |
| Fit | Negative | Free-mail domain / student / competitor | −30 | | — | |
| Engagement | Intent | Pricing page view | +15 | 30 | 1 month | |
| Engagement | Intent | Demo/contact form | +40 | 40 | 3 months | hand-raiser also sets MQL directly |
| Engagement | Content | Email click | +5 | 20 | 3 months | |
| Engagement | Content | Blog/page view | +1 | 10 | 1 month | |
| Engagement | Events | Webinar attended | +15 | 30 | 6 months | marketing event |
| Thresholds | | Fit A ≥ 50, B 30–49, C < 30; Engagement 1 ≥ 60, 2 30–59, 3 < 30 | | | | MQL = A1, A2, B1 |

### 6.3 Campaign brief

```
Campaign name:           2026 Q4 – <Theme> – <Region>
Objective / goal metric: e.g. 120 MQLs, EUR 400k influenced pipeline
Audience:                segment(s), lifecycle stages, ICP tier, exclusions (customers, active deals)
Offer and message:       value proposition, proof, CTA
Channels and assets:     emails (n), landing page, form (fields, consent), CTAs, ads (networks, audiences), social, webinar
Automation:              workflow(s) with goal, suppression, unenrollment; sequence for hand-raisers
Budget and spend items:  media, content, tools
Timeline:                build, QA, launch, in-flight reviews, close
Tracking:                UTMs, hidden fields, campaign attachments, attribution model
Compliance:              subscription type, DOI, legal basis, cookie categories
Owners and sign-off:     marketing, sales, legal
```

### 6.4 Sales pipeline spec

| Stage | Definition (buyer event) | Exit criteria | Required properties | Probability | Forecast category | Automation | Max days in stage |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Plus header fields: pipeline name, process, object, owner, Won/Lost stages, amount calculation (line items), lifecycle automation on/off, approval stage, stale-deal rule.

### 6.5 SLA definition

```
Scope:            tickets in pipeline <Support>, channels <email, chat, WhatsApp>
Priority rules:   P1 = outage/security; P2 = feature blocked; P3 = question
Targets:          first reply / next reply / close per priority (working hours Mon–Fri 08–18 CET)
Measurement:      help desk SLA statuses; coaching page % in SLA; weekly report
Escalation:       Due soon → notify owner; Overdue → task to team lead; P1 overdue → on-call workflow
Exceptions:       Waiting on contact pauses next-reply clock
Review:           monthly in RevOps review; targets revised quarterly
```

### 6.6 Monthly RevOps review agenda (60 min)

1. Numbers vs goal: funnel KPIs (2.2), forecast accuracy, NRR (10 min)
2. SLA compliance: MQL acceptance, time to first touch, ticket SLA attainment (10 min)
3. Data quality: duplicates, format issues, fill rates, unassigned records, sync errors (10 min)
4. Automation and assets: workflow register changes, zero-enrollment workflows, campaign hygiene, segment sprawl (10 min)
5. Spend: credits usage and limits, marketing contacts vs tier, seats, add-ons (10 min)
6. Decisions and backlog: property requests, scoring changes, integration issues, owner and due date (10 min)

---

## 7. Anti-patterns and fixes

| # | Anti-pattern | Symptom | Fix |
|---|---|---|---|
| 1 | Lifecycle stages used as sales steps | funnel reports unreadable, backwards moves blocked | ≤ 8–9 stages; Lead status, lead pipeline, deal stages for sub-steps |
| 2 | Scoring on page views alone / no feedback loop | MQLs ignored by sales | fit + engagement model, decay, reject reasons, monthly recalibration |
| 3 | Nurture without goal, suppression or unenrollment | prospects in active deals get drip emails | goals, suppression segments, unenrollment on deal created |
| 4 | Re-enrollment on without guard | duplicate sends | re-enrollment only on repeatable triggers plus "sent email X" branch |
| 5 | Unauthenticated domain, no DMARC | Gmail/Yahoo bounces and spam folder | DKIM/SPF/DMARC, Email Health weekly, suppression hygiene |
| 6 | Imported lists set to "Opt in" without proof | UWG/DSGVO exposure, complaints | "Not opted" + DOI; consent properties with text version/timestamp/source |
| 7 | Marketing contacts bloat | overpaying tier | non-marketing automation for unengaged/bounced/internal; cap |
| 8 | Pipelines per rep or region | fragmented reports | one pipeline per process; views and teams |
| 9 | Missing Won/Lost stages or wrong probabilities | forecast and win rate wrong | closed stages 100/0, realistic probabilities, forecast categories mapped |
| 10 | Sequences used as marketing blasts | provider limits hit, unsubscribes, compliance risk | marketing email with subscription types; sequences for 1:1 only |
| 11 | One attribution model chosen by the team it flatters | marketing vs sales dispute | two models side by side, documented; portal dropdown as truth |
| 12 | Campaigns without attached assets or budget | ROI reports blank | campaign hygiene in monthly review; asset attachment mandatory |
| 13 | Customer Agent launched before KB coverage | low resolution, wasted credits | KB audit on top 20 categories, % rollout, deflection and CSAT tracking |
| 14 | Credits with no limits | surprise overage invoices | account and feature-level limits, alerts, monthly review |
| 15 | Salesforce "two-way everything" | overwrites, loops, API exhaustion | field-level rules, inclusion segment, source-of-truth doc |

---

## 8. Sources

HubSpot Knowledge Base (last-updated dates as cited): lifecycle stages (2026-07) knowledge.hubspot.com/records/use-lifecycle-stages · lifecycle sync knowledge.hubspot.com/object-settings/manage-how-lifecycle-stages-sync-between-objects · lead scoring overview (2026-09) knowledge.hubspot.com/scoring/understand-the-lead-scoring-tool · AI scores (2026-08) knowledge.hubspot.com/scoring/build-lead-scores-with-ai · sending domain (2026-09) knowledge.hubspot.com/domains-and-urls/connect-your-email-sending-domain · deliverability best practices (2026-10) knowledge.hubspot.com/marketing-email/email-deliverability-best-practices · send limits knowledge.hubspot.com/connected-email/sales-email-send-limits and knowledge.hubspot.com/account/which-email-messages-count-towards-my-hubspot-account-s-email-send-limit · frequency safeguard knowledge.hubspot.com/marketing-email/set-up-an-email-frequency-safeguard · opt-out link knowledge.hubspot.com/marketing-email/how-to-send-contacts-an-email-with-an-opt-out-link-so-they-can-manage-their-preferences · subscription types (2026-06) knowledge.hubspot.com/records/manage-your-subscription-preferences-and-types · double opt-in (2026-08) knowledge.hubspot.com/marketing-email/set-up-double-opt-in-for-emails · GDPR settings (2026-09) knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account · legal basis knowledge.hubspot.com/contacts/how-can-i-track-lawful-basis-of-processing-in-hubspot · form consent knowledge.hubspot.com/forms/add-notice-and-consent-information-to-your-hubspot-form · smart content knowledge.hubspot.com/website-and-landing-pages/create-and-manage-smart-content-rules · attribution (2026-06) knowledge.hubspot.com/reports/understand-attribution-reporting · attribution reports (2026-08) knowledge.hubspot.com/reports/create-attribution-reports · ads audiences knowledge.hubspot.com/ads/create-ads-audiences-in-hubspot · ABM knowledge.hubspot.com/branding/get-started-with-account-based-marketing-in-hubspot · intent knowledge.hubspot.com/reports/use-intent-signals · workflow goals knowledge.hubspot.com/workflows/use-goals-in-contact-based-workflows · enrollment settings knowledge.hubspot.com/workflows/manage-workflow-enrollment-settings · workflows FAQ (2026-08) knowledge.hubspot.com/workflows/workflows-faq · rotation knowledge.hubspot.com/workflows/assign-and-rotate-record-owners-using-workflows · journeys sunset (2026-10) knowledge.hubspot.com/workflows/use-journeys · Marketing Studio automation knowledge.hubspot.com/campaigns/automate-your-campaign-in-marketing-studio · nurture agent knowledge.hubspot.com/marketing-email/personalize-automated-emails-with-nurture-agent · pipelines knowledge.hubspot.com/object-settings/set-up-and-customize-pipelines · pipeline approvals knowledge.hubspot.com/object-settings/pipeline-approvals · forecast (2026-09) knowledge.hubspot.com/forecast/set-up-the-forecast-tool · deal scores knowledge.hubspot.com/records/use-deal-scores · sequences (2026-08) knowledge.hubspot.com/sequences/create-and-edit-sequences · playbooks (2026-09) knowledge.hubspot.com/playbooks/use-playbooks · leads knowledge.hubspot.com/records/manage-leads · lead pipeline automation knowledge.hubspot.com/object-settings/set-up-lead-pipeline-automation · CPQ knowledge.hubspot.com/cpq/manage-end-to-end-revenue-in-hubspot · quote rules knowledge.hubspot.com/quotes/configure-quote-rules · calling transcription knowledge.hubspot.com/calling/set-up-conversation-recording-and-transcription · Salesforce plan (2026-10) knowledge.hubspot.com/integrations/plan-your-hubspot-salesforce-implementation · SF sync triggers (2026-08) knowledge.hubspot.com/salesforce/salesforce-integration-sync-triggers · SF inclusion knowledge.hubspot.com/salesforce/create-a-salesforce-inclusion-list · SF mapping knowledge.hubspot.com/salesforce/map-hubspot-properties-to-salesforce-fields · help desk SLAs knowledge.hubspot.com/help-desk/set-sla-goals-in-help-desk · routing (2026-09) knowledge.hubspot.com/help-desk/route-tickets-in-help-desk · surveys knowledge.hubspot.com/customer-feedback/customer-feedback-faqs · health score knowledge.hubspot.com/help-desk/customize-a-health-score-in-the-customer-success-workspace · customer agent knowledge.hubspot.com/customer-agent/set-up-the-customer-agent · Agent Hub (2026-10) knowledge.hubspot.com/ai/understand-agent-hub · credits (2026-09) knowledge.hubspot.com/account-management/understand-hubspot-credits-and-billing · duplicates (2026-10) knowledge.hubspot.com/records/manage-duplicate-records · data quality knowledge.hubspot.com/data-management/data-quality-command-center · format issues knowledge.hubspot.com/records/manage-property-format-issues · format data knowledge.hubspot.com/workflows/format-your-data-with-workflows · data quality digest knowledge.hubspot.com/reports/receive-a-weekly-data-quality-digest · data model health (2026-08) knowledge.hubspot.com/data-management/use-the-data-model-health-check · datasets knowledge.hubspot.com/data-management/use-data-join-in-datasets · report builder knowledge.hubspot.com/reports/create-reports-with-the-custom-report-builder · Brands (2026-10) knowledge.hubspot.com/account-settings/manage-brands-with-business-unit · marketing contacts (2026-09) knowledge.hubspot.com/records/marketing-contacts · seats (2026-10) knowledge.hubspot.com/account-management/manage-seats

Catalog and pricing (verified 2026-11-02): legal.hubspot.com/hubspot-product-and-services-catalog (products, add-ons, technical limits, credits rate sheet) · hubspot.com/pricing/marketing, /sales, /service, /data, /revenue

HubSpot announcements and changelog: Spring 2026 Spotlight hubspot.com/company-news/spring-2026-spotlight · Fall 2026 Spotlight hubspot.com/company-news/fall-26-spotlight · AEO hubspot.com/company-news/hubspot-aeo · legacy CTA sunset developers.hubspot.com/changelog/update-for-legacy-cta-editor-sunset · Fall 2026 dev changelog developers.hubspot.com/changelog/fall-2026-spotlight · credits press release ir.hubspot.com/news-releases/news-release-details/hubspot-credits

Third-party (secondary, [verify]): Google bulk sender guidelines support.google.com/a/answer/81126 · Lexware DOI lexware.de/wissen/marketing-vertrieb/double-opt-in-verfahren/ · martech.org July 2026 Agent Hub · attention.com and pedowitzgroup.com MQL benchmarks · HubSpot blog workflow mistakes blog.hubspot.com/customers/5-biggest-workflow-mistakes-how-to-avoid-them
