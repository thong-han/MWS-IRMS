# MWS IRMS — Product Requirements Document

*WerkDone context detected from input — Singapore healthcare defaults applied (PDPA, MOH/AIC, HCSA).*

**Product:** MWS IRMS — Incident Reporting & Management System (Phase 1, HealthCare Services cluster)
**Author:** Generated via PRD Generator
**Date:** 2026-06-01
**Version:** 0.1 — Draft
**Status:** For Review

Source inputs: `_shaper-summary.md`, `service-blueprint-sentinel-sre.md`, `information-architecture-irms.md`, `mvp-scope-irms.md`, kickoff transcript (26 Mar 2026), RFP Appendix A, six-framework reference.

---

## 2. Overview

MWS IRMS is a standalone, cloud-hosted incident reporting and management system for Methodist Welfare Services' HealthCare Services cluster — three nursing homes, a Senior Care Centre, Home Care & Home Hospice, and Allied Health. Frontline nurses and care staff report incidents from a mobile app that works offline on the ward; supervisors, Heads of Nursing, and clinical leadership review, investigate, and close them from a web portal. One incident record flows through a five-phase lifecycle — detect, report, assess, respond, learn — with a 72-hour statutory compliance clock running across the top. The system replaces today's mix of paper, email, and scattered systems, and exists to make the MOH/AIC 72-hour deadline for Sentinel events and Serious Reportable Events (SREs) visible, owned, and impossible to miss.

---

## 3. Problem statement

**The problem:** Incident management runs on paper, email, and verbal handoff across MWS HealthCare Services, with records scattered across Salesforce, EC-CARE, IT ticketing, Teams, email, and Excel. There is no end-to-end tracking, the 72-hour MOH/AIC notification clock for Sentinel/SRE events is tracked by no one, near-misses go under-reported, and SREs have been missed because the investigator did not recognise the criteria were met.

**Who experiences it:** Frontline nurses (SN/EN) and care associates (HCA/NA) as reporters; Nurse Managers, Heads of Nursing, and the Clinical Director as reviewers, investigators, and approvers; the Quality Executive and Group Director for oversight and audit.

**Current workaround:** Paper incident forms, hardcopy witness statements that are scanned and emailed, investigation notes in EC-CARE or Excel, corrective actions tracked informally at department level, and manual upload to the MOH SRE portal — with no central repository and no deadline tracking.

**Why this matters now:** A missed 72-hour notification is a direct regulatory breach. MWS has committed a go-live of 29 July 2026 against an issued RFP. HCSA audits pull three years of incident records on demand. MWS also intends this to be a reference implementation it can extend across the ComCare sector.

---

## 4. Goals and success metrics

| Goal | Metric | Baseline | Target | Measurement method |
|---|---|---|---|---|
| Never miss a statutory deadline | 72h Sentinel/SRE notifications submitted within deadline | Untracked today (SREs have been missed) | 100% (zero misses) | Compliance dashboard; retrospective-pilot seeded SREs |
| Catch SRE candidacy reliably | Seeded SREs correctly auto-flagged (incl. ambiguous fall-with-fracture cases) | [TBD — not currently measured] | 100% flagged before deadline | Retrospective pilot with Quality/Clinical review |
| Surface near-misses | Near-miss reports logged per month | [TBD — under-reported, exact baseline unknown] | Increase vs. baseline during pilot | Incident-type counts in IRMS |
| Reduce reporting friction | Single-entry reporting (no double-keying into EC-CARE + statement + IR) | 3 separate entries today | 1 entry in IRMS | Frontline usability test |
| Audit-ready on demand | Time to produce a 3-year HCSA-style export or MOH SRE file | Manual collation across systems | On demand from IRMS | Audit-export dry run |
| Close corrective actions on time | CAPA completed by due date; follow-ups (1wk/1mo/3mo) completed | Untracked today | [TBD — set target before sprint planning] | CAPA tracker |

Total incident volume is ~40–48 per month across the cluster (kickoff). *Success metrics with [TBD] baselines must be confirmed before sprint planning begins.*

---

## 5. Out of scope

- **AI layer** (auto-tagging, duplicate detection, RCA suggestion, chatbot, anomaly/predictive analytics) — *Reason: high effort, off the critical flow, and dependent on data volume/quality that doesn't exist yet; RFP-optional.*
- **HR/HRIQ leave auto-sync for stand-in approvers** — *Reason: integration risk against the 8-week runway; stand-in is manual at go-live.*
- **Power BI custom dashboards** — *Reason: standard dashboards + raw-data export cover go-live; custom BI is a client-built Phase 2 capability.*
- **EC-CARE / NEHR integration or prefill** — *Reason: preserves the medico-legal boundary clinical leadership requires; "report once in IRMS" solves duplication by policy. [INTEGRATION DEPENDENCY — explicitly deferred]*
- **Multi-language UI** — *Reason: not in locked scope; English-only at go-live (revisit if usability testing shows it blocks HCA/NA reporting).*
- **Anonymous reporting** — *Reason: not in locked scope; conflicts with the named-reporter audit trail until MWS sets policy.*
- **FMEA / proactive risk assessment (JCI QPS.9)** — *Reason: not in MWS's current ask; revisit at JCI accreditation prep.*

