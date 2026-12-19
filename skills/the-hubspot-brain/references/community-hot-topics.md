# Community hot topics (auto-updated pulse)

Last scan: 2026-12-19. This file is rewritten every three days by 040data's research job: it scans the HubSpot Community boards, the developer changelog, product updates and the open web, clusters what people currently struggle with, and keeps clusters that recur across scans. Treat it as a live troubleshooting index, not as the canonical product reference (that lives in the other references).

How to use it: when a user describes a problem, scan the cluster names below first. If one matches, lead with its root cause and fix, cite the source thread, and still verify against the user's portal (tier, permissions, exact property names) before promising the fix works.

## Contents

- Recurring problems (seen in at least 2 scans)
  - Design manager serverless functions and Node 20 custom code are frozen
  - Workflow enrollment, goals and new builder gaps
  - Navigation redesign, browser bugs and account lockouts
  - API scopes, Service Keys and legacy app sunset
  - CRM API write validation errors since 2026-09
  - AI connectors (MCP/Claude) and non-HubSpot forms
  - Regional outages and slowness mistaken for configuration problems
  - Starter seat caps, credits and pipeline limits
  - Email bounces, quarantine and open-rate collapse
  - Breeze agent governance and credit costs
  - Data extraction or integrations break after API sunsets
  - Platform incidents: Outlook inbox/calendar and quote templates
  - Real leads silently filed in the form Spam tab
  - Revenue Hub quotes, invoices and Stripe payments
- New this cycle
  - Marketplace submission blocked at fewer than 3 active installs
  - Can't build or deploy developer project on old platform versions
  - Sequence sender, auto-enrolment, unenrolment and time zones
  - Reporting time in current deal stage
  - Custom code output doesn't reach branches or properties
  - OAuth token storage failures
  - Quote PDF layout breaks
  - Getting the quote PDF through the API

## Recurring problems (seen in at least 2 scans)

### Design manager serverless functions and Node 20 custom code are frozen
- Area: Content Hub (CMS) / Data Hub (Operations workflows) · Intensity: medium · Seen in 18 scan(s), first 2026-11-07, last 2026-12-19
- Symptom: Old CMS serverless endpoints and workflow custom code actions need migrating. Developers say testing functions inside Projects is slow (a 12-reply thread active 8 Dec).
- Root cause: Since 3 Nov 2026, HubSpot has sunset design-manager serverless functions and Node.js 20 and earlier for custom code actions. These runtimes no longer get security updates.
- Fix: Rebuild the functions as Projects-based app functions using the HubSpot CLI. In each custom code action, select the newest Node runtime and retest in a sandbox.
- Sources:
  - https://developers.hubspot.com/changelog/sunsetting-design-manager-serverless-functions-and-older-node.js-runtimes-for-custom-code-actions
  - https://community.hubspot.com/t/sunsetting-design-manager-serverless-functions-and-older-node-js-runtimes-for-custom-code-actions/163902
  - https://developers.hubspot.com/docs/cms/reference/serverless-functions/migrate-design-manager-serverless-to-projects

### Workflow enrollment, goals and new builder gaps
- Area: Marketing Hub · Intensity: high · Seen in 13 scan(s), first 2026-11-02, last 2026-12-16
- Symptom: Contacts met the criteria at different times but were never enrolled. New contacts added to a list did not enter the workflow, although a manual test works.
- Root cause: Usually one of three causes: event-based triggers don't enroll records that already met the criteria; the workflow was edited after records qualified; or re-enrollment is off. A community expert calls the last one by far the most common reason.
- Fix: Run 'Troubleshoot workflow enrollment' on the record. Compare revision history with the date it qualified. Turn on re-enrollment for the specific trigger. For records that already qualify, use 'Enroll manually' or switch to a filter-based trigger with 'Enroll existing records'.
- Sources:
  - https://community.hubspot.com/t/why-did-these-contacts-not-enroll-in-this-workflow/151163
  - https://community.hubspot.com/t/workflow-goals-kicking-contacts-out-too-early-and-what-it-did-to-our-lead-routing/162582
  - https://community.hubspot.com/t/primary-email-changes-triggers-an-added-to-segment-event/160738

