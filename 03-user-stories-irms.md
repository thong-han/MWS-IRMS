Product: MWS IRMS — Incident Reporting & Management System
Workflow: Client-related Sentinel/SRE incident lifecycle (detect → report → assess → respond → learn)
Version: 1.0 — Draft
Prepared by: Product (via User Story Creator skill)
Date: 2026-06-01
Actors: Frontline reporter (SN/EN, HCA/NA); Reviewer/Investigator (Nurse Manager, Head of Nursing); Approver (HON, Clinical Director); Quality Executive; Clinical Director (oversight); Centre Admin / Super Admin
Domain context: Singapore healthcare / ILTC (PDPA, MOH/AIC CIRAS, HCSA, JCI)

---

## Assumptions

1. Authenticated user accounts with role-based access already exist (2FA via mobile + OTP). Affects all epics.
2. Centre, incident-type taxonomy, severity matrices (SAC/RAM), the SRE rule table, and approver matrices are configured before stories execute (config is a prerequisite, not part of these stories). Affects Epics 2–5.
3. The SRE rule table includes an investigator preventability/negligence gate (OQ-02). Affects Story 2.2.
4. The 72h clock starts at incident-occurrence datetime (OQ-01, pending confirmation). Affects Epic 3.
5. Resident identity is free text + NRIC-last-4 with no resident master / no EC-CARE lookup. Affects Story 1.2.

---

## Epic 1: Frontline incident reporting

> **Epic goal:** Enable frontline staff to report an incident quickly, once, from a mobile device that works offline.

##### Story 1.1: Offline report with auto-sync

```
STORY 1.1: Offline report with auto-sync
Epic: Frontline incident reporting
─────────────────────────────────────────

USER STORY
As a frontline nurse, I want to complete and submit an incident report with no network signal,
so that I can document what happened without leaving the ward or losing my work.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall allow full incident entry and submission while offline.
2. The system shall queue offline submissions locally and display a persistent offline indicator.
3. The system shall auto-sync queued submissions on reconnection without data loss.
4. If a queued submission has already synced, the system shall not create a duplicate record.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given the device is offline, When I complete and submit a report, Then it is saved locally and an offline indicator is shown.
- Given a queued offline report, When connectivity is restored, Then it syncs automatically and I receive a "synced" confirmation.
- Given a report that already synced, When the device retries on reconnect, Then no duplicate record is created (idempotent sync).
- Given a partially completed report, When I lose connection mid-entry, Then my entered data is retained locally.

─────────────────────────────────────────
SUCCESS METRICS
[ ] 100% of offline submissions sync on reconnection with zero data loss
[ ] 0 duplicate records produced across offline/online sync in the retrospective pilot

─────────────────────────────────────────
DEPENDENCIES
- Data: authenticated reporter account with centre assignment
- System: mobile app with local store + sync engine
- Prior story: none

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Sync must be idempotent (client-generated submission UUID). This is a genuine build gap — not in the demoed product. PDPA: local store on-device must be encrypted; clear on successful sync.
```

##### Story 1.2: Client/staff fork and structured SBAR capture

```
STORY 1.2: Client/staff fork and structured SBAR capture
Epic: Frontline incident reporting
─────────────────────────────────────────

USER STORY
As a frontline nurse, I want the form to fork into client-related or staff-related first and then
guide me through SBAR, so that I only fill in fields relevant to my incident.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall require selection of client-related or staff-related before any other field.
2. The system shall present the incident-type taxonomy and per-type questions for the chosen path.
3. The system shall capture date (mandatory), time (optional), location, affected parties, SBAR narrative, immediate remedial actions, contributing factors, NOK-communication (Y/N + notes), and attachments.
4. The system shall record affected parties as resident (name + NRIC-last-4), staff (name + employee ID), or other (free text).
5. If the date field is empty, the system shall block submission and show a validation message.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given I start a new report, When I select the client/staff path, Then the subsequent fields and template match that path.
- Given I select resident as an affected party, When I enter identity, Then I capture free-text name plus NRIC-last-4 displayed masked in mono font; no resident master lookup is required.
- Given I leave the mandatory date empty, When I attempt to submit, Then submission is blocked with a clear validation message.
- Given the staff-related path, When I proceed, Then the WSH/staff template and questions are shown instead of the client template.

─────────────────────────────────────────
SUCCESS METRICS
[ ] Form validation prevents submission when the mandatory date is empty (100%)
[ ] Reporter never sees a severity selector (0 occurrences)

─────────────────────────────────────────
DEPENDENCIES
- Data: configured taxonomy, per-type questions, NOK/affected-party kinds
- System: form engine with conditional logic
- Prior story: 1.1 (offline capture applies to the same form)

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
PDPA: NRIC stored masked only (last-4); never full NRIC. Resident name is free text (no EC-CARE/Salesforce dependency). IPSG-2: identify by name + NRIC, never face ID.
```

