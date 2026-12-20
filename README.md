# Kurrajong Energy Engagement

> **This is a simulation, not client work.** Kurrajong Energy Pty Ltd is a fictional company.
> This repository documents a self-directed Salesforce project built to develop
> and evidence implementation skills. No real customer data appears anywhere in it.

**Certification track:** Service Cloud Consultant (Service-Con-201)
**Salesforce org:** Developer Edition (CLI alias `kurrajong`)
**Lab:** working copy maintained on `salesforce-dev` (Ubuntu 24.04 LTS, VirtualBox VM on my own hardware). `salesforce-dev` is my role name for the Ubuntu lab.
**Scope:** 10 sprints | discovery, case lifecycle, Omni-Channel routing, entitlements and regulated milestones, Knowledge, CTI and channels, Agentforce for Service, field service basics, reporting, adoption and handover

## The brief

An Australian energy retailer with 340,000 residential customers. Complaints
arrive by phone, by email, and through a web form that lands in a shared inbox.
There is no knowledge base. Ombudsman escalations are tracked in a spreadsheet,
and regulated response deadlines are being missed.

The regulated deadlines are the point. Entitlements and milestones in this
engagement are not a dashboard nicety — missing one has an external consequence,
which is what makes the SLA design decisions real rather than academic.

## Why this is a separate engagement from Meridian

[Agentforce Meridian Care](https://github.com/hossainconsulting/agentforce-meridian-care) is also Service Cloud and Agentforce, for a warranty
service administrator. This track is deliberately kept apart: Meridian is about
deflecting phone volume with an agent, Kurrajong is about **regulated case
handling** — statutory response windows, ombudsman escalation, multi-channel
intake and knowledge. The overlap is the platform, not the problem.

## What's in here

| Folder | Contents |
|---|---|
| `force-app/` | Salesforce metadata, when committed; currently a placeholder where no configuration files are present. |
| `seed/` | Apex scripts that build the starting data, including its deliberate defects |
| `deliverables/` | The written work: design docs, SOPs, analyses, runbooks |
| `evidence/` | Before/after screenshots and test results per phase |

`deliverables/` contains the written project work. The `force-app/` placeholder
does not evidence implemented configuration; review dated deliverables and
verification records for the work actually completed.

## Progress

Baseline inspection observations are recorded in the [7 December evidence](evidence/2026-12-07/setup-baseline/README.md). No configuration changes or functional tests were performed. The ten-sprint implementation remains planned work.

Build log lives in `deliverables/build-log.md` — every change with its date,
reason, and the requirement it traces to.

## Org state

- [x] Org created and authenticated (`kurrajong`, `00DgL00000b5i4kUAA`)
- [x] Locale corrected to Australian — provisioned as US despite the signup form,
      as with every other org in this program. `Country: Australia`,
      `DefaultLocaleSidKey: en_AU`
- [x] Field Service entitlements confirmed present: Standard (10), Dispatcher (2),
      Mobile (2), Scheduling (2). Agentforce and Service User licences also active
- [x] **Currency locale observed as AUD, 7 December 2026.** Supplied Company Information shows English (Australia) - AUD, superseding the historical USD finding. The prior change date and actor are unknown. See the [dated baseline evidence](evidence/2026-12-07/setup-baseline/README.md).
- [ ] Historical August finding: 13 Salesforce sample Accounts. Current count and any purge are unverified. Assess current data and obtain scoped deletion approval before any purge. The [historical purge pattern](https://github.com/hossainconsulting/salesforce-sunrise-solar/blob/main/seed/00-purge-sample-data.apex) is a reference, not an executed Kurrajong action.

---

Built by [Hemayet Hossain](https://github.com/hossainconsulting) · Sydney, Australia
Portfolio: [portfolio.hossainconsulting.com](https://portfolio.hossainconsulting.com)

## Verified Salesforce credentials

Hemayet Hossain holds four credentials verified through Salesforce's public credential record: Salesforce Certified Agentforce Specialist, Salesforce Certified Platform Administrator II, Salesforce Certified Platform App Builder, and Salesforce Certified Platform Administrator.

[View the public Salesforce credential record](https://trailhead.salesforce.com/en/credentials/certification-detail-print/?searchString=/EMytG9drkgo/H4/0tgVITa/sw2U8vhbkvkc3jqlaJgauY5cCr+PvNo4YAw1Ki9f) · [Review the Salesforce User Lifecycle SOP](https://github.com/hossainconsulting/salesforce-user-lifecycle-sop)


## AI contributor credit

**OpenAI Codex** is credited as an AI-assisted contributor (Chief of Engineer) for authorised
repository work under Hemayet Hossain's direction. This includes assistance
with documentation and repository maintenance; implementation or validation
contributions are recorded in the relevant commits and task evidence.

**Anthropic Claude Code** is also credited as an AI-assisted contributor (Chief of Staff) for
authorised repository work under Hemayet Hossain's direction, including coding,
writing and documentation. Commits it co-authored carry a
`Co-Authored-By: Claude` trailer.

**Grok Bot** is also credited as an AI-assisted contributor (Chief of Operations) for authorised
repository work under Hemayet Hossain's direction, including day-to-day operations,
schedules, outreach, site checks and reporting.

**Google Antigravity** is also credited as an AI-assisted contributor (Chief of Platform & Integration) for authorised repository work under Hemayet Hossain's direction, including cross-VM and MCP integrations, cloud platform orchestration, browser verification, and project-based Architect skills development.

Hemayet Hossain remains the project owner and decision-maker. These credits do
not represent separate GitHub accounts or collaborator invitations, and do
not change existing authorship, licensing or project completion claims.

---

## Connect

Built by **Hemayet Hossain**, Sydney, Australia. The portfolio links self-directed projects, dated evidence and credential records. Project status is documented separately from planned scope.

[Portfolio](https://portfolio.hossainconsulting.com/?utm_source=github&utm_medium=readme&utm_campaign=kurrajong-energy) ·
[All links](https://portfolio.hossainconsulting.com/links) ·
[GitHub](https://github.com/hossainconsulting) ·
[LinkedIn](https://www.linkedin.com/company/hossain-consulting) ·
[Instagram](https://www.instagram.com/hossainconsulting/) ·
[Reddit (agency)](https://www.reddit.com/user/hossainconsulting/) ·
[Reddit (personal)](https://www.reddit.com/user/hemayetAI/)