---

## 6. Users

**Frontline reporter — Staff Nurse / Enrolled Nurse / Healthcare Assistant / Nursing Aide**
- Context: on the ward, by the bedside, often on a shared device with intermittent connectivity; first to witness an incident; in home care/hospice, often lone-working in a resident's home.
- Primary job to be done: report what happened quickly and once, without leaving the floor.
- Pain point: today they write a statement, document in EC-CARE, and file a separate IR — triple entry that discourages reporting, especially of near-misses.
- Tech fluency: Low–Medium. Some staff are not English-dominant and may prefer a supervisor to report on their behalf.
- Language / accessibility: plain language required; English-only at go-live (multi-language deferred).

**Reviewer / investigator — Nurse Manager / Head of Nursing**
- Context: office-based, on the web portal; owns triage, severity classification, RCA, and the statutory clock for incidents in their centre.
- Primary job to be done: classify severity correctly, recognise SRE candidacy, and ensure the 72-hour deadline is met.
- Pain point: no deadline tracking today; SRE recognition depends on individual knowledge, and SREs have been missed.
- Tech fluency: Medium.
- Language / accessibility: English; standard medical terminology acceptable.

**Clinical oversight / quality — Clinical Director / Quality Executive**
- Context: cluster-wide oversight; closes serious incidents, reviews trends, owns audit and accreditation evidence.
- Primary job to be done: assure that serious incidents are correctly handled, statutorily reported, and auditable.
- Pain point: no cluster-wide visibility; evidence is collated manually across systems.
- Tech fluency: Medium–High.

*Deprioritised roles (secondary, not primary personas): centre admins and super-admin (configuration), HR (staff/WSH classification input). These are supported by the system but are not the primary users the design optimises for.*

---

## 7. User stories

### Frontline reporter

| # | User story | Acceptance criteria | Priority |
|---|---|---|---|
| US-01 | As a reporter, I want to report an incident on mobile even with no signal, so that I can document it without leaving the floor. | Given the device is offline / When I complete and submit a report / Then it is queued locally, I see an offline indicator, and it auto-syncs on reconnect without creating a duplicate. | Must |
| US-02 | As a reporter, I want the form to fork into client-related vs staff-related first, so that I only see the fields relevant to my incident. | Given I start a new report / When I select client-related or staff-related / Then the subsequent fields and template match that path. | Must |
| US-03 | As a reporter, I want to submit facts in SBAR without choosing a severity, so that classification is left to the reviewer. | Given I am completing a report / When I reach severity / Then no severity field is presented to me, and the record routes to a reviewer on submit. | Must |
| US-04 | As a reporter, I want a clear "final on submit" confirmation, so that I understand I cannot silently edit afterward. | Given I submit / When the record is created / Then I see a final-state confirmation and the record becomes read-only to me; corrections require reviewer rejection or an addendum. | Must |

### Reviewer / investigator

| # | User story | Acceptance criteria | Priority |
|---|---|---|---|
| US-05 | As a reviewer, I want the system to flag SRE candidacy and ask me a preventability question, so that I never miss a reportable event. | Given an incident is classified / When its type × severity meets the SRE rule and I confirm the preventability/negligence gate / Then it is marked SRE candidate and the 72h clock and MOH path are activated. | Must |
| US-06 | As a reviewer, I want a live countdown and breach alerts on every Sentinel/SRE record, so that the deadline is impossible to miss. | Given an SRE-candidate record / When the deadline approaches / Then I receive email + in-app alerts, the status chip changes to warning then error, and an explicit owner is shown. | Must |
| US-07 | As a reviewer, I want to classify on the correct matrix for the centre, so that nursing-home external reporting uses SAC and other centres use RAM. | Given an incident at a given centre and type / When I open severity / Then the applicable matrix (SAC and/or RAM) is shown per configuration, with a Serious Impairment Y/N field. | Must |
| US-08 | As a reviewer, I want to invite witnesses to submit statements they can't see each other's, so that statements stay independent. | Given an incident under investigation / When I invite a collaborator via link / Then they can submit a statement without viewing any other party's statement. | Should |
| US-09 | As a reviewer, I want to confirm the MOH submission separately from closing the incident, so that "reported to MOH" is never confused with "closed internally." | Given an SRE record / When I generate the MOH file and mark it submitted / Then submission status is tracked independently of internal lifecycle stage, and a breach alert fires if the deadline passes without confirmed submission. | Must |