##### Story 1.3: Final-on-submit with no retrospective edit

```
STORY 1.3: Final-on-submit with no retrospective edit
Epic: Frontline incident reporting
─────────────────────────────────────────

USER STORY
As a frontline nurse, I want a clear confirmation that my report is final on submit,
so that I understand the chain of evidence and how corrections are handled.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall make a submitted report immutable and read-only to the reporter.
2. The system shall route the submitted record to a reviewer.
3. The system shall allow corrections only via reviewer rejection-with-reason or an append-only addendum.
4. The system shall support save-as-draft before submission, but not edit-after-submit.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given I submit a report, When the record is created, Then I see a final-state confirmation and can no longer edit it.
- Given a reviewer rejects my report with a reason, When I open it, Then I see the reason and can resubmit a corrected version (new version, original retained).
- Given I need to add information after submission, When I add it, Then it is recorded as a dated addendum, not an edit to the original.

─────────────────────────────────────────
SUCCESS METRICS
[ ] 0 in-place edits to submitted reports (all changes are addenda or rejections)
[ ] 100% of rejections carry a reason string

─────────────────────────────────────────
DEPENDENCIES
- Data: reviewer assignment via routing
- System: append-only audit store
- Prior story: 1.2

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Medico-legal requirement (Dr Irwin/Leong): retrospective edits are frowned upon in sentinel-event investigations. ISO 27035 chain of evidence. Audit trail captures submit, reject, addendum events.
```

---

## Epic 2: Triage, severity & SRE detection

> **Epic goal:** Enable reviewers to classify severity on the correct matrix and reliably catch SRE candidacy.

##### Story 2.1: Conditional SAC/RAM severity classification

```
STORY 2.1: Conditional SAC/RAM severity classification
Epic: Triage, severity & SRE detection
─────────────────────────────────────────

USER STORY
As a Nurse Manager, I want to classify severity on the matrix that applies to this centre and
incident type, so that nursing-home external reporting uses SAC and other centres use RAM.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall present the applicable severity matrix (SAC and/or RAM) conditionally by centre type and incident type.
2. The system shall require a Serious Impairment (Y/N) value.
3. The system shall set severity at review only; the reporter shall never set severity.
4. If both SAC and RAM apply to a record, the system shall capture both classifications distinctly.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an incident at a nursing home with a clinical type, When I open severity, Then the SAC matrix is shown (and RAM if configured for internal tracking).
- Given an incident at a Senior Care Centre or HCHH, When I open severity, Then the RAM matrix is shown.
- Given a non-clinical incident (e.g. fraud, fire), When I classify, Then SAC is not offered and RAM is used.
- Given I classify, When I save, Then a Serious Impairment Y/N value is required before proceeding.

─────────────────────────────────────────
SUCCESS METRICS
[ ] Correct matrix shown for 100% of configured centre × type combinations
[ ] Serious Impairment captured on 100% of classified records

─────────────────────────────────────────
DEPENDENCIES
- Data: configured SAC/RAM matrices, centre × type rules
- System: configuration service
- Prior story: 1.3 (record submitted)

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
SAC drives nursing-home external (MOH) reporting; RAM is internal. Both views may coexist for one nursing-home record (kickoff). Classification (NP) is bound to SPD incident data — role-gate access.
```

##### Story 2.2: SRE auto-flag with preventability gate

