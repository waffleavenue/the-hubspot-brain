# Community hot topics (auto-updated pulse)

Last scan: 2026-12-28. This file is rewritten every three days by 040data's research job: it scans the HubSpot Community boards, the developer changelog, product updates and the open web, clusters what people currently struggle with, and keeps clusters that recur across scans. Treat it as a live troubleshooting index, not as the canonical product reference (that lives in the other references).

How to use it: when a user describes a problem, scan the cluster names below first. If one matches, lead with its root cause and fix, cite the source thread, and still verify against the user's portal (tier, permissions, exact property names) before promising the fix works.

## Contents

- Recurring problems (seen in at least 2 scans)
  - Design manager serverless functions and Node 20 custom code are frozen
  - API scopes, Service Keys and legacy app sunset
  - Navigation redesign, browser bugs and account lockouts
  - Workflow enrollment, goals and new builder gaps
  - CRM API write validation errors since 2026-09
  - Regional outages and slowness mistaken for configuration problems
  - AI connectors (MCP/Claude) and non-HubSpot forms
  - Email bounces, quarantine and open-rate collapse
  - Data extraction or integrations break after API sunsets
  - Starter seat caps, credits and pipeline limits
  - Breeze agent governance and credit costs
  - Platform incidents: Outlook inbox/calendar and quote templates
  - Real leads silently filed in the form Spam tab
  - Revenue Hub quotes, invoices and Stripe payments
- New this cycle
  - Can't build or deploy developer project on old platform versions
  - Sequence sender, auto-enrolment, unenrolment and time zones
  - Reporting time in current deal stage
  - Custom code output doesn't reach branches or properties
  - OAuth token storage failures
  - Quote PDF layout breaks
  - Getting the quote PDF through the API
  - "CRM not linked" pop-up keeps appearing

## Recurring problems (seen in at least 2 scans)

### Design manager serverless functions and Node 20 custom code are frozen
- Area: Content Hub (CMS) / Data Hub (Operations workflows) · Intensity: high · Seen in 24 scan(s), first 2026-11-07, last 2026-12-28
- Symptom: Website forms and widgets that call /_hcms/api/ use a function that can no longer be edited. These calls will fail from 1 Feb 2027.
- Root cause: Design manager serverless functions run on Node 18/20, which HubSpot can't upgrade. No new functions since 3 Nov 2026, no edits since 17 Nov, and they stop running on 1 Feb 2027.
- Fix: Rebuild each function in a developer project on platform 2026.09 (2026.03 also works; both run Node 24). Update every template, module and setting to call /hs/serverless/. Avoid 2025.2 (no serverless) and 2025.1 (sunset). Projects on 2023.1, 2023.2 or 2025.1 can't build: run hs project migrate, then redeploy. The migration guide includes an AI agent prompt.
- Sources:
  - https://developers.hubspot.com/changelog/sunsetting-design-manager-serverless-functions-and-older-node.js-runtimes-for-custom-code-actions
  - https://community.hubspot.com/t/sunsetting-design-manager-serverless-functions-and-older-node-js-runtimes-for-custom-code-actions/163902
  - https://developers.hubspot.com/docs/cms/reference/serverless-functions/migrate-design-manager-serverless-to-projects

### API scopes, Service Keys and legacy app sunset
- Area: APIs & Integrations · Intensity: high · Seen in 16 scan(s), first 2026-11-02, last 2026-12-28
- Symptom: Teams are unsure which API version to target and which deadline applies.
- Root cause: There are two deadlines: v4 APIs lose support on 30 Mar 2027, and v1–v3 APIs plus legacy public and private apps face enforcement in September 2027. It's unclear which date applies to marketplace apps that depend on v4-only endpoints (e.g. /content/api/v4/custom-widgets). The versioned workflows API is still in early beta.
- Fix: Migrate straight to date-based versioning (e.g. /crm/properties/2026-09/...), not via v3 or v4. Use the Developer Home 'apps use APIs becoming unsupported' card; it detects calls at runtime, so it may flag endpoints already removed from code. Marketplace certification requires date-based APIs and the Projects architecture.
- Sources:
  - https://community.hubspot.com/t/legacy-apps-and-v1-v3-apis-migrate-by-september-2027/158972
  - https://community.hubspot.com/t/hubspot-owners-api-returns-unexpected-missing-scopes-error-when-using-service-keys/163057
  - https://community.hubspot.com/t/object-tags-api-returns-403-missing-scopes-despite-granted-crm-objects-deals-write-documented-scope/161807

