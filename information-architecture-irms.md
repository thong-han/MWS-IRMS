# MWS IRMS — Information Architecture

**Stage 2 (Shape) · Information Architecture · v1.0 · 2026-06-01**
Source: `service-blueprint-sentinel-sre.md`, `_shaper-summary.md`, kickoff transcript, RFP Appendix A.

---

## Structuring decision: two shells, not one

The kickoff was explicit — the reporter sees a different experience from the reviewer, on two separate links ("your reporter will only see that blocking… so it's two separate links, basically"). The IA reflects this as **two navigation models**:

- **Reporter app (mobile, offline-capable)** — frontline nurses / care staff. Minimal, task-first: report, then track. No dashboards, no review surfaces, sees only their own submissions.
- **Review portal (web)** — reviewers, investigators, approvers, quality, admins. Role-scoped; the management surface where triage, the 72h clock, RCA, CAPA, approvals, and audit live.

Navigation is organised by **task** (report → review → investigate → act → close → monitor → audit → configure), not by org hierarchy. The NM → HON → Clinical Director → Group Director chain is *routing*, and it lives in the approver-matrix configuration — not in the nav.

---

## 1. Sitemap

### Reporter app (mobile)

| Level | ID | Label | Parent | Nav type | Notes |
|---|---|---|---|---|---|
| 1 | R | Reporter app (mobile) | — | Global | Role: reporter (SN/EN, HCA/NA). Offline-capable shell |
| 2 | R.1 | Home | R | Global | Profile + centre + employee ID; two shortcuts (new / track); sync-state banner |
| 2 | R.2 | Report an incident | R | Global | Client-related vs staff-related fork → type → SBAR → submit (final). Queues offline, auto-syncs |
| 2 | R.3 | My incidents | R | Global | Own submissions only; filter/search by status; read-only after submit |
| 2 | R.U | Notifications · Profile · Help | R | Utility | Alerts (further-action requests, rejections), logout, training videos, offline/sync indicator |

### Review portal (web)

| Level | ID | Label | Parent | Nav type | Notes |
|---|---|---|---|---|---|
| 1 | P | Review portal (web) | — | Global | Roles: reviewer/investigator, approver, quality, centre-admin, super-admin |
| 2 | P.1 | Dashboard | P | Global | Compliance + operational at-a-glance; live 72h board; open/closed/overdue/breached; by type/location/severity/centre |
| 2 | P.2 | Incidents | P | Global | The worklist/queue; filter by status/centre/type/severity; opens the incident record |
| 3 | P.2.1 | Incident record | P.2 | Local | Single record; lifecycle tabs below (local nav, not deep hierarchy) |
| 4 | P.2.1.a | Overview | P.2.1 | Local | StageChip (lifecycle) + StatusChip (clock); summary; approval-chain + escalation status |
| 4 | P.2.1.b | Report | P.2.1 | Local | Reporter submission, SBAR, affected parties, attachments — **read-only, final** |
| 4 | P.2.1.c | Severity | P.2.1 | Local | SAC/RAM (conditional by centre + incident type); Serious Impairment Y/N; SRE candidacy flag + preventability gate |
| 4 | P.2.1.d | 72h reporting | P.2.1 | Local | **Conditional — shown only for Sentinel/SRE**; countdown, owner, submission status (separate from closure), MOH file |
| 4 | P.2.1.e | Investigation | P.2.1 | Local | RCA (5-Why / Fishbone), root-cause classification, causal-vs-root; witness statements via isolated link |
| 4 | P.2.1.f | Actions | P.2.1 | Local | CAPA (assignee/due/status); 1wk/1mo/3mo follow-up reviews; overdue escalation |
| 4 | P.2.1.g | Notes & audit | P.2.1 | Local | Discussion notes (committee decisions + attachments); append-only audit trail; export PDF/Excel/Word |
| 2 | P.3 | Statutory reporting | P | Global | 72h Sentinel/SRE worklist; submission status; generate MOH SRE file; breach alerts. **≤1 click from anywhere** |
| 2 | P.4 | Reports & trends | P | Global | Analytics beyond the home dashboard: trend / recurrence / closure rates; export; scheduled reports |
| 2 | P.5 | Configuration | P | Global (admin) | Admin only; sub-sections below |
| 3 | P.5.1 | Centres | P.5 | Local | Centre list; centre-scoped data segregation |
| 3 | P.5.2 | Incident types & questions | P.5 | Local | Taxonomy + per-type configurable questions |
| 3 | P.5.3 | Severity matrices | P.5 | Local | SAC + RAM definitions; conditional rules by centre + type |
| 3 | P.5.4 | SRE rule table | P.5 | Local | Type × severity × preventability thresholds (OQ-2) |
| 3 | P.5.5 | Approval workflow | P.5 | Local | Approver matrix per centre/level + stand-in approvers (manual) |
| 3 | P.5.6 | Users & roles | P.5 | Local | RBAC: reporter / reviewer / approver / quality / admin / super-admin |
| 3 | P.5.7 | Retention | P.5 | Local | Default 3yr-from-audit; legal hold; archive-not-purge schedule |
| 2 | P.U | Notifications · Account · Help | P | Utility | Email + in-app alerts; profile/2FA; help & training |