```
STORY 2.2: SRE auto-flag with preventability gate
Epic: Triage, severity & SRE detection
─────────────────────────────────────────

USER STORY
As a reviewer, I want the system to flag SRE candidacy and require me to answer a preventability
question, so that I never miss a reportable event and never over-report a non-preventable one.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall evaluate incident type × severity against the configured SRE rule table.
2. If the rule matches, the system shall mark the record SRE-candidate and prompt the reviewer.
3. The system shall require the reviewer to answer a preventability/negligence/pathological-factor gate before confirming or dismissing SRE status.
4. If the reviewer confirms SRE, the system shall activate the 72h clock and the MOH submission path.
5. If the reviewer dismisses SRE candidacy, the system shall record the reason in the audit trail.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given a fall classified with serious injury, When the SRE rule matches, Then the record is flagged SRE-candidate and I am prompted with the preventability gate.
- Given a fall-with-fracture that I assess as non-preventable (no clinical negligence), When I answer the gate, Then SRE status is not confirmed and the dismissal reason is logged.
- Given I confirm SRE, When I save, Then the 72h clock and MOH path activate immediately.
- Given the rule does not match, When I classify, Then no SRE prompt appears (but I may still escalate manually).

─────────────────────────────────────────
SUCCESS METRICS
[ ] 100% of seeded SREs (incl. ambiguous fall-with-fracture cases) correctly flagged in the pilot
[ ] Every SRE confirm/dismiss carries a logged preventability answer

─────────────────────────────────────────
DEPENDENCIES
- Data: SRE rule table (OQ-02) with preventability gate
- System: rule engine; clock service (Epic 3)
- Prior story: 2.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
RISKIEST ASSUMPTION. Type × severity alone is insufficient — clinicians confirmed preventability/negligence decides SRE status. OQ-02 must lock the rule table before config freeze. CIRAS, JCI QPS.7.
```

---

## Epic 3: 72-hour compliance clock & statutory reporting

> **Epic goal:** Make the MOH/AIC 72-hour deadline visible, owned, and impossible to miss, with submission tracked separately from internal closure.

##### Story 3.1: Live 72h countdown with owner and alerts

```
STORY 3.1: Live 72h countdown with owner and alerts
Epic: 72-hour compliance clock & statutory reporting
─────────────────────────────────────────

USER STORY
As a reviewer, I want a live countdown and escalating alerts on every Sentinel/SRE record,
so that the statutory deadline is impossible to miss.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall start a 72h clock at the incident-occurrence datetime for Sentinel/SRE records.
2. The system shall display a live countdown on the record and on a cluster compliance dashboard.
3. The system shall assign an explicit owner to each clock.
4. The system shall send email and in-app alerts as the deadline approaches and on breach.
5. The system shall change the status indicator to a warning state near the deadline and an error state on breach.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an SRE-candidate record, When it is confirmed, Then a countdown from incident-occurrence datetime is shown with an explicit owner.
- Given the deadline is approaching, When the configured threshold is reached, Then the owner receives email + in-app alerts and the chip turns to warning.
- Given the deadline passes without confirmed submission, When the clock breaches, Then the chip turns to error and a breach alert fires.
- Given an incident discovered after the fact, When it is logged already past deadline, Then the system flags it as past-deadline-on-entry [TBD — handling per OQ-01].

─────────────────────────────────────────
SUCCESS METRICS
[ ] Zero missed 72h deadlines across seeded SREs in the pilot
[ ] Nearest-deadline record findable in ≤2 clicks from the dashboard

─────────────────────────────────────────
DEPENDENCIES
- Data: confirmed clock-start rule (OQ-01)
- System: clock service, notification engine
- Prior story: 2.2

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Build gap. The clinical SRE clock is distinct from the PDPC data-breach 72h-from-assessment clock (cyber only). CIRAS, JCI QPS.7.
```

##### Story 3.2: MOH submission tracked separately from closure

