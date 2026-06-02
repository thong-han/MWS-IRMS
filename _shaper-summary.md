---
title: MWS IRMS — Stage 1 Shaper Summary (Discovery)
client: Methodist Welfare Services (MWS) — HealthCare Services cluster
engagement: WerkDone IRMS, Phase 1 (configure-and-gap-fill)
stage: 1 of 5 — Discovery
date: 2026-06-01
go_live: 2026-07-29
prepared_for: WerkDone PM / BA — discovery handoff before Shape
source_docs:
  - mws-context.md (user input, 2026-05-23)
  - Kick-Off Meeting Transcript Recap (26 Mar 2026)
  - 02_Appendix A — RFP Requirement (IRMS)
  - incident-frameworks-reference.md (six-framework compliance baseline)
  - Policy — Incident Management Procedure R0 (WerkDone internal ISMS / PDPC breach procedure)
  - MWS IRMS Slide Pack v1.2 (23 Mar 2026, prepared by R. Leong)
status: Discovery complete — ready for Stage 2 (Shape)
---

# MWS IRMS — Stage 1 Shaper Summary

## Problem statement
MWS HealthCare Services runs incident management on paper, email, and verbal handoff across three nursing homes (Bethany, Eunos, Yew Tee), a Senior Care Centre, Home Care & Home Hospice, Allied Health, and Active Ageing Centres. Records are scattered across Salesforce, EC-CARE, IT ticketing, Teams, email, and Excel with no integration and no single repository. The consequence that bites hardest: **the 72-hour MOH/AIC notification clock for Sentinel events and Serious Reportable Events (SREs) is tracked by no one** — a missed deadline is a direct regulatory breach. Two compounding gaps: near-misses are chronically under-reported, and SREs have been missed because the investigator didn't recognise the criteria were met.

**Job to be done:** make the statutory deadline visible, owned, and un-missable; lower reporting friction so near-misses surface; produce audit-ready records on demand.

## Who it's for
- **First user (reporter):** frontline nurses (SN/EN) and care staff (HCA/NA), reporting on the ground — mobile, often offline on the ward, sometimes lone-working (home care/hospice).
- **Reviewers / owners:** Nurse Manager, Head of Nursing (HON), Clinical Director, Quality Executive, HR (for staff/WSH incidents), centre admins per site.
- **Oversight:** Group Director (Healthcare Services), committees (CQMC / Clinical Quality, WSH committee).
- **Scope:** HealthCare Services cluster **only** at Phase 1. Corporate Services and Family Services clusters explicitly out of scope (candidate Phase 2 expansion if HS succeeds).

## As-is workflow and failure points
Common escalation pattern across services: **frontline staff → Reporting Officer / supervisor → HOD / NM → senior management (HON, Clinical Director, GD) → external bodies where required.** Internal SOP intent: all incidents reported within 24h; medium-risk-and-above investigated within 72h (sized so SREs can still be notified to MOH in time).

Failure points surfaced in discovery:
- **72h statutory clock tracked by no one** — no countdown, no owner, no breach alert. *(Primary driver.)*
- **SREs missed** — investigators didn't recognise the criteria were met (e.g. fall + fracture where preventability/negligence determines SRE status).
- **Near-misses under-reported** — friction, double-keying, and no psychological-safety path.
- **CAPA not tracked** — corrective actions managed at department level with no formal tracking; incidents stay open informally, especially MOH-reportable or NOK-pending cases.
- **No trend visibility** — data in multiple locations (top pain point), no recurrence analysis, staff unsure what to report.
- **Stale approver chains** — offboarded staff still appear in routing; an audit risk MWS flagged directly.
- **Double-keying** — staff write a statement, document in EC-CARE, and file an IR separately; friction discourages reporting.

## Healthcare & compliance footprint
- **Impact level:** direct patient safety **and** compliance breach. A mishandled sentinel event or missed 72h notification carries regulatory and trust consequences.
- **PDPA classification:**
  - Resident name + NRIC/last-4 → **PD** (SPD-adjacent; mask by default, mono font)
  - Incident narrative, injury, clinical outcome → **SPD** (health data)
  - Reporter / staff identity, employee ID → **PD**
  - Severity grade, RCA, CAPA → **NP** operational, but bound to SPD records
- **Regulatory touchpoints:**
  - **72h Sentinel/SRE notification** to MOH/AIC — CIRAS; JCI QPS.7. Missed deadline = direct breach.
  - **SAC matrix** for nursing-home external reporting; **RAM matrix** for internal/non-clinical (SCC, HCHH); **Serious Impairment** binary flag.
  - **HCSA** retention: records pulled **3 years from audit date** (not from incident date).
  - **IPSG-2** resident identification: name + NRIC, **not** face ID.
  - **PDPC data-breach** 72h-from-assessment clock — *separate regime*, applies only to Cybersecurity/data incidents (per WerkDone internal ISMS "CARE" procedure). See Open Question OQ-1.
- **System integrations:** **none at go-live.** IRMS standalone; MOH SRE portal = manual export (system produces submission-format file, human uploads). NEHR / EC-CARE / HRIQ out of scope.
- **Singapore conventions:** NRIC masked + mono; DD/MM/YYYY; AWS Singapore (ap-southeast-1) residency, IM8 / PDPA; 2FA (mobile + OTP); ISO 27001-aligned; WCAG-aligned.