**Depth note:** the incident-record tabs sit at level 4 but are *local tab nav within one record*, reachable in 2 clicks (Incidents → record → tab) — within the ≤3-click findability rule. They are not buried hierarchy.

### Sitemap diagrams (Mermaid, FigJam-ready)

```mermaid
graph LR
  Reporter["Reporter app (mobile)"] --> Home
  Reporter --> Report["Report an incident"]
  Reporter --> Track["My incidents"]
```

```mermaid
graph LR
  Portal["Review portal (web)"] --> Dashboard
  Portal --> Incidents
  Portal --> Statutory["Statutory reporting"]
  Portal --> Reports["Reports & trends"]
  Portal --> Config["Configuration"]
  Incidents --> Record["Incident record"]
  Record --> Overview
  Record --> ReportTab["Report"]
  Record --> Severity
  Record --> Clock["72h reporting"]
  Record --> Investigation
  Record --> Actions
  Record --> Audit["Notes & audit"]
  Config --> Centres
  Config --> Types["Incident types & questions"]
  Config --> Matrices["Severity matrices"]
  Config --> SRE["SRE rule table"]
  Config --> Approvals["Approval workflow"]
  Config --> Users["Users & roles"]
  Config --> Retention
```

---

## 2. Navigation model

### Reporter app (mobile)
- **Global nav:** Home, Report an incident, My incidents — a flat 3-item structure (likely a bottom tab bar). Nothing deeper; speed and low friction are the point (the under-reporting fix).
- **Utility:** notifications (further-action / rejection alerts), profile + logout, help/training, and a persistent **sync-state indicator** (offline banner + "synced" confirmation per RFP 1.8).
- **Contextual:** a "further action needed" notification deep-links the reporter to their submitted record (read-only) when a reviewer rejects or requests more info.
- **Wayfinding:** after submit, a clear final-state confirmation ("submitted — final") prevents the reporter expecting to edit.