### Navigation redesign, browser bugs and account lockouts
- Area: Billing/Admin · Intensity: high · Seen in 15 scan(s), first 2026-11-02, last 2026-12-25
- Symptom: Users say the grayscale UI is hard to read, strains their eyes and has no opt-out. Overdue-task red is too pale to notice. The thread has about 297 replies and 20.7k views and was still active on Dec 18.
- Root cause: The new visual theme was first optional, then forced on everyone. In September 2026 HubSpot staff confirmed there is 'no option to switch back'. Dark mode, more themes and full accessibility are promised but undated. The launch date is unclear: a linked AMA URL says September 2025.
- Fix: No setting reverts the old look. Use browser zoom or OS high-contrast settings. Have users vote on the 'Night mode' idea. Accept HubSpot's Product feedback calls for vocal clients. Expect a deeper staged redesign over the six months after June 2026. Don't quote a launch date.
- Sources:
  - https://community.hubspot.com/t/unexpected-left-menu-navigation-redesign-without-notice/163651
  - https://community.hubspot.com/t/latest-hubspot-ui-broken-on-firefox-158/162486
  - https://community.hubspot.com/t/sole-super-admin-suddenly-lost-access-to-active-hubspot-portal/160647

### Workflow enrollment, goals and new builder gaps
- Area: Marketing Hub · Intensity: high · Seen in 13 scan(s), first 2026-11-02, last 2026-12-16
- Symptom: Contacts met the criteria at different times but were never enrolled. New contacts added to a list did not enter the workflow, although a manual test works.
- Root cause: Usually one of three causes: event-based triggers don't enroll records that already met the criteria; the workflow was edited after records qualified; or re-enrollment is off. A community expert calls the last one by far the most common reason.
- Fix: Run 'Troubleshoot workflow enrollment' on the record. Compare revision history with the date it qualified. Turn on re-enrollment for the specific trigger. For records that already qualify, use 'Enroll manually' or switch to a filter-based trigger with 'Enroll existing records'.
- Sources:
  - https://community.hubspot.com/t/why-did-these-contacts-not-enroll-in-this-workflow/151163
  - https://community.hubspot.com/t/workflow-goals-kicking-contacts-out-too-early-and-what-it-did-to-our-lead-routing/162582
  - https://community.hubspot.com/t/primary-email-changes-triggers-an-added-to-segment-event/160738

### CRM API write validation errors since 2026-09
- Area: APIs & Integrations · Intensity: low · Seen in 13 scan(s), first 2026-11-02, last 2026-12-22
- Symptom: Create requests return 400 errors after an integration moves to the 2026-09 API version.
- Root cause: Starting with 2026-09, API writes enforce the required properties set in Record Creation Settings. Detail on required associations was cut off. Only a changelog listing summary was seen.
- Fix: Before upgrading, compare create payloads with the portal's required fields (Settings → Objects → [object] → Record creation) and watch for 400 errors after the upgrade. Read the full post before giving firm guidance.
- Sources:
  - https://community.hubspot.com/t/breaking-change-crm-api-write-validation-enforcement-starting-with-the-2026-09-api-version/155819
  - https://community.hubspot.com/t/how-are-agencies-handling-crm-api-write-validation-in-hubspot/158177
  - https://community.hubspot.com/t/breaking-change-pipeline-and-pipeline-stage-delete-endpoints-will-validate-references-by-default/153681

### Regional outages and slowness mistaken for configuration problems
- Area: Billing/Admin / CRM · Intensity: medium · Seen in 12 scan(s), first 2026-11-25, last 2026-12-28
- Symptom: Workflows appear not to run, and users suspect HubSpot is down.
- Root cause: Usually the cause is enrollment trigger or re-enrollment settings. Occasionally it is a real platform incident.
- Fix: Check status.hubspot.com first; email status notifications are now available. Then review enrollment triggers and re-enrollment settings, and check the contact's enrollment history.
- Sources:
  - https://product.hubspot.com/blog/page/12
  - https://product.hubspot.com/blog/incident-report-july-22-2026
  - https://community.hubspot.com/t/hubspot-is-buggy-just-a-hot-mess/158397

### AI connectors (MCP/Claude) and non-HubSpot forms
- Area: APIs & Integrations · Intensity: medium · Seen in 11 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: Users ask why the connector can't build some reports, or how to stop the AI changing records without approval.
- Root cause: The connector needs a paid Anthropic plan (Pro, Max, Team or Enterprise). It saves single-object and custom reports, but not web analytics, attribution or journey reports.
- Fix: Set write tools to Needs Approval. Have users trial it in a developer test account (Development → Testing → Test Accounts). Use the Agent CLI for bulk or repeatable jobs, and the connector for chat-based work, which uses the customer's Claude tokens.
- Sources:
  - https://community.hubspot.com/t/remote-mcp-customer-conversation-data-analysis-is-not-enabled-despite-ai-setting-enabled/163260
  - https://community.hubspot.com/t/hubspot-and-claude-integration-challange/163277
  - https://community.hubspot.com/t/non-hubspot-form-submissions-not-captured-contacts-created-as-non-marketing/161861

