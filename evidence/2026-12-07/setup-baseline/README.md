# Kurrajong Case and support baseline

Date: 7 December 2026, Australia/Sydney.
Target: fictional Kurrajong Energy Salesforce Developer Edition, alias `kurrajong`.
Repository baseline: `e238f69f2a437db59ee6ac9626e8906e1ec4c90b`.
Requirement: Hemayet requested today's baseline findings be committed, pushed and presented in a draft PR.

## Method and identity

Codex visually reviewed screenshots supplied by Hemayet during the guided session. Hemayet operated the Salesforce UI and CLI on salesforce-dev. This is a sanitised transcription, not direct org inspection, metadata retrieval or acceptance testing by Codex. UI actions have no recorded exit status.

The terminal screenshot shows one returned row, Kurrajong Energy and Developer Edition, followed by Querying Data... done, for:

```sh
sf data query --target-org kurrajong --query "SELECT Name, OrganizationType FROM Organization"
```

The subsequent Salesforce screenshots show the Kurrajong domain. Company Information shows Australia, English (Australia) default locale, English default language, Australia/Sydney default time zone, English (Australia) - AUD currency locale and July fiscal-year start. Multiple currencies is unchecked. Observed AUD supersedes the README's historical USD finding. No currency change was performed in this session; its earlier change date and actor are unknown.

## Case schema and lifecycle

Visible fields include Account Name (`AccountId`, Lookup(Account)), Asset (`AssetId`, Lookup(Asset)), Business Hours (`BusinessHoursId`, Lookup(Business Hours)), Case Number (Auto Number), Case Origin (`Origin`, Picklist), Case Owner (`OwnerId`, Lookup(User,Group)), Case Reason (`Reason`, Picklist), Contact Name (`ContactId`, Lookup(Contact)) and Milestone Status (`MilestoneStatus`, Text(30)). This is a partial inventory, not a project-specific build claim.

Status is a picklist with four active values and zero inactive values. Label/API values are New, Working, Escalated and Closed. New is the default; only Closed has the Closed flag checked. The Status field detail shows no dependencies and no validation rules in its displayed sections; the complete Case validation-rule list was not inspected.

Case Record Types shows 0 items. Support Processes displays No Support Process specified. These observations do not establish absence of other automation or inability to use standard Case handling.

## Assignment and queues

The Standard Case Assignment Rule is active and has five visible entries, all assigning to the same pre-existing setup user (name omitted from this transcription). The Email boxes are unchecked in the entries list.

| Order | Account criteria shown |
| --- | --- |
| 1 | Billing Country equals US, USA, United States or United States of America; SLA equals Gold or Platinum; Type contains Customer |
| 2 | Same US country alternatives; SLA equals Silver or Bronze; Type contains Customer |
| 3 | Billing Country not equal to those US alternatives; SLA equals Gold or Platinum; Type contains Customer |
| 4 | Billing Country not equal to those US alternatives; SLA equals Silver or Bronze; Type contains Customer |
| 5 | Type contains Partner |

The All queues view shows No records to display. No routing test was run, no fallback behaviour was exercised and no assignment changes were made.

## Escalation baseline

The Standard Case Escalation Rule is active with eight entries. Entries 1-6 use the same US country alternatives as above: Platinum/High, Platinum/Medium or Low, Gold/High, Gold/Medium or Low, Silver, and Bronze respectively. Entries 7-8 use country not equal to those US alternatives, with Gold or Platinum and Silver or Bronze respectively.

Entry 1 detail shows Use business hours specified on the case and escalation timing When case is created. Its one visible action is at 2 Hours and 0 Minutes, assigning to and notifying the same pre-existing setup user, with Email checked and template Support: Escalated Case Notification. Other entries' actions were not inspected. These settings do not demonstrate that an escalation ran or email was delivered.

## Business hours

One Default business-hours record is listed, marked active and default, in Australia/Sydney. Detail shows 24 Hours Monday through Sunday and zero attached holidays. This does not verify which hours a particular Case uses or any regulated deadline calculation. No business-hours or holiday changes were made.

## Support Settings and auto-response

Default Case Owner and Automated Case User both point to the same pre-existing setup user. Notify Default Case Owner is unchecked. Case Creation Template is Support: Case Created (Phone Inquiries), Case Assigned Template is Support: Case Assignment Notification, and Case Close Template and Customer Feedback Survey are None.

The page displays a warning that one or more features send email and delivery fails for unverified domains. This is a displayed warning, not a verified domain diagnosis or delivery failure test.

Visible checked options include New Cases Visible in Portal, Enable suggested solutions, Send Case Notifications from System Address, Enable Case Feed Actions and Feed Items, Collapse Previous Emails in Email Feed Item Body (Salesforce Classic Console Apps), and Show Email Attachments in Case Attachments Related List. Email Feed Item Body size is 400 characters and blank lines are shown.

Visible unchecked options include Case Comment Notification to Contacts, Notify Case Owner of New Case Comments, Early Triggers Enabled, Notify Case Owners when Case Ownership Changes, Show Closed Statuses in Case Status Field, Hide Save & Close Button and Cls Links, default email templates/default handler for Email Action, Question-to-Case, Create Auto-Response Record After Customer's First Email, Rich Text for Case Comments, Unread/Read on Compact Case Feed, Show Original Case Attachments, and hiding the Make Public checkbox for community users.

Case Auto-Response Rules displays No rules specified. Email-to-Case was proposed as the next inspection, but no resulting screenshot was supplied. No message was sent or delivery test run.

## Scope and remaining verification

This session inspected baseline settings only. No records, rules, queues, processes, settings, automation or metadata were created, changed, deployed or activated. No functional, routing, escalation, email, access, Apex or regulatory acceptance tests were run. Entitlement/milestone configuration, Omni-Channel, channel intake, current licence availability and org-to-repository metadata parity remain unverified. The historical 13-account sample-data count was not rechecked and no purge was run.

The ten-sprint brief remains a simulation and planned implementation. No statutory deadline or regulatory compliance conclusion is established by this baseline.

Raw screenshots remain outside GitHub because they contain user/account identifiers and unrelated desktop content. This transcription omits usernames, emails, org/record IDs and auth information. Existing historical records are preserved. Supporting files are this note, the dated build-log entry and README correction. No metadata export or raw screenshot evidence file is claimed.

Hemayet authorised this task in chat. The session's earlier Claude-idle confirmation remains the coordination source; no live monitoring or changes to Claude work are claimed.

Documentation validation: reviewed against supplied screenshots, checked local relative evidence links and passed git diff --cached --check before commit. No Salesforce tests were run for this documentation change.

Next guided step: inspect Email-to-Case without enabling it. Establish the fictional service team's requirements and approved test scope before changing routing, hours or notification settings.