### Navigation redesign, browser bugs and account lockouts
- Area: Billing/Admin · Intensity: high · Seen in 13 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: The release thread has 297 replies and about 20.7k views, and was active 18 Dec. Users complain of monochrome styling, unclear links and faded buttons. Signature HTML pasted from the signature tool won't save as the global default.
- Root cause: The UI redesign. The thread contains no official fix for the signature problem.
- Fix: Set the signature in personal email settings using the HTML editor. If it won't save, simplify to basic inline-styled tags (untested). Escalate to support with a HAR file. Tell clients HubSpot has not indicated it will undo the redesign.
- Sources:
  - https://community.hubspot.com/t/unexpected-left-menu-navigation-redesign-without-notice/163651
  - https://community.hubspot.com/t/latest-hubspot-ui-broken-on-firefox-158/162486
  - https://community.hubspot.com/t/sole-super-admin-suddenly-lost-access-to-active-hubspot-portal/160647

### API scopes, Service Keys and legacy app sunset
- Area: APIs & Integrations · Intensity: high · Seen in 12 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: Teams on v4 workflow APIs find the replacement is only in 2027-03 beta. It reaches general availability on 1 March 2027, and v4 becomes unsupported on 30 March 2027.
- Root cause: HubSpot is moving to date-based API versions. v4 becomes unsupported 30 Mar 2027. v1–v3, legacy public apps and legacy private apps follow in Sep 2027. Unsupported means no fixes or stability guarantee, not a switch-off date.
- Fix: Open Developer Home, then the tasks card, then the migrations tab. Detection uses live API calls, so old code still running gets flagged. Build against the 2027-03 beta now and check Projects vs legacy architecture. Marketplace apps on v1–v4 after Sep 2027 lose certification, and pre-Projects apps can be delisted.
- Sources:
  - https://community.hubspot.com/t/legacy-apps-and-v1-v3-apis-migrate-by-september-2027/158972
  - https://community.hubspot.com/t/hubspot-owners-api-returns-unexpected-missing-scopes-error-when-using-service-keys/163057
  - https://community.hubspot.com/t/object-tags-api-returns-403-missing-scopes-despite-granted-crm-objects-deals-write-documented-scope/161807

### CRM API write validation errors since 2026-09
- Area: APIs & Integrations · Intensity: high · Seen in 12 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: Integrations that used to create records return validation errors after moving to a newer API version.
- Root cause: From API version 2026-09, CRM writes must include the properties marked required in the object's record creation settings. The changelog was corrected 27 Oct 2026, and handling of required associations is unclear. The Claude connector also enforces conditional rules, pipeline stage validation and association label limits.
- Fix: Check the object's record creation settings for required properties. Then either send them in the payload or drop the requirement. Treat 400 validation errors as a mapping problem, not something to retry. Verify how associations are handled in the changelog post before advising.
- Sources:
  - https://community.hubspot.com/t/breaking-change-crm-api-write-validation-enforcement-starting-with-the-2026-09-api-version/155819
  - https://community.hubspot.com/t/how-are-agencies-handling-crm-api-write-validation-in-hubspot/158177
  - https://community.hubspot.com/t/breaking-change-pipeline-and-pipeline-stage-delete-endpoints-will-validate-references-by-default/153681

### AI connectors (MCP/Claude) and non-HubSpot forms
- Area: APIs & Integrations · Intensity: medium · Seen in 11 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: Users ask why the connector can't build some reports, or how to stop the AI changing records without approval.
- Root cause: The connector needs a paid Anthropic plan (Pro, Max, Team or Enterprise). It saves single-object and custom reports, but not web analytics, attribution or journey reports.
- Fix: Set write tools to Needs Approval. Have users trial it in a developer test account (Development → Testing → Test Accounts). Use the Agent CLI for bulk or repeatable jobs, and the connector for chat-based work, which uses the customer's Claude tokens.
- Sources:
  - https://community.hubspot.com/t/remote-mcp-customer-conversation-data-analysis-is-not-enabled-despite-ai-setting-enabled/163260
  - https://community.hubspot.com/t/hubspot-and-claude-integration-challange/163277
  - https://community.hubspot.com/t/non-hubspot-form-submissions-not-captured-contacts-created-as-non-marketing/161861

### Regional outages and slowness mistaken for configuration problems
- Area: Billing/Admin / CRM · Intensity: medium · Seen in 10 scan(s), first 2026-11-25, last 2026-12-19
- Symptom: Users report workflows not running and data not saving (Sep 2026 thread). The 10 Dec incident affected quotes, invoices and pages.
- Root cause: Platform incidents, not configuration errors.
- Fix: Check https://status.hubspot.com and subscribe to updates before changing any settings.
- Sources:
  - https://product.hubspot.com/blog/page/12
  - https://product.hubspot.com/blog/incident-report-july-22-2026
  - https://community.hubspot.com/t/hubspot-is-buggy-just-a-hot-mess/158397

