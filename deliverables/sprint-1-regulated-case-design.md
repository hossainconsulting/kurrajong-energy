# Sprint 1 — Regulated case lifecycle, routing, business hours & SLA design

**Project:** Kurrajong Energy (fictional Australian energy retailer, 340,000 residential customers)
**Org:** Developer Edition, alias `kurrajong` (`CAN98`, `en_AU`, `AUD`, `Australia/Sydney`, `0` Accounts, `0` Cases)
**Status:** Design draft only — **no org settings, metadata, queues, rules or records changed yet.**

> **Simulation disclosure:** Target timeframes below are **fictional training SLA values** designed to exercise Salesforce Entitlements, Milestones, Business Hours and Escalation Rules. They are **not** legal advice or a claim of compliance with Australian energy regulations or ombudsman rules.

## Problem statement
Complaints arrive via phone, email and web forms into a shared inbox with no Knowledge base and ombudsman escalations tracked in spreadsheets. Stock Developer Edition Case rules still branch on US country strings, and the org only has a single 24×7 `Default` business-hours record with no holidays.

## 1. Case Support Processes & Record Types

Create **Support Processes first**, then **Record Types** (each with its own page layout/Lightning record page in later sprints):

| Record Type (`DeveloperName`) | Support Process | Status Path | Purpose |
|---|---|---|---|
| `Billing_Enquiry` | Billing Enquiry Process | `New` → `Investigating` → `Awaiting Customer` → `Resolved` → `Closed` | Meter reads, invoice explanations, payment plans |
| `Service_Fault` | Service Fault Process | `New` → `Triaged` → `Dispatched` → `Restored` → `Closed` | Power/gas outages and safety faults (24×7 clock) |
| `Regulated_Complaint` | Regulated Complaint Process | `New` → `Acknowledged` → `Under Review` → `Proposed Resolution` → `Resolved` → `Closed` | Formal customer complaints with tracked response windows |
| `Ombudsman_Escalation` | Ombudsman Escalation Process | `New` → `Intake Logged` → `Executive Review` → `External Response Sent` → `Closed` | External dispute referrals requiring senior oversight |

### Planned custom Case fields (Sprint 1–2)
- `Channel_Intake__c` (restricted picklist: `Phone`, `Email`, `Web Form`, `Ombudsman Portal`)
- `Complaint_Category__c` (restricted picklist: `Billing`, `Disconnection`, `Hardship`, `Metering`, `Fault`, `Marketing`, `Other`)
- `Hardship_Flag__c` (Checkbox — prioritises routing and excludes auto-close reminders)
- `Ombudsman_Reference__c` (Text, optional until Record Type = `Ombudsman_Escalation`)
- `Resolution_Outcome__c` (restricted picklist: `Resolved - Explanation`, `Resolved - Credit/Adjustment`, `Resolved - Fault Restored`, `Referred Externally`, `Withdrawn`, `Duplicate`)

### Planned validation rules
1. `Closure_Requires_Resolution_Outcome` — blocks closing any Kurrajong record type when `Resolution_Outcome__c` is blank.
2. `Ombudsman_Ref_Required` — requires `Ombudsman_Reference__c` before moving an `Ombudsman_Escalation` case past `Intake Logged`.

## 2. Queues & Case Assignment Rules

Replace the stock US-country Case Assignment Rule with **`Kurrajong Case Routing`** (ordered most-specific first; first match wins):

| Order | Queue | Criteria | Why |
|---|---|---|---|
| 1 | `Ombudsman_Escalations` | `RecordType.DeveloperName = "Ombudsman_Escalation"` | Highest priority; never falls into general intake |
| 2 | `Hardship_Support` | `Hardship_Flag__c = TRUE` | Specialist handling regardless of channel |
| 3 | `Faults_24x7` | `RecordType.DeveloperName = "Service_Fault"` | Safety/outage queue tied to 24×7 clock |
| 4 | `Complaints` | `RecordType.DeveloperName = "Regulated_Complaint"` | Tracked statutory-style milestone workflow |
| 5 | `Billing` | `TRUE` (fallback) | General billing and catch-all intake |

Leave **Queue Email** blank during simulation so members are notified individually without external email noise.

## 3. Dual Business Hours & Holidays model

Why two clocks are needed instead of one:

| Business Hours record | Schedule | Holidays | Used for |
|---|---|---|---|
| `Default` (existing, keep active) | 24 hours, Mon–Sun (`Australia/Sydney`) | None | `Service_Fault` outages/safety cases (cannot wait for Monday morning) |
| `Kurrajong Complaint Hours` (new) | Mon–Fri, 08:00–18:00 (`Australia/Sydney`) | NSW public holidays (loaded explicitly in Setup → Holidays) | `Regulated_Complaint`, `Ombudsman_Escalation`, `Billing_Enquiry` |

## 4. Entitlements, Milestones & Escalation (simulated SLA model)

Enable **Entitlement Management** (`Setup → Entitlement Settings`), then define three Entitlement Processes (built in Sprint 2 after Case record types & queues are verified):

| Process | Business Hours | Milestone | Target (simulated) | Warning | Violation / Escalation action |
|---|---|---|---|---|---|
| `Kurrajong Fault SLA` | `Default` (24×7) | Initial Triage | 2 hours | 1 hour | Escalate to `Faults_24x7` lead |
| `Kurrajong Complaint SLA` | `Kurrajong Complaint Hours` | Acknowledgement | 2 business days | 1 business day | Flag & escalate to `Complaints` queue |
| `Kurrajong Complaint SLA` | `Kurrajong Complaint Hours` | Substantive Resolution | 10 business days | 8 business days | Escalate to senior complaints reviewer |
| `Kurrajong Ombudsman SLA` | `Kurrajong Complaint Hours` | External Response | 5 business days | 3 business days | Escalate to `Ombudsman_Escalations` |

## Acceptance checks before calling Sprint 1 done
- [ ] All 4 Support Processes and 4 Record Types active in `kurrajong` with distinct status paths
- [ ] 5 Case queues created and `Kurrajong Case Routing` active (replacing stock US-country rules)
- [ ] `Kurrajong Complaint Hours` created in `Australia/Sydney` with NSW public holidays attached; `Default` 24×7 kept active
- [ ] Validation rules tested on synthetic Cases (one close blocked without outcome; one Ombudsman case blocked without ref)
- [ ] Routing verified with 5 synthetic Cases (1 hitting each queue) — zero real customer data
- [ ] Every change logged in `deliverables/build-log.md` with dated evidence under `evidence/`

## Open decisions for CEO before building in `kurrajong`
1. Confirm the 4 record types and 5 queues match your target Service-Con-201 walkthrough scope.
2. Confirm whether to build Sprint 1 via **metadata (`force-app/`) + `sf project deploy`** (repeatable, version-controlled) or manually in Setup.
3. Confirm whether to create NSW public holiday records for 2027 inside `Kurrajong Complaint Hours`.