```
STORY 3.2: MOH submission tracked separately from closure
Epic: 72-hour compliance clock & statutory reporting
─────────────────────────────────────────

USER STORY
As a reviewer, I want to generate the MOH submission file and track submission status separately
from internal closure, so that "reported to MOH" is never confused with "closed internally."

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall generate a MOH SRE submission-format file for download.
2. The system shall track submission status (generated → uploaded → confirmed) independently of internal lifecycle stage.
3. The system shall raise a breach alert if a Sentinel/SRE record reaches the deadline without confirmed submission.
4. The system shall allow an incident to be internally open while statutorily submitted, and vice versa.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an SRE record, When I generate the MOH file, Then submission status becomes "generated" while the incident stage is unchanged.
- Given I have uploaded the file to the MOH portal, When I mark it submitted, Then submission status becomes "confirmed" independently of internal closure.
- Given the deadline passes with submission status not "confirmed", When the clock breaches, Then a breach alert fires regardless of internal stage.
- Given an incident is internally closed, When submission is still unconfirmed, Then the record still shows an outstanding statutory obligation.

─────────────────────────────────────────
SUCCESS METRICS
[ ] Submission status and internal stage are independently settable (100%)
[ ] Breach alert fires for any unconfirmed submission at deadline (100%)

─────────────────────────────────────────
DEPENDENCIES
- Data: MOH submission-format template
- System: export engine; clock service (Story 3.1)
- Prior story: 3.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Build gap and core design principle. MOH submission is a MANUAL upload (no live integration) — the system tracks the human step. "Reported ≠ notified" is the central blueprint gap.
```

---

## Epic 4: Investigation & RCA

> **Epic goal:** Enable structured root-cause analysis with independent witness statements.

##### Story 4.1: RCA with 5-Why or Fishbone and causal-vs-root distinction

```
STORY 4.1: RCA with 5-Why or Fishbone and causal-vs-root distinction
Epic: Investigation & RCA
─────────────────────────────────────────

USER STORY
As a reviewer, I want to run RCA using 5-Why or Fishbone and distinguish causal factors from root
causes, so that corrective actions target the system, not the individual.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall let the reviewer choose 5-Why or Fishbone (one method per incident).
2. The system shall classify root cause as human, process, environment, equipment, or system.
3. The system shall capture causal factors distinctly from root causes.
4. The system shall make RCA mandatory above a configured risk threshold and optional below it.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an incident under investigation, When I begin RCA, Then I select one method (5-Why or Fishbone) and complete it.
- Given a record above the configured risk threshold, When I attempt to proceed without RCA, Then the system blocks progression.
- Given a record below the threshold, When I proceed, Then RCA is optional.
- Given I complete RCA, When I save, Then causal factors and root causes are stored as distinct fields.

─────────────────────────────────────────
SUCCESS METRICS
[ ] RCA completed for 100% of records above the risk threshold
[ ] Root-cause category recorded on 100% of completed RCAs

─────────────────────────────────────────
DEPENDENCIES
- Data: configured RCA risk threshold (OQ-03)
- System: RCA module (largely exists in demoed product)
- Prior story: 2.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
RCA² causal-vs-root distinction; system-level (not individual-blame) actions. OQ-03 sets the mandatory threshold.
```

##### Story 4.2: Isolated witness statements

```
STORY 4.2: Isolated witness statements
Epic: Investigation & RCA
─────────────────────────────────────────

USER STORY
As a reviewer, I want to invite witnesses to submit statements they cannot see each other's,
so that statements stay independent and medico-legally sound.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The reviewer shall be able to invite collaborators to an incident via an isolated link.
2. Each collaborator shall submit a statement without visibility of any other party's statement.
3. The system shall restrict collaborator access to the statement-entry screen only.
4. The system shall record each statement with submitter identity and timestamp.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an incident under investigation, When I invite a witness via link, Then they can submit a statement.
- Given multiple witnesses are invited, When one submits, Then no witness can view another's statement.
- Given a collaborator opens their link, When they access the incident, Then they see only the statement screen, not the full record.
- Given a statement is submitted, When I review it, Then submitter identity and timestamp are recorded.

─────────────────────────────────────────
SUCCESS METRICS
[ ] 0 cross-visibility of witness statements between collaborators
[ ] 100% of statements carry submitter identity + timestamp

─────────────────────────────────────────
DEPENDENCIES
- Data: incident under investigation
- System: scoped access control for collaborator links
- Prior story: 4.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Build gap — the demoed product showed shared discussion notes only. Dr Irwin/Leong required isolation. PDPA: statement text is PD treated as SPD (may contain clinical detail).
```

---

## Epic 5: Actions, approvals & escalation

> **Epic goal:** Track corrective actions to completion and route the record through a four-level approval chain that never stalls.

##### Story 5.1: CAPA with scheduled follow-up reviews