### Starter seat caps, credits and pipeline limits
- Area: Billing/Admin · Intensity: high · Seen in 7 scan(s), first 2026-11-02, last 2026-12-07
- Symptom: Marketing email on new pricing looks '2500% more expensive' than the old 5x-sends plans. AI and usage-based features pause mid-month.
- Root cause: Two models run in parallel: Marketing Contacts with send multiples, and Seats-and-Credits, where every non-1:1 email costs credits. Workflow actions cost 3 to 0.1 credits; Breeze actions cost 10. Credits reset monthly with no rollover. Portals using only included credits pause until the reset.
- Fix: Confirm which pricing model the portal is on. In Usage & Limits > HubSpot Credits > Manage credit settings, choose auto-upgrade or pay-as-you-go and set a monthly cap. Review usage by feature and the usage log. Model workflow-heavy portals against the rate sheet before migrating.
- Sources:
  - https://community.hubspot.com/t/starter-plan-now-limited-to-5-core-seats/150600
  - https://community.hubspot.com/t/hubspot-s-starter-plan-just-got-a-whole-new-refresh-here-s-what-s-new/160355
  - https://www.reddit.com/r/hubspot/comments/1xs03kr/

### Email bounces, quarantine and open-rate collapse
- Area: Marketing Hub · Intensity: low · Seen in 7 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: Three recent threads: a valid marketing contact can't be unbounced (accepted answer, 15 Dec), a bounced email can't be unbounced, and a login verification code was never sent because of a hard bounce.
- Root cause: Probably HubSpot's permanent hard-bounce suppression. Only thread titles were seen, not the bodies.
- Fix: Use the unbounce option on the contact record where available. Login-code bounces need HubSpot support. Unverified.
- Sources:
  - https://community.hubspot.com/t/hubspot-crm-shows-unknown-user-hard-bounce-for-a-valid-email-address/163454
  - https://community.hubspot.com/t/939-contacts-quarantined-after-multiple-cancelled-email-campaigns/163380
  - https://community.hubspot.com/t/unable-to-unbounce-valid-contacts-on-hubspot-free/156514

### Breeze agent governance and credit costs
- Area: Breeze/AI · Intensity: medium · Seen in 6 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: AI features pause, or clients can't forecast what custom agents will cost.
- Root cause: Credits reset monthly without rollover. If credits run out and no packs were bought, usage-based features pause. Custom agents and agent calls from Breeze Assistant consume credits.
- Fix: Set account, feature and action-level caps under Usage & Limits. Since 16 Sep 2026, first-time credit buyers get a default cap 50% above monthly credits, with pay-as-you-go for overages. Use the agent builder's simulation mode and cost estimator before launch. Track 90th-percentile cost per run, not just the average.
- Sources:
  - https://community.hubspot.com/t/breeze-ai-assistant-anyone-have-ideas-to-make-it-read-only/161012
  - https://community.hubspot.com/t/prospecting-agent-can-we-restrict-start-outreach-to-the-contact-owner-only/162681
  - https://community.hubspot.com/t/hubspot-customer-agent-test-vs-live-behavior/160636

### Data extraction or integrations break after API sunsets
- Area: APIs & Integrations / Reporting · Intensity: medium · Seen in 6 scan(s), first 2026-11-25, last 2026-12-13
- Symptom: A property returns dates like 1970-01-19, or a warehouse or CRM-to-CRM sync suddenly fails on a missing column.
- Root cause: Deprecated properties stayed in the API with stale data or different units; hs_last_sales_activity_date is in seconds. HubSpot will delete 44 such properties starting March 30, 2027.
- Fix: Search code and sync configs for the listed names. Use replacements, e.g. hs_last_sales_activity_timestamp, hs_feedback_last_nps_rating_number, hs_lead_name, hs_type, legacy_unique_sql_id, hs_tier_points_*. Some have no replacement, e.g. currentlyinworkflow, ownername, and quote hs_template, hs_buyer_tax_id, num_notes.
- Sources:
  - https://community.hubspot.com/t/hubspot-data-extraction-issue-after-platform-changes-tables-no-longer-available/149899
  - https://developers.hubspot.com/changelog
  - https://developers.hubspot.com/changelog/pipelines-api-v1-sunset

