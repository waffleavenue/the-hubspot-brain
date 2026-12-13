# The HubSpot Brain

**A free Claude skill that turns Claude into a HubSpot senior consultant, technical consultant and HubL developer in one.**

It knows the hubs, tiers and limits, the CRM data model, workflows, the HubSpot API and integrations, HubL/CMS development, and how to run audits and migrations. Every three days a research job refreshes it with the problems HubSpot users are running into right now and with the latest API changes.

[**Website and download**](https://040data.com/hubspot-brain/?utm_source=github&utm_medium=readme&utm_campaign=hubspot-brain) · [Changelog](skills/the-hubspot-brain/CHANGELOG.md) · [License: CC BY 4.0](LICENSE)

---

## What it does

| Role | Typical requests |
|---|---|
| Senior consultant | Portal audits, hub and tier choice, migration and integration roadmaps, governance, reporting architecture |
| Technical consultant | Custom objects vs. deals, associations, lifecycle and lead status design, workflow debugging, imports, dedupe, API, webhooks, ERP/Salesforce sync |
| HubL / CMS developer | Themes, modules, `fields.json`, HubDB, serverless functions, HubSpot CLI and projects, UI extensions |
| Marketing, sales and service expert | Lead scoring, nurturing, attribution, deliverability, sequences, Service Hub, Breeze agents |

Answers follow a consultant's standard: it asks only the questions that change the answer, offers options with their trade-offs, then commits to a recommendation. It flags anything that re-enrolls contacts, sends email or cannot be undone, and puts "as of <month year>" next to every price or limit.

## What's inside

```
skills/the-hubspot-brain/
├── SKILL.md                     # role routing, working method, answer formats
├── references/
│   ├── hubs-and-features.md               # hubs, tiers, limits, pricing logic, Breeze
│   ├── data-model-and-automation.md       # objects, associations, properties, workflows
│   ├── platform-api-and-integrations.md   # API, OAuth, webhooks, sync patterns
│   ├── hubl-and-cms-development.md        # HubL, modules, HubDB, CLI, UI extensions
│   ├── consulting-playbooks.md            # audits, migrations, onboarding, governance
│   ├── marketing-playbooks.md             # scoring, nurturing, attribution, deliverability
│   └── community-hot-topics.md            # live troubleshooting index, refreshed every 3 days
└── evals/                       # test cases with graders
```

About 3,700 lines of curated reference material. Claude loads it only when a request needs it.

## Install

**Claude Code (plugin marketplace)**

```
/plugin marketplace add waffleavenue/the-hubspot-brain
/plugin install the-hubspot-brain@040data
```

**Claude Code (manual)**

```bash
git clone https://github.com/waffleavenue/the-hubspot-brain.git
cp -r the-hubspot-brain/skills/the-hubspot-brain ~/.claude/skills/
```

**Any agent that supports Agent Skills (Claude Code, Cursor, Codex and others)**

```bash
npx skills add waffleavenue/the-hubspot-brain
```

**Claude.ai / Claude Desktop**

Download the `.skill` package from [040data.com/hubspot-brain](https://040data.com/hubspot-brain/?utm_source=github&utm_medium=readme&utm_campaign=hubspot-brain-install), then upload it under *Settings → Capabilities → Skills*.

**Staying current:** `git pull`, or `/plugin marketplace update 040data`.

## Try it

- "Our workflow doesn't enroll contacts that were created via import. Why?"
- "Should we model subscriptions as a custom object or as deals? We're on Sales Hub Pro."
- "Build a HubL module that lists partners from a HubDB table, filterable by industry."
- "Design the sync rules between HubSpot and our ERP. Who owns which field?"
- "Run a quick audit checklist for a 40k-contact Marketing Hub Pro portal."

## How it stays fresh

- **Pulse update (every 3 days, automatic):** A research job scans the HubSpot Community, the developer changelog and product updates. It clusters recurring problems with root cause and fix into `community-hot-topics.md` and logs market changes for review. Each run is a patch release (`1.1.x`).
- **Core update (manual):** Changes to the stable references are reviewed by hand and released as minor versions.

## Evaluation

The `evals/` folder contains six real-world cases (ERP sync conflicts, HubDB modules, tier upgrades, workflow enrollment, lifecycle design, custom object vs. deal), each with assertion-based graders. In the first evaluation round, answers written with the skill passed every assertion. Answers without it passed 92.5%.

## About

Built and maintained by [040data.com](https://040data.com/?utm_source=github&utm_medium=readme&utm_campaign=hubspot-brain-about).

Found an error or a HubSpot change it misses? [Open an issue](../../issues). Corrections from practitioners are very welcome.

## License

[CC BY 4.0](LICENSE). You may use, share and adapt it, commercially too, with attribution: "The HubSpot Brain by 040data.com, https://040data.com/hubspot-brain/".

HubSpot, HubL, HubDB and Breeze are trademarks of HubSpot, Inc. This project is independent and not affiliated with or endorsed by HubSpot, Inc.