## Incident taxonomy (from RFP, to be confirmed in config)
Falls, Medication Error, Abuse/Assault, Cut/Bruise, Choke, Abscondment, Pressure Injury, Substance Abuse, Behavioural Incidents, Theft, Near Miss, Infection Control/Outbreak, Environmental Hazard, Fire Safety Hazard, Cybersecurity, WSH/staff-related, Others (free text). First fork in the form: **client-related vs. staff-related.**

## Discovery evidence (signal strength)
Strong, multi-stakeholder convergence — not one person venting:
- **Dr Raymond Leong (Group Director, HS):** 72h clock, SRE configuration criticality, 4-level approval, retention middle-ground.
- **Dr Irwin Chung (Clinical Director):** investigation belongs in IRMS not EC-CARE (medico-legal boundary); isolated witness statements; no retrospective edits.
- **Judy Lek (HON, Bethany):** reporting friction / double-keying; HCSA 3-year-from-audit retention; deputise-vs-uprank approver confusion.
- **Sister Tad (HON, Yew Tee):** committee-decision logging as due-diligence evidence.
- **Brother Ronnie (HON, Eunos) + final exchange:** SRE is not pure type×severity — preventability / negligence / pathological factors decide.
- **Lily (HR):** WSH / staff-related incidents managed like client incidents but with their own classification and template.
- **Doris (IT Director):** SSO/periodic sync to reduce stale-approver risk; data residency.

## Open questions (carry to Shape / config)
- **OQ-1 — Clock-start + clock-regime.** Confirm clinical SRE/Sentinel clock starts at **incident-occurrence datetime** (conservative MOH reading), and confirm the PDPC data-breach 72h-from-assessment clock is treated as a *separate* rule firing only on data/cyber incidents. *Owner: Dr Irwin / Gen Z.*
- **OQ-2 — SRE rule table.** Exact incident-type × severity × **preventability** thresholds for the auto-flag; must include an investigator-answered negligence/pathological gate, not type alone. MOH criteria still evolving. *Owner: Quality / clinical, in business-process mapping.*
- **OQ-3 — RCA mandatory cutoff.** At which RAM/SAC level does full RCA become mandatory vs. preliminary? *Owner: MWS SOP.*
- **OQ-4 — Approver-conflict rule.** Same person at L1 and L2 (deputising then approving own work). *Owner: approver-matrix exercise.*
- **OQ-5 — Reporter account scope.** Can HCAs/NAs report directly, or via EN/SN? ~700 accounts. *Owner: MWS internal policy.*
- **OQ-6 — Stand-in ownership.** No HR sync at go-live → stand-in is fully manual; confirm MWS owns keeping the approver matrix current (stale-chain audit risk). *Owner: MWS admin SOP.*
- **OQ-7 — Retention conflict.** RFP states 10-year minimum; kickoff negotiated 3yr-from-audit + archive-not-purge. Close this in writing so the RFP clause doesn't resurface at UAT. *Owner: Dr Raymond / Doris / WerkDone contract.*

## Closed questions (decisions already made)
- Severity assigned **at review, not submission**; dual SAC/RAM matrices, conditional by centre + incident type; Serious Impairment Y/N. *(Kickoff.)*
- Submission **final on submit**; no retrospective edits — corrections via addendum or reject-resubmit (medico-legal). *(Kickoff; Dr Irwin / Leong.)*
- 4-level approval (L1 RCA → L2 CAPA → L3 closure + clinical oversight) with **manual stand-in** per level. *(Kickoff.)*
- Isolated witness statements via link — collaborator submits without seeing others' statements. *(Dr Irwin; kickoff.)*
- Resident ID = name + NRIC/last-4, masked + mono; no face ID. *(IPSG-2; PDPA.)*
- Date mandatory, time optional; reporting date = incident date (timestamped at report). *(Kickoff.)*
- Standard dashboard + raw-data extract; **Power BI = Phase 2 / client-built**. *(Kickoff.)*
- IRMS standalone, no EC-CARE integration; "report once, in IRMS." *(Kickoff / shaping.)*
- **Excluded from go-live:** AI layer, HR/HRIQ leave auto-sync, Power BI dashboards. Offline reporting **retained**. *(User directive; consistent with kickoff "optional/Phase 2" framing.)*

## Recommended next stage
Proceed to **Stage 2 — Shape**. Evidence is strong and the as-is is well mapped, so a separate `service-blueprint-designer` current-state pass is optional rather than required. Run, in order:
1. `service-blueprint-designer` — to-be blueprint with swimlanes and the 72h clock running across the top (lightweight, since as-is is already understood).
2. `information-architecture` — top-level nav, locked labels using MWS's exact terminology (SAC/RAM, SRE, HON, CAPA, near-miss).
3. `mvp-scope-optimizer` — confirm the critical flow against the 8-week runway; the 72h clock + SRE auto-flag are the riskiest assumptions to validate first.

**Safety check to schedule first (per skill):** a compliance-clock walkthrough with Dr Irwin + Gen Z on a real sentinel-event scenario, to validate clock-start, alerting, and separate submission-vs-closure status before committing the design.