### Platform incidents: Outlook inbox/calendar and quote templates
- Area: Sales Hub / Service Hub · Intensity: medium · Seen in 5 scan(s), first 2026-11-13, last 2026-11-22
- Symptom: Users report 'workflows not running… data not saving', plus forced re-logins and ticket pages not loading after 'Saturday's update' (29 Sep).
- Root cause: Platform incidents: 8 Sep North America outage (11:40–12:19 EDT), 11 Aug CRM record page incident, and 13 Nov M365 incident (unverified). Delayed saves aren't lost data.
- Fix: Check status.hubspot.com before troubleshooting. Don't re-run imports or bulk edits during an incident. Afterwards, review workflow action logs and re-enrol failed records.
- Sources:
  - https://status.hubspot.com/incidents/1bnzcx15m9nc
  - https://status.hubspot.com/incidents/q56kl7p6m39t
  - status.hubspot.com/incidents/q56kl7p6m39t

### Real leads silently filed in the form Spam tab
- Area: Marketing Hub · Intensity: medium · Seen in 5 scan(s), first 2026-11-16, last 2026-12-07
- Symptom: Forms keep receiving bot submissions that aren't caught or marked as spam. Contacts with alphanumeric names enroll in workflows and skew reports.
- Root cause: HubSpot's native spam filtering doesn't catch these waves of submissions.
- Fix: Layer defences: a hidden honeypot field, time-on-form and interaction checks, reCAPTCHA (Enterprise in the thread), server-side checks that reject raw POSTs, and a workflow suppression or cleanup step for junk contacts. A HubSpot spam beta was mentioned but couldn't be identified.
- Sources:
  - https://www.reddit.com/r/hubspot/comments/1xvyulj/
  - https://community.hubspot.com/t/struggling-with-ongoing-spam-submission-issues-lack-of-clarity-on-available-solutions/145280

### Revenue Hub quotes, invoices and Stripe payments
- Area: Revenue Hub · Intensity: low · Seen in 5 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: No draft invoices appeared for payments 2 and 3, and a manually created invoice came in as a draft with a $0 amount.
- Root cause: Sources contradict each other. A community answer calls it a free Commerce Hub limitation. HubSpot docs say draft invoices for future payments are created once the buyer pays. Most likely the drafts appear only after the first payment goes through HubSpot payments (unverified).
- Fix: Confirm the first payment went through HubSpot payments. Review and send draft invoices manually, because they are never sent automatically. Add line items to manually created invoices.
- Sources:
  - https://community.hubspot.com/t/customers-having-invoice-payment-issues/145989
  - https://community.hubspot.com/t/split-payment-quote-didn-t-create-future-draft-invoices-and-manual-invoice-is-0/147827
  - https://community.hubspot.com/t/how-we-prevented-deals-moving-forward-without-line-items-when-hubspot-cant-make-them-required/162570

## New this cycle

### Marketplace submission blocked at fewer than 3 active installs
- Area: APIs & Integrations · Intensity: high · Seen in 1 scan(s), first 2026-11-07, last 2026-11-07
- Symptom: Marketplace submission is blocked at 2 active installs despite 3 production customers. A Power BI vendor has been stuck since July. At least 4 threads were active Nov 4–5.
- Root cause: Since Aug 19, 2026, active installs are enforced: 3 to list, 60 to certify or recertify. Only real customer accounts with 2xx activity in the last 30 days count. Developer, test, sandbox and own accounts don't count, nor do 4xx or 5xx calls.
- Fix: Check Development › Monitoring (or Legacy Apps › Monitoring). Make sure each pilot customer's install makes successful API calls at least every 30 days. Listed apps that drop below 3 can be blocked from resubmitting.
- Sources:
  - https://community.hubspot.com/t/changes-to-marketplace-submission-flow-how-active-installs-are-determined/156427
  - https://community.hubspot.com/c/develop-build-integrate/58

### Can't build or deploy developer project on old platform versions
- Area: APIs & Integrations · Intensity: medium · Seen in 1 scan(s), first 2026-11-19, last 2026-11-19
- Symptom: Builds and deploys fail for developer projects on older platform versions.
- Root cause: Builds and deploys are blocked for platform versions 2023.1, 2023.2 and 2025.1, which run Node 18/20 without security updates. Version 2025.2 doesn't support serverless functions at all.
- Fix: Run hs project migrate, then redeploy. Projects already on 2026.03 or 2026.09 run Node 24 and don't need to migrate yet.
- Sources:
  - https://community.hubspot.com/t/sunsetting-design-manager-serverless-functions-and-older-node-js-runtimes-for-custom-code-actions/163902
  - https://developers.hubspot.com/docs/cms/start-building/features/serverless-functions/getting-started-with-serverless-functions

