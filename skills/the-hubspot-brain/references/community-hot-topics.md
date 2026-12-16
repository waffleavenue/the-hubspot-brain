# Community hot topics (auto-updated pulse)

Last scan: 2026-12-16. This file is rewritten every three days by 040data's research job: it scans the HubSpot Community boards, the developer changelog, product updates and the open web, clusters what people currently struggle with, and keeps clusters that recur across scans. Treat it as a live troubleshooting index, not as the canonical product reference (that lives in the other references).

How to use it: when a user describes a problem, scan the cluster names below first. If one matches, lead with its root cause and fix, cite the source thread, and still verify against the user's portal (tier, permissions, exact property names) before promising the fix works.

## Contents

- Recurring problems (seen in at least 2 scans)
  - Design manager serverless functions and Node 20 custom code are frozen
  - Workflow enrollment, goals and new builder gaps
  - API scopes, Service Keys and legacy app sunset
  - CRM API write validation errors since 2026-09
  - Navigation redesign, browser bugs and account lockouts
  - AI connectors (MCP/Claude) and non-HubSpot forms
  - Regional outages and slowness mistaken for configuration problems
  - Starter seat caps, credits and pipeline limits
  - Email bounces, quarantine and open-rate collapse
  - Data extraction or integrations break after API sunsets
  - Breeze agent governance and credit costs
  - Platform incidents: Outlook inbox/calendar and quote templates
  - Real leads silently filed in the form Spam tab
  - Merged records get a new ID and break integrations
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
- Area: Content Hub (CMS) / Data Hub (Operations workflows) · Intensity: medium · Seen in 17 scan(s), first 2026-11-07, last 2026-12-16
- Symptom: /_hcms/api/ endpoints will fail, and callback-style workflow custom code will break.
- Root cause: Old Node.js runtimes no longer get security updates, so HubSpot is retiring design manager serverless functions and old custom code runtimes.
- Fix: Rebuild functions in a developer project: URL becomes /hs/serverless/<path>; add *-hsmeta.json with type app-function (replaces serverless.json); use async exports.main(context); read secrets via config.secretKeys and process.env (context.secrets is gone); use PRIVATE_APP_ACCESS_TOKEN; update templates calling old URLs. Node 24 has no callbacks.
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

### API scopes, Service Keys and legacy app sunset
- Area: APIs & Integrations · Intensity: high · Seen in 11 scan(s), first 2026-11-02, last 2026-12-16
- Symptom: Dates in the developer account's Migrations tab don't match the changelog, and some replacement endpoints are missing.
- Root cause: HubSpot sources conflict: v4 is March 30, 2027 in the changelog but March 1 in a Migrations tab; v1-v3 is 'September 2027' vs September 1. Some legacy CMS endpoints (e.g. /content/api/v2/pages/{id} for preview_key) lack documented replacements until the March 2027 release.
- Fix: Plan to the earlier date and use the 2026-09 GA endpoints now. Detection is based on runtime calls, so old calls are flagged even after code changes. Unsupported does not mean switched off, but there are no fixes or stability guarantees.
- Sources:
  - https://community.hubspot.com/t/legacy-apps-and-v1-v3-apis-migrate-by-september-2027/158972
  - https://community.hubspot.com/t/hubspot-owners-api-returns-unexpected-missing-scopes-error-when-using-service-keys/163057
  - https://community.hubspot.com/t/object-tags-api-returns-403-missing-scopes-despite-granted-crm-objects-deals-write-documented-scope/161807

### CRM API write validation errors since 2026-09
- Area: APIs & Integrations · Intensity: medium · Seen in 11 scan(s), first 2026-11-02, last 2026-12-04
- Symptom: Create and update calls that used to work now fail validation after moving to the 2026-09 API version.
- Root cause: From API version 2026-09, writes must include the required properties set in Record Creation Settings. The post was corrected Oct 27, 2026. The note on required associations was cut off, so read the full post.
- Fix: List the required properties per object in Settings and send them in every POST/PATCH. Alternatively, relax the requirements for integration-created records.
- Sources:
  - https://community.hubspot.com/t/breaking-change-crm-api-write-validation-enforcement-starting-with-the-2026-09-api-version/155819
  - https://community.hubspot.com/t/how-are-agencies-handling-crm-api-write-validation-in-hubspot/158177
  - https://community.hubspot.com/t/breaking-change-pipeline-and-pipeline-stage-delete-endpoints-will-validate-references-by-default/153681

### Navigation redesign, browser bugs and account lockouts
- Area: Billing/Admin · Intensity: low · Seen in 11 scan(s), first 2026-11-02, last 2026-12-04
- Symptom: After setting up a passkey, login still demands an SMS code, or the passkey isn't recognised.
- Root cause: Passkey or 2FA setup problems at login. No specific cause was identified.
- Fix: Sign in with Google SSO if linked, or use an authenticator app. Have a super admin reset the user's 2FA. Don't repeat the community advice to turn 2FA off; it's poor security practice.
- Sources:
  - https://community.hubspot.com/t/unexpected-left-menu-navigation-redesign-without-notice/163651
  - https://community.hubspot.com/t/latest-hubspot-ui-broken-on-firefox-158/162486
  - https://community.hubspot.com/t/sole-super-admin-suddenly-lost-access-to-active-hubspot-portal/160647