### Clinical oversight / quality

| # | User story | Acceptance criteria | Priority |
|---|---|---|---|
| US-10 | As quality, I want a cluster compliance dashboard, so that I can see every open deadline and overdue/breached count at a glance. | Given I open the dashboard / When records exist / Then I see counts by status (open/closed/overdue/breached) and breakdowns by type/location/severity/centre, with the nearest-deadline records surfaced. | Must |
| US-11 | As quality, I want to export an audit pack and the MOH SRE file, so that I can respond to an HCSA audit or statutory submission on demand. | Given a date range or a record / When I export / Then I receive PDF/Excel/Word output and, for SREs, a MOH submission-format file. | Must |
| US-12 | As clinical oversight, I want committee decisions logged against the incident, so that due diligence is evidenced. | Given a committee reviews an incident / When a decision is recorded / Then it is attached as a discussion note in an append-only trail. | Should |

---

## 8. Functional requirements

There are **no external integration dependencies at go-live by design** — IRMS is standalone; MOH SRE submission is a manual export, not a live integration.

**Reporting & capture**
- FR-01: The reporter shall be able to create an incident on the mobile app, selecting client-related or staff-related first, then an incident type from the configured taxonomy.
- FR-02: The system shall capture date (mandatory), time (optional), location, affected parties, SBAR narrative, immediate remedial actions, contributing factors, NOK-communication (Y/N + notes), and attachments.
- FR-03: The system shall allow full incident entry and submission offline, queue it locally, indicate offline/sync state to the user, and auto-sync on reconnection without data loss or duplication.
- FR-04: The system shall make a submitted incident final and read-only to the reporter; corrections shall be made only via reviewer rejection-with-reason or an append-only addendum.

**Triage & severity**
- FR-05: The reviewer shall assign severity at review; the system shall not present a severity selector to the reporter.
- FR-06: The system shall present the applicable severity matrix (SAC and/or RAM) conditionally by centre type and incident type, and capture a Serious Impairment (Y/N) value.
- FR-07: The system shall auto-flag SRE candidacy from incident type × severity against the configured SRE rule table and require the reviewer to answer a preventability/negligence gate before confirming SRE status.

**Compliance clock & statutory reporting**
- FR-08: The system shall start a 72-hour compliance clock at the incident-occurrence datetime for Sentinel/SRE records and display a live countdown on the record and on a cluster compliance dashboard.
- FR-09: The system shall send email and in-app alerts as the deadline approaches and on breach, and shall display an explicit owner for each clock.
- FR-10: The system shall track statutory submission status independently of internal lifecycle stage, with states generated → uploaded → confirmed.
- FR-11: The system shall generate a MOH SRE submission-format file for download and raise a breach alert if a Sentinel/SRE record reaches the deadline without confirmed submission.

**Investigation & RCA**
- FR-12: The reviewer shall be able to perform RCA using 5-Why or Fishbone (one method, their choice), classify root cause (human/process/environment/equipment/system), and distinguish causal factors from root causes.
- FR-13: The system shall make RCA mandatory above a configured risk threshold and optional below it.
- FR-14: The reviewer shall be able to invite witnesses via an isolated link; each collaborator shall submit a statement without visibility of any other party's statement.

**CAPA & follow-up**
- FR-15: The system shall capture corrective/preventive actions with assignee, due date, status, and attachments.
- FR-16: The system shall schedule follow-up reviews at 1 week, 1 month, and 3 months post-incident and escalate overdue follow-ups.

**Approval & escalation**
- FR-17: The system shall route incidents through four approval levels (L1 RCA → L2 CAPA → L3 closure, with clinical oversight), with digital sign-off at each level.
- FR-18: The system shall auto-escalate to the next level on timeout and support a manually configured stand-in approver per level.

**Audit & reporting**
- FR-19: The system shall maintain an append-only audit trail with before/after snapshots and a per-approval digital sign-off.
- FR-20: The system shall provide dashboards (by type/location/severity/centre; open/closed/overdue/breached; recurrence and closure rates), export to PDF/Excel/Word, and a raw-data extract.
- FR-21: The system shall generate a unique case number for each incident.

**Configuration & access**
- FR-22: The administrator shall be able to configure centres, incident types and per-type questions, severity matrices, the SRE rule table, approver matrices (with stand-ins), and retention settings.
- FR-23: The system shall enforce role-based access control (reporter, reviewer, approver, quality, centre-admin, super-admin) with centre-scoped data segregation and 2FA via mobile number + OTP.
- FR-24: The system shall record affected parties as resident (name + NRIC last-4, masked), staff (name + employee ID), or other (free text), without dependency on an external resident master record.

**Notifications**
- FR-25: The system shall send email and in-app notifications on routing, deadline approach, breach, overdue follow-up, and reporter rejection/further-action requests.