```
STORY 5.1: CAPA with scheduled follow-up reviews
Epic: Actions, approvals & escalation
─────────────────────────────────────────

USER STORY
As a Head of Nursing, I want to assign corrective/preventive actions with due dates and schedule
1-week, 1-month, and 3-month follow-ups, so that actions are tracked to completion and effectiveness.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall capture corrective/preventive actions with assignee, due date, status, and attachments.
2. The system shall schedule follow-up reviews at 1 week, 1 month, and 3 months post-incident.
3. The system shall escalate overdue follow-ups.
4. If an action is overdue, the system shall notify the assignee and the next approval level.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given an investigation is complete, When I define an action, Then I set assignee, due date, status, and attachments.
- Given an action exists, When time elapses, Then follow-up reviews are scheduled at 1wk/1mo/3mo and appear in the owner's queue.
- Given a follow-up is overdue, When the due date passes, Then the assignee and next level are notified.
- Given a follow-up is completed, When I record the outcome, Then effectiveness is captured for trend reporting.

─────────────────────────────────────────
SUCCESS METRICS
[ ] CAPA on-time closure rate tracked and reportable
[ ] 1wk/1mo/3mo follow-ups auto-scheduled for 100% of qualifying incidents

─────────────────────────────────────────
DEPENDENCIES
- Data: completed RCA (Story 4.1)
- System: scheduler, notification engine
- Prior story: 4.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Appendix A requires 1wk/1mo/3mo reviews + overdue escalation. RCA² action-quality (system-level, not blame).
```

##### Story 5.2: Four-level approval with auto-escalation and manual stand-in

```
STORY 5.2: Four-level approval with auto-escalation and manual stand-in
Epic: Actions, approvals & escalation
─────────────────────────────────────────

USER STORY
As an approver, I want the record to route through four approval levels with auto-escalation on
timeout and a configurable stand-in, so that incidents never stall when someone is on leave.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall route incidents through four levels (L1 RCA → L2 CAPA → L3 closure, with clinical oversight).
2. The system shall require a digital sign-off at each level.
3. The system shall auto-escalate to the next level on timeout.
4. The system shall support a manually configured stand-in approver per level.
5. If the same person occupies two consecutive levels, the system shall apply the configured approver-conflict rule [TBD — OQ-04].

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given a record at L1, When the level approves, Then it routes to L2 with a recorded digital sign-off.
- Given an approver does not act within the configured time, When the timeout elapses, Then the record auto-escalates to the next level and a notification is sent.
- Given an approver is on leave, When a stand-in is configured, Then the stand-in receives the approval task.
- Given the same person is L1 and L2 (deputising), When they reach L2, Then the approver-conflict rule is applied [TBD — OQ-04].

─────────────────────────────────────────
SUCCESS METRICS
[ ] 0 records stalled at an unattended level beyond the timeout
[ ] 100% of approvals carry a digital sign-off

─────────────────────────────────────────
DEPENDENCIES
- Data: approver matrix per centre/level with stand-ins (OQ-06)
- System: workflow/escalation engine
- Prior story: 5.1

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Stand-in is MANUAL (no HR sync) — stale-chain risk (OQ-06). Approver-conflict rule unresolved (OQ-04). Digital sign-off feeds the append-only audit trail.
```

---

## Epic 6: Audit, reporting & configuration

> **Epic goal:** Provide an append-only evidence trail, the dashboards and exports MWS needs, and the configuration that drives the whole system.

##### Story 6.1: Compliance dashboard and audit export

```
STORY 6.1: Compliance dashboard and audit export
Epic: Audit, reporting & configuration
─────────────────────────────────────────

USER STORY
As a Quality Executive, I want a cluster compliance dashboard and on-demand exports, so that I can
monitor every open deadline and respond to an HCSA audit or MOH submission immediately.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall display counts by status (open/closed/overdue/breached) and breakdowns by type/location/severity/centre.
2. The system shall surface the nearest-deadline records.
3. The system shall export records to PDF, Excel, and Word, and generate the MOH SRE file.
4. The system shall provide a raw-data extract.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given records exist, When I open the dashboard, Then I see status counts and breakdowns and the nearest-deadline records.
- Given a date range, When I export an audit pack, Then I receive PDF/Excel/Word output.
- Given an SRE record, When I export, Then a MOH submission-format file is produced.
- Given a 3-year audit request, When I export by date range, Then all records in range are included.

─────────────────────────────────────────
SUCCESS METRICS
[ ] Audit pack and MOH file produced on demand (no manual collation)
[ ] Dashboard reflects status changes in near real time

─────────────────────────────────────────
DEPENDENCIES
- Data: incident records with status and severity
- System: dashboard + export engine
- Prior story: Epics 1–5 produce the data

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
Standard dashboard only; Power BI is out of scope (raw extract supports client-built BI later). PDPA: exports honour masking and export-role restrictions (NRIC never exported in full).
```