### Sequence sender, auto-enrolment, unenrolment and time zones
- Area: Sales Hub · Intensity: medium · Seen in 1 scan(s), first 2026-11-22, last 2026-11-22
- Symptom: These are the most-viewed sales threads: setting who a sequence comes from (~20.9k views), auto-enrolling list contacts (~16.2k), sending from co-workers' addresses, lead status triggering unenrolment, and contact time zones.
- Root cause: Sequences send from the enroller's connected inbox. Unenrolment triggers include replies, booked meetings and account-level unenrolment settings.
- Fix: Use the 'Enroll in a sequence' workflow action (Pro+) with the sender set to the contact owner or a specific user who has a connected inbox. Check sequence settings and workflows editing hs_lead_status. Fill in contact time zone, or sends fall back to the enroller's (verify).
- Sources:
  - https://community.hubspot.com/t5/CRM-Sales-Hub/ct-p/sales

### Reporting time in current deal stage
- Area: Reporting · Intensity: medium · Seen in 1 scan(s), first 2026-11-22, last 2026-11-22
- Symptom: 'Time in current deal stage' has 27 replies and ~37k views, and was still active on 9 Nov.
- Root cause: Users can't find a direct report field for time in the current deal stage.
- Fix: Use hs_v2_date_entered_<stageId>, the cumulative and latest time-in-stage properties, and hs_v2_date_entered_current_stage. Build a 'time since' calculated property or use the time-in-deal-stage report template (verify).
- Sources:
  - https://community.hubspot.com/t5/CRM-Sales-Hub/ct-p/sales

### Custom code output doesn't reach branches or properties
- Area: Data Hub/Operations · Intensity: medium · Seen in 1 scan(s), first 2026-11-28, last 2026-11-28
- Symptom: Workflows show "Action failed: Creates branches based on the missing value outcome of Custom code", or the test works but the output property never updates.
- Root cause: The output style doesn't match the runtime (return on Node ≤20, callback on Node 24), or there's a type mismatch, such as dropdown numbers arriving as strings.
- Fix: Match the output style to the runtime. Make sure output names and types match the declared Data outputs. To convert strings to numbers without code, use the Format data action and multiply by 1.
- Sources:
  - https://community.hubspot.com/t5/Data-Hub/HubSpot-Workflow-Branch-Ignoring-Custom-Code-Output/td-p/1182306
  - https://community.hubspot.com/t/custom-coded-action-in-workflow-not-updating-output-property-node-js/118550

### OAuth token storage failures
- Area: APIs & Integrations · Intensity: medium · Seen in 1 scan(s), first 2026-12-07, last 2026-12-07
- Symptom: Apps fail to store OAuth tokens as tokens grow longer.
- Root cause: Apps store tokens in fixed 512-character columns, as HubSpot previously advised. Tokens have no defined maximum size and can grow.
- Fix: Change token columns to an unbounded type such as TEXT. No action is needed if storage already has no size limit.
- Sources:
  - https://developers.hubspot.com/changelog/november-2026-rollup

### Quote PDF layout breaks
- Area: Sales Hub / Content Hub (CMS development) · Intensity: medium · Seen in 1 scan(s), first 2026-12-10, last 2026-12-10
- Symptom: Text runs outside images, tables split apart, and the PDF has unnecessary page breaks.
- Root cause: Per a community reply (not an accepted solution), the quote PDF uses the browser's print/save-to-PDF with all its limits. The template uses position: absolute to overlay text on images, which tends to break when printed.
- Fix: Researcher's advice: add an @media print stylesheet, use break-inside: avoid on tables and module wrappers, replace absolute positioning with a CSS background image and normal flow, and test in print preview. A vendor's Word-template app suggestion is a pitch, not an official fix.
- Sources:
  - https://community.hubspot.com/t/converting-quote-template-in-pdf-hubspot/143997

### Getting the quote PDF through the API
- Area: APIs & Integrations / Sales Hub · Intensity: medium · Seen in 1 scan(s), first 2026-12-10, last 2026-12-10
- Symptom: Users want to fetch the quote PDF via API. The PDF link returns 404 once the quote expires.
- Root cause: There is no dedicated PDF endpoint. Publishing a quote fills hs_pdf_download_link with a PDF URL, but users report the link expires.
- Fix: Read hs_pdf_download_link at publish time (webhook or workflow on quote status) and save a copy of the file. Don't store only the link.
- Sources:
  - https://community.hubspot.com/t5/HubSpot-Ideas/PDF-version-of-quotes-through-API/idi-p/522534