---

## 9. Non-functional requirements

| Category | Requirement | Notes |
|---|---|---|
| Compliance (PDPA) | The system shall classify and handle resident name + NRIC-last-4 as PD (masked, mono font), incident narrative/injury/clinical outcome as SPD, and staff identity as PD; honour consent and retention obligations. | Mandatory. NRIC masked by default; SPD access role-gated |
| Compliance (MOH/AIC/HCSA) | The system shall support the 72h Sentinel/SRE notification obligation (CIRAS, JCI QPS.7), SAC-based external reporting for nursing homes, and HCSA evidence retrieval. | [TBD — confirm exact SRE preventability criteria with Quality/Clinical (OQ-02)] |
| Security | Role-based access control; 2FA (mobile + OTP); data encryption; session timeout and auto-logout; ISO 27001 / CSA Cyber Essentials / DPTM SS714-aligned. | RFP 1.5, 1.6.a |
| Data residency | Hosting on Singapore-based cloud (AWS Singapore, ap-southeast-1) to meet IM8 and PDPA residency. | RFP 1.6 |
| Availability | Minimum 99.5% uptime measured monthly, excluding planned maintenance. | RFP 1.9a |
| Performance | Usable on desktop and tablet; mobile reporting responsive on ward devices over intermittent connectivity. | RFP 1.6 |
| Offline | Full offline incident capture with auto-sync and no data loss or duplication; clear offline/sync indication. | RFP 1.8 |
| Scalability | Multi-site deployment with per-site roles, data segregation, and onboarding of new centres without major redevelopment. | RFP 1.9b |
| Accessibility | WCAG 2.2-aligned; plain language on frontline reporting screens for non-English-dominant staff. | English-only UI at go-live |
| Data retention | Configurable retention, default ≥3 years from audit date; legal hold; archive-to-MWS on schedule, never silent auto-purge. | [TBD — resolve RFP 10-year vs kickoff 3-year-from-audit conflict (OQ-07)] |
| Audit / chain of evidence | Append-only, tamper-evident audit records with before/after snapshots. | ISO 27035, CIRAS |
| Support SLA | Helpdesk response <30 min (critical) / <1 business day (non-critical); resolution <4h (critical) / <3 days (non-critical). | RFP 1.7 |
| Data ownership | MWS retains full ownership of all data, reports, and configurations; deliverables licensed perpetually and royalty-free to MWS. | RFP 1.10 |

---

## 10. Open questions and assumptions log

| # | Type | Description | Owner | Due by |
|---|---|---|---|---|
| OQ-01 | Open question | Confirm the 72h clock starts at incident-occurrence datetime, and how a late-discovered event already past deadline is handled. Confirm the PDPC data-breach 72h-from-assessment clock is a separate regime for cyber incidents only. | Dr Irwin / Gen Z | Sentinel-event walkthrough (pre-pilot) |
| OQ-02 | Open question | Exact incident-type × severity × preventability thresholds for the SRE auto-flag rule table. | Quality / Clinical | Business-process mapping |
| OQ-03 | Open question | At which RAM/SAC level does full RCA become mandatory vs preliminary? | MWS SOP | Config sign-off |
| OQ-04 | Open question | Rule for approver conflict when the same person is L1 and L2 (deputising then approving own work). | Approver-matrix exercise | Config sign-off |
| OQ-05 | Open question | Reporter account scope — can HCAs/NAs report directly, or only via EN/SN? (~700 accounts.) | MWS internal policy | Config sign-off |
| OQ-06 | Open question | Ownership and review cadence for the manually maintained approver matrix (no HR sync). | MWS admin SOP | Go-live readiness |
| OQ-07 | Open question | Resolve the data-retention conflict: RFP 10-year minimum vs kickoff 3-year-from-audit + archive. | Dr Raymond / Doris / WerkDone contract | Before UAT |
| AS-01 | Assumption | Tech stack defaults to Next.js 15 + Supabase + Vercel Singapore region. | WerkDone engineering | Confirm at architecture spec |
| AS-02 | Assumption | The RFP Appendix A timeline (Jan–Apr 2026, go-live 31 Mar) is obsolete; the operative go-live is 29 Jul 2026 per kickoff. | WerkDone PM | Confirm in writing |
| AS-03 | Assumption | The product's existing demoed lifecycle covers most requirements; only the four identified build gaps (offline sync, SRE preventability gate, 72h clock with separate submission status, MOH file + submission tracking) are net-new. | WerkDone PM / engineering | Fit-gap analysis |
| AS-04 | Assumption | Resident identity is captured as free text + NRIC-last-4, with no maintained resident master and no EC-CARE/Salesforce lookup. | MWS / WerkDone | Config sign-off |

*This section is mandatory and is not empty by design.*