##### Story 6.2: Append-only audit trail with digital sign-off

```
STORY 6.2: Append-only audit trail with digital sign-off
Epic: Audit, reporting & configuration
─────────────────────────────────────────

USER STORY
As a Clinical Director, I want an append-only audit trail with before/after snapshots and per-approval
sign-off, so that the chain of evidence holds up under a medico-legal review.

─────────────────────────────────────────
FUNCTIONAL REQUIREMENTS
1. The system shall maintain an append-only audit trail of all create, classify, investigate, approve, and close events.
2. The system shall record before/after snapshots for changes.
3. The system shall capture a digital sign-off at each approval level.
4. The system shall log committee decisions as discussion-note attachments.

─────────────────────────────────────────
ACCEPTANCE CRITERIA
- Given any state change, When it occurs, Then an immutable audit entry with actor, action, timestamp, and before/after is written.
- Given an approval, When the approver signs off, Then a digital sign-off is recorded against the level.
- Given a committee reviews an incident, When a decision is logged, Then it is attached as a discussion note in the append-only trail.
- Given an attempt to alter an audit entry, When it is made, Then the system prevents modification.

─────────────────────────────────────────
SUCCESS METRICS
[ ] 0 audit entries modifiable after write
[ ] 100% of approvals carry a digital sign-off

─────────────────────────────────────────
DEPENDENCIES
- Data: events from Epics 1–5
- System: append-only audit store
- Prior story: 5.2

─────────────────────────────────────────
TECHNICAL / COMPLIANCE NOTES
ISO 27035 chain of evidence; CIRAS; JCI. Audit fields IMMUTABLE. Committee-decision trail (Sister Tad) is due-diligence evidence.
```

---

## Out of scope

| Item | Reason out of scope | Revisit trigger |
|---|---|---|
| AI auto-tagging / duplicate detection / RCA suggestion / chatbot / predictive | Off critical flow; needs data volume/quality not yet present | After pilot proves reporting volume + field-level data quality |
| HR/HRIQ leave auto-sync for stand-ins | Integration risk vs 8-week runway; manual at go-live | When manual matrix staleness causes a missed routing in production |
| Power BI custom dashboards | Standard dashboard + raw extract cover go-live | When a QI project needs stratification the standard dashboard cannot do |
| EC-CARE / NEHR integration or prefill | Medico-legal boundary; integration risk | If "report once" causes unacceptable double-keying AND boundary resolved |
| Multi-language UI | Not in locked scope; English-only at go-live | If frontline usability test shows English-only blocks HCA/NA reporting |
| Anonymous reporting | Conflicts with named-reporter audit trail | When MWS sets an anonymous-reporting policy |

---

## Open questions

| # | Question | Owner | Blocking which story? |
|---|---|---|---|
| 1 | Confirm 72h clock-start (incident occurrence) and late-discovery handling. | Clinical (Dr Irwin/Gen Z) | 3.1 |
| 2 | Lock the SRE rule table incl. the preventability/negligence gate thresholds. | Quality/Clinical | 2.2 |
| 3 | Set the RAM/SAC level at which full RCA becomes mandatory. | MWS SOP | 4.1 |
| 4 | Define the approver-conflict rule when L1 = L2 (deputising). | Approver-matrix exercise | 5.2 |
| 5 | Confirm reporter account scope — can HCAs/NAs report directly? (~700 accounts) | MWS policy | 1.1, 1.2 |
| 6 | Confirm ownership + review cadence of the manual approver matrix (no HR sync). | MWS admin SOP | 5.2 |
| 7 | Resolve retention conflict: RFP 10-year vs kickoff 3-year-from-audit. | Dr Raymond / Doris / WerkDone | 6.1, 6.2 |