### Review portal (web)
- **Global nav (left sidebar):** Dashboard · Incidents · Statutory reporting · Reports & trends · Configuration (admin-only, hidden for non-admins).
- **Local nav (within an incident record):** the 7 lifecycle tabs (Overview → Report → Severity → 72h reporting [conditional] → Investigation → Actions → Notes & audit). Tabs gate by stage but remain visible for wayfinding; the 72h tab only appears once the record is flagged Sentinel/SRE (no empty tab on minor incidents).
- **Utility:** notifications, account/2FA, help.
- **Contextual links:** Dashboard 72h widget and Statutory-reporting rows deep-link straight into a record's **72h reporting** tab; an overdue follow-up notification deep-links to the **Actions** tab; an escalation alert deep-links to **Overview** (approval chain).
- **Wayfinding:** breadcrumb (Incidents › INC-#### › tab) + the StageChip/StatusChip pair on every record so the user always knows lifecycle stage *and* clock state.

**Gap flagged:** Configuration is deep (7 sub-sections) and admin-only — it needs its own in-section local nav (sidebar within Config), or admins get lost. Don't rely on global nav alone there.

---

## 3. Taxonomy & label review

Labels lock to MWS's own vocabulary from the kickoff and policy docs — not ITIL/internal jargon.

| Proposed label | Issue if mislabelled | Locked label | Rationale (MWS vocabulary) |
|---|---|---|---|
| "Triage" | ITIL jargon; MWS staff say "classify severity" | **Severity** | Kickoff language: "classify," "severity," SAC/RAM. Strong scent |
| "Compliance" (section) | Generic; low scent | **Statutory reporting** | MWS says "report to MOH/AIC," "SRE," "72 hours." Predicts the MOH/AIC submission workflow |
| "Incident lifecycle status" | Two different states get conflated | **Stage** (StageChip) + **Clock** (StatusChip) | Blueprint principle: submission status tracked separately from internal closure |
| "Corrective actions" | Drops the preventive half | **Actions (CAPA)** | RFP + kickoff use "corrective and preventive action / CAPA" |
| "Investigation" | OK, but add the method | **Investigation (RCA)** | MWS: "investigation," "RCA," "5-Why," "Fishbone" |
| "Resource / portal" | Internal jargon | **Reporter app / Review portal** | Two-shell reality; user-facing |
| "Discussion / collaboration" | Demo's "internal notes" feature name | **Discussion notes** | Exact term used in kickoff for committee due-diligence trail |
| "Reporter" | Fine | **Reporter** (role) | Matches RFP roles: Admin / Supervisor / Staff |
| "Near miss" | Often hidden under "incident type" | Keep **Near miss** as a first-class type | CIRAS/JCI; chronic under-reporting is a named driver |

**Untested assumption to flag:** these labels are derived from documents, not a card sort with frontline staff. Validate label scent (especially "Statutory reporting" vs "MOH/AIC reporting," and whether HCAs/NAs recognise "SBAR") during the frontline usability test in the validation plan.

---

## 4. Content model (IA-level — the data stage will formalise the ERD)

```
Incident
  - case_no (text, system-generated)            # kickoff: each case gets a number
  - centre (reference → Centre, required)
  - reporter (reference → User, required)
  - party_kind (enum: client_related | staff_related, required)   # the first fork
  - affected_parties (AffectedParty[], required)
  - incident_type (reference → IncidentType, required)
  - occurrence_datetime (datetime, required)    # clock start; date mandatory, time optional
  - location (text)
  - sbar (structured: situation, background, assessment, recommendation)
  - immediate_actions (text)
  - contributing_factors (text)
  - nok_communicated (bool + notes)
  - attachments (file[])
  - stage (enum: reported → reviewed → investigating → action → closed)
  - severity (reference → SeverityClassification, set at review)
  - serious_impairment (bool)
  - sre_flag (enum: none | candidate | confirmed)

AffectedParty   # polymorphic — FLAG for data stage
  - kind (enum: resident | staff | other)
  - resident: name (free text) + nric_last4 (masked, mono)   # kickoff: free text, not a maintained list; IPSG-2
  - staff: name + employee_id
  - other: free text (NOK / visitor / volunteer / vendor)

SeverityClassification
  - matrix (enum: SAC | RAM)            # conditional by centre + incident type
  - grade (text)
  - set_by (reference → User), set_at (datetime)

RCA
  - method (enum: five_why | fishbone)  # one, reviewer's choice
  - root_cause_category (enum: human | process | environment | equipment | system)
  - causal_factors (text[]), root_causes (text[])   # RCA² distinction
  - mandatory (bool, from config risk threshold)

Statement   # witness — isolated
  - incident (reference → Incident)
  - submitter (reference → User | invited link)
  - body (text), submitted_at (datetime)
  - isolated (true — no cross-visibility)

Action   # CAPA
  - incident (reference → Incident)
  - type (enum: corrective | preventive)
  - description, assignee (reference → User), due_date, status, attachments[]

FollowUpReview
  - action (reference → Action)
  - schedule (enum: 1_week | 1_month | 3_month)
  - due, status, outcome, reviewer

Approval
  - incident (reference → Incident)
  - level (enum: L1_rca | L2_capa | L3_closure | clinical_oversight)
  - approver (reference → User), stand_in (reference → User, manual)
  - decision, signed_at, escalation_state

StatutorySubmission   # only Sentinel/SRE
  - incident (reference → Incident)
  - kind (enum: sentinel | sre)
  - submission_status (separate from incident.stage)   # generated → uploaded → confirmed
  - moh_file (file), submitted_at, confirmed_by

DiscussionNote   - incident (ref), author (ref), body | attachment, committee
AuditEntry       - incident (ref), actor, action, before, after, timestamp   # append-only
```

**Relationship flags:**
- `AffectedParty` is polymorphic and the resident is captured as free text + NRIC-last-4 (no Resident master to maintain — explicit kickoff decision). The data stage must not assume a foreign key to an EC-CARE/Salesforce resident record.
- `StatutorySubmission.submission_status` must be modelled **independent of** `Incident.stage` — the blueprint's core "reported ≠ notified" gap. Don't collapse them.
- `Approval.stand_in` is a manual reference (no HR sync) — stale-chain risk (OQ-6).

---

## Common IA mistakes — checked

- **Org-mirroring:** avoided. Nav is task-based; the approval hierarchy is config-driven routing, not navigation.
- **Two contexts in one nav:** avoided via the two-shell split.
- **Findability of the spine:** Statutory reporting is a top-level section (≤1 click); the 72h state also surfaces on Dashboard and as an Incidents filter — redundant *paths* to the same view are intentional here (it's the thing that must never be missed), but they resolve to one canonical record, so it's not orphaned/duplicated content.
- **Empty/dead tabs:** the 72h-reporting tab is conditional (Sentinel/SRE only) so minor incidents don't show an empty statutory tab.
- **Depth risk:** Configuration is the deepest area (level 3, 7 sub-sections) and needs its own in-section nav — flagged above.

---

## Validation before build (tree test)
Tree-test two things with real users before nav components are built (cheap, catches failures early):
1. Frontline reporters (incl. HCAs/NAs): "you witnessed a fall — where do you go?" — confirms the mobile 3-item model and the client/staff fork are obvious under stress.
2. Reviewers: "find the incident that's closest to its 72h deadline" — confirms Statutory reporting / Dashboard findability, and that Stage vs Clock isn't confused.