### AI connectors (MCP/Claude) and non-HubSpot forms
- Area: APIs & Integrations · Intensity: medium · Seen in 10 scan(s), first 2026-11-02, last 2026-12-13
- Symptom: The remote MCP server (mcp.hubspot.com) rejects the token, and isUserLevel is false.
- Root cause: The app was uploaded with hs project upload without a user-level app config, or the token wasn't issued through the authorization-code flow. In the 2026-03 and 2026-09 OAuth APIs, access tokens last only 30 minutes.
- Fix: Add src/app/user-level-app-hsmeta.json (fix from HubSpot support). Have a person approve the app through the authorization-code flow. Refresh tokens based on expires_in, since a 401 is not a reliable signal. Send OAuth parameters in the request body to /oauth/2026-03/token, not in query strings.
- Sources:
  - https://community.hubspot.com/t/remote-mcp-customer-conversation-data-analysis-is-not-enabled-despite-ai-setting-enabled/163260
  - https://community.hubspot.com/t/hubspot-and-claude-integration-challange/163277
  - https://community.hubspot.com/t/non-hubspot-form-submissions-not-captured-contacts-created-as-non-marketing/161861

### Regional outages and slowness mistaken for configuration problems
- Area: Billing/Admin / CRM · Intensity: medium · Seen in 9 scan(s), first 2026-11-25, last 2026-12-16
- Symptom: Users report workflows not running and data not saving, calling HubSpot 'a hot mess'.
- Root cause: Platform incidents. Dec 7 from 15:54 ET: a bad configuration change hit commerce tools in North America. Dec 8, 06:28-07:51 ET: CRM Search was down for Europe-hosted accounts only.
- Fix: Before debugging, check status.hubspot.com/history and the client's data hosting region.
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
- Area: Marketing Hub · Intensity: medium · Seen in 6 scan(s), first 2026-11-02, last 2026-12-16
- Symptom: Valid Microsoft 365 recipients hard-bounce on 1:1 or CC emails sent from HubSpot.
- Root cause: Exchange Online rejects messages with more than 250 MIME body parts (554 5.3.4 Content conversion). Long quoted threads, signatures and forwards reach the limit, and HubSpot records the rejection as a hard bounce.
- Fix: Unbounce the contact (only a temporary fix). Start fresh threads instead of replying down long chains, and trim quoted history and signature images. The recipient's Exchange admin should review transport and MIME settings.
- Sources:
  - https://community.hubspot.com/t/hubspot-crm-shows-unknown-user-hard-bounce-for-a-valid-email-address/163454
  - https://community.hubspot.com/t/939-contacts-quarantined-after-multiple-cancelled-email-campaigns/163380
  - https://community.hubspot.com/t/unable-to-unbounce-valid-contacts-on-hubspot-free/156514

### Data extraction or integrations break after API sunsets
- Area: APIs & Integrations / Reporting · Intensity: medium · Seen in 6 scan(s), first 2026-11-25, last 2026-12-13
- Symptom: A property returns dates like 1970-01-19, or a warehouse or CRM-to-CRM sync suddenly fails on a missing column.
- Root cause: Deprecated properties stayed in the API with stale data or different units; hs_last_sales_activity_date is in seconds. HubSpot will delete 44 such properties starting March 30, 2027.
- Fix: Search code and sync configs for the listed names. Use replacements, e.g. hs_last_sales_activity_timestamp, hs_feedback_last_nps_rating_number, hs_lead_name, hs_type, legacy_unique_sql_id, hs_tier_points_*. Some have no replacement, e.g. currentlyinworkflow, ownername, and quote hs_template, hs_buyer_tax_id, num_notes.
- Sources:
  - https://community.hubspot.com/t/hubspot-data-extraction-issue-after-platform-changes-tables-no-longer-available/149899
  - https://developers.hubspot.com/changelog
  - https://developers.hubspot.com/changelog/pipelines-api-v1-sunset

### Breeze agent governance and credit costs
- Area: Breeze/AI · Intensity: medium · Seen in 5 scan(s), first 2026-11-02, last 2026-12-01
- Symptom: Surprise HubSpot Credits use from agents and Breeze Assistant. Customers ask what a custom agent will cost.
- Root cause: Custom agents are available from Starter up and use credits. First-time buyers get a default cap 50% above monthly credits, with pay-as-you-go overages from Sep 16, 2026. Credit setting changes apply next period if credits were already used.
- Fix: Set account-, feature- and action-level limits in Usage & Limits. Set run limits on custom agents and estimate credits in simulation mode. Use Customer Agent batch testing, which uses no credits.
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

### Merged records get a new ID and break integrations
- Area: CRM / APIs & Integrations · Intensity: high · Seen in 4 scan(s), first 2026-11-25, last 2026-12-04
- Symptom: "Merging contacts now creates a NEW ID?" External systems lose track of the record, and webhooks fire "object created" for what is really the same record.
- Root cause: HubSpot currently gives the merged record a brand-new ID; old IDs redirect. A 2026 community answer claiming companies keep the primary ID conflicts with the official changelog. Trust the changelog.
- Fix: Use the Merged [record] IDs property ("is known" filter) for merge history. Opt into the beta at /crm/2027-03-beta/objects/{objectType}/merge. Detect merges via mergedObjectIds on the merge event, not by looking for a new third ID. The primary ID is kept for everyone from Mar 1, 2027.
- Sources:
  - https://community.hubspot.com/t/merging-contacts-now-creates-a-new-id/143711
  - https://knowledge.hubspot.com/records/merge-records
  - https://community.hubspot.com/t5/CRM/Merging-Company-or-Contacts-Forces-New-Record-ID-for-Resulting/m-p/1153551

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