### Email bounces, quarantine and open-rate collapse
- Area: Marketing Hub · Intensity: medium · Seen in 9 scan(s), first 2026-11-02, last 2026-12-28
- Symptom: Email open rates drop sharply with no changes made. A December thread (title only) reports a drop in Gmail/Workspace opens on free accounts since July 2026.
- Root cause: HubSpot staff say there is no HubSpot-wide deliverability issue. Pixel blocking and Apple privacy features make opens unreliable. Unverified: one user said opens and clicks won't be tracked in Italy and France from 1 July 2026.
- Fix: Report on clicks, replies and conversions instead of opens. Check status.hubspot.com. Verify sender authentication in Settings → Domains & URLs. Confirm the Italy/France tracking claim before advising EU clients.
- Sources:
  - https://community.hubspot.com/t/hubspot-crm-shows-unknown-user-hard-bounce-for-a-valid-email-address/163454
  - https://community.hubspot.com/t/939-contacts-quarantined-after-multiple-cancelled-email-campaigns/163380
  - https://community.hubspot.com/t/unable-to-unbounce-valid-contacts-on-hubspot-free/156514

### Data extraction or integrations break after API sunsets
- Area: APIs & Integrations / Reporting · Intensity: medium · Seen in 9 scan(s), first 2026-11-25, last 2026-12-28
- Symptom: API requests that name sunset properties may error, and strict warehouse or CRM-to-CRM syncs may fail.
- Root cause: From 30 Mar 2027 HubSpot deletes 44 sunset properties from the API. These include currentlyinworkflow, ownername, hs_feedback_last_nps_rating, hs_lead_title, marketing email hs_email_type, ticket hs_*_visitor_message_sentiment, quote hs_template/hs_proposal_*/num_notes and partner tier-point fields.
- Fix: Search code and sync configs for these properties and remove the references. Use replacements where they exist: hs_feedback_last_nps_rating_number, hs_lead_name, hs_type.
- Sources:
  - https://community.hubspot.com/t/hubspot-data-extraction-issue-after-platform-changes-tables-no-longer-available/149899
  - https://developers.hubspot.com/changelog
  - https://developers.hubspot.com/changelog/pipelines-api-v1-sunset

### Starter seat caps, credits and pipeline limits
- Area: Billing/Admin · Intensity: low · Seen in 8 scan(s), first 2026-11-02, last 2026-12-22
- Symptom: On Dec 21 (11:11–14:00 UTC), AI Growth bundle Starter buyers couldn't sign up for or redeem the ChatGPT Business offer (feed only). Monthly buyers expect a free seat they don't get, and AI usage raises bills.
- Root cause: The bundle is for new customers only (65% off annual, 50% off monthly). The ChatGPT Business buy-one-get-one-free offer requires annual billing. Starter includes 500 credits a month, and AI features and agents use credits, with extra credits purchasable.
- Fix: Confirm the client is a new customer on annual billing before promising the offer. Retry redemption and open a ticket if it still fails. Set credit usage monitoring and spending limits before enabling agents. Quote the ad spend match as $500 from October onward ($750 until Sept 30).
- Sources:
  - https://community.hubspot.com/t/starter-plan-now-limited-to-5-core-seats/150600
  - https://community.hubspot.com/t/hubspot-s-starter-plan-just-got-a-whole-new-refresh-here-s-what-s-new/160355
  - https://www.reddit.com/r/hubspot/comments/1xs03kr/

### Breeze agent governance and credit costs
- Area: Breeze/AI · Intensity: medium · Seen in 6 scan(s), first 2026-11-02, last 2026-12-19
- Symptom: AI features pause, or clients can't forecast what custom agents will cost.
- Root cause: Credits reset monthly without rollover. If credits run out and no packs were bought, usage-based features pause. Custom agents and agent calls from Breeze Assistant consume credits.
- Fix: Set account, feature and action-level caps under Usage & Limits. Since 16 Sep 2026, first-time credit buyers get a default cap 50% above monthly credits, with pay-as-you-go for overages. Use the agent builder's simulation mode and cost estimator before launch. Track 90th-percentile cost per run, not just the average.
- Sources:
  - https://community.hubspot.com/t/breeze-ai-assistant-anyone-have-ideas-to-make-it-read-only/161012
  - https://community.hubspot.com/t/prospecting-agent-can-we-restrict-start-outreach-to-the-contact-owner-only/162681
  - https://community.hubspot.com/t/hubspot-customer-agent-test-vs-live-behavior/160636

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

### "CRM not linked" pop-up keeps appearing
- Area: Billing/Admin / APIs & Integrations · Intensity: medium · Seen in 1 scan(s), first 2026-12-10, last 2026-12-10
- Symptom: Several users on one team repeatedly get a "CRM not linked" prompt while the status page shows all systems working.
- Root cause: Unknown. The thread has no accepted solution.
- Fix: Steps suggested in the thread, which didn't work for the poster: check Settings > Integrations > Connected Apps for disconnected or expired apps, reconnect email/calendar, clear cache and try incognito. Escalate to support.
- Sources:
  - https://community.hubspot.com/t/im-getting-this-prompt-crm-not-linked-again-and-again-how-to-fix-this/156065
