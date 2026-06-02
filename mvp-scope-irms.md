# MWS IRMS — MVP / Go-Live Scope

**Stage 2 (Shape) · MVP Scope Optimizer · v1.0 · 2026-06-01**
Source: `_shaper-summary.md`, `service-blueprint-sentinel-sre.md`, `information-architecture-irms.md`, kickoff transcript, RFP Appendix A.

**Engagement reality:** configure-and-gap-fill on a demoed product, hard go-live 29 Jul 2026 (~8-week runway). "MVP scope" = go-live scope. The leverage isn't cutting features — it's (1) naming the one assumption to validate first, and (2) separating genuine **build** gaps from **config**, because that's what the runway turns on.

---

## Core hypothesis

> We believe **MWS reviewers (NM / HON / Clinical Director)** will catch and meet **every 72h Sentinel/SRE statutory deadline** when the system makes the clock visible and owned and auto-flags SRE candidacy with a preventability gate — because today the clock is tracked by no one and SREs have been missed when investigators didn't recognise the criteria — and we'll know it's true when, in the retrospective pilot, **every seeded historical SRE is flagged and notified within 72h with zero misses.**

A second, co-riding hypothesis (validated separately, by a different user): **frontline staff will report near-misses they currently don't**, when reporting is mobile, offline, and single-entry. This is an adoption/behaviour bet that also leans on SOP and training, so it's weaker signal in an 8-week window — don't let it eclipse the compliance test.

**Riskiest assumption (validate first): the SRE auto-flag.** It has never been validated, the criteria are genuinely grey (MOH evolving; clinicians flagged that preventability / negligence / pathological factors decide SRE status, so type × severity alone is wrong), and it is the named failure mode. If the flag is unreliable, the system gives *false confidence* — worse than paper. Everything else is comparatively known.

---

## Critical flow

The minimum end-to-end sequence that produces the compliance signal:

1. **Report** — frontline reporter submits a client-related incident on mobile (offline-capable), SBAR + affected parties; final on submit.
2. **Classify** — reviewer sets severity on the correct matrix (SAC/RAM, conditional by centre + type) + Serious Impairment.
3. **Flag + start clock** — system auto-flags SRE candidacy (type × severity × preventability gate); 72h clock starts at occurrence, owner assigned, live countdown visible.
4. **Notify** — system generates the MOH SRE submission file; submission status tracked *separately* from internal closure; breach alert if not confirmed before 72h.
5. **Investigate + act** — RCA (5-Why/Fishbone) and CAPA recorded; routed through the approval levels.
6. **Close + evidence** — closure with append-only audit trail and export.

Steps **1 → 3 → 4** are the riskiest-assumption test. Steps 5–6 are required for completeness but are lower-uncertainty.

---

## MVP / go-live feature list

| Feature (R-ref) | Critical step | Build vs configure | Depends on | Risk if excluded | Tier |
|---|---|---|---|---|---|
| Offline mobile reporting, client/staff fork, SBAR, final-on-submit (R2, R3, R5) | 1 | **Build** (offline sync/dedupe) + config (taxonomy/questions) | Incident-type taxonomy config | Blocks flow | MVP |
| Dual severity matrix SAC/RAM, conditional by centre+type, Serious Impairment (R4) | 2 | Config (matrix rules) | Centre + type config | Blocks flow | MVP |
| **SRE auto-flag with preventability gate (R1)** | 3 | **Build** (gate logic) + config (SRE rule table) | SRE rule table (OQ-2) | Blocks flow — *riskiest* | MVP |
| 72h compliance clock: live countdown, owner, breach alerts, submission status separate from closure (R0) | 3–4 | **Build** (clock + separate-status model) | Occurrence datetime; clock-start rule (OQ-1) | Blocks flow | MVP |
| MOH SRE submission file export + tracked submission step (R11 part) | 4 | **Build** (MOH format + submission tracking) | MOH file template | Blocks flow | MVP |
| RCA (5-Why / Fishbone), root-cause + causal-vs-root (R6) | 5 | Config (forms) — mostly exists | Risk-threshold config (OQ-3) | Blocks flow | MVP |
| CAPA (assignee/due/status) + 1wk/1mo/3mo follow-ups + overdue escalation (R7) | 5 | Config + light build (follow-up scheduler) | Approval levels | Blocks flow | MVP |
| 4-level approval, auto-escalation on timeout, manual stand-in (R8) | 5 | Config (approver matrix) | Approver matrices per centre (OQ-4/6) | Blocks flow | MVP |
| Append-only audit trail, before/after, digital sign-off; export PDF/Excel/Word (R11) | 6 | Mostly exists; config | — | Blocks flow (audit evidence) | MVP |
| Configurable retention, default 3yr-from-audit, archive-not-purge, legal hold (R12) | 6 | Config + light build (archive routine) | Retention decision (OQ-7) | Reduces signal (not pilot-blocking) | MVP |

**Genuine build gaps (where the 8 weeks actually go):** offline sync/dedupe, the SRE preventability-gate logic, the 72h clock with separate submission status, and the MOH file + submission tracking. Everything else is largely configuration of the demoed product. Protect engineering time for these four — they are the only things that aren't already proven.

**Committed-scope items that are not part of the riskiest-assumption test** (build them, but sequence after the four above if the runway tightens — they're contractual, so flag don't cut):
- Isolated witness statements (R9) — a real build gap (the demo couldn't isolate), medico-legal weight, but not blocking the 72h test.
- Near-miss pathway (R10), WSH/staff template (R15), committee discussion-notes trail (R13), resident ID name+NRIC-last-4 (R14) — mostly configuration/forms.

---

## Excluded features

| Feature | Driven by | Why excluded | Revisit trigger |
|---|---|---|---|
| AI layer (auto-tag, duplicate detection, RCA suggestion, chatbot, anomaly/predictive) | Stakeholder (RFP "optional") | High effort, off critical flow; needs data volume + quality that don't exist yet | After pilot proves reporting volume + field-level data quality sufficient to justify/train |
| HR / HRIQ leave auto-sync (stand-in automation) | Both (Doris, Judy) | Off critical flow; integration risk vs 8-week runway. Stand-in is manual at go-live | When manual approver-matrix staleness causes a missed routing in production, or SSO extension is separately scoped |
| Power BI custom dashboards | Stakeholder (QI ambition) | Off critical flow; standard dashboard + raw export covers MVP | When a QI project needs stratification the standard dashboard cannot produce |
| EC-CARE / NEHR integration or prefill | Stakeholder convenience | Breaks the medico-legal boundary clinicians require; integration risk. "Report once in IRMS" solves duplication by policy | Only if "report once" proves to cause unacceptable double-keying AND the medico-legal boundary is resolved |
| Multi-language UI | End user (slide deck improvement) | Not in locked scope; English-only at go-live | If the frontline usability test shows English-only blocks HCA/NA reporting |
| Anonymous reporting | Stakeholder (slide deck) | Not in locked scope; conflicts with the named-reporter audit trail | When MWS sets an anonymous-reporting policy and reconciles it with audit needs |
| FMEA / proactive risk assessment (JCI QPS.9) | Framework, not requested | Not in MWS's ask | JCI accreditation preparation |

**Stakeholder-vs-end-user gap, named plainly:** the AI layer and Power BI are *stakeholder* aspirations (the QI/analytics narrative from the kickoff). No observed *end-user* behaviour requires them to meet the core job — catching the 72h deadline. The end users (reviewers, frontline) need the spine to work, not analytics depth. Build the spine, earn the analytics.

---

## Validation method

- **Success signal:** in the retrospective pilot (29 Jun–26 Jul), every seeded historical SRE — including the deliberately ambiguous fall-with-fracture cases — is auto-flagged as candidate and reaches "submission confirmed" within 72h, **zero misses**; offline submissions sync with no duplicates; a reviewer finds the nearest-deadline incident in ≤2 clicks. Secondary: near-miss reports logged during the pilot exceed the current monthly baseline.
- **Failure signal:** any seeded SRE not flagged, or flagged after the deadline; reviewers dispute clock-start; offline dedupe fails; reviewers confuse internal stage with statutory submission status.
- **Timeline:** the 4-week pilot already in the plan; go/no-go decision at pilot close, before 29 Jul.
- **Who validates:** reviewers (NM/HON) + Clinical Director + Quality (Dr Irwin, Gen Z) for the compliance signal; frontline staff for the reporting/offline signal. **Not** the sponsor — the end users must produce the signal.
- **Do this first:** the sentinel-event walkthrough with Dr Irwin + Gen Z (from the Stage 1 validation plan) to pressure-test the SRE rule table and clock-start before the pilot starts entering data.

---

## Stakeholder communication guide

**Framing what's in the MVP**
- "This go-live version proves the one thing that's never been tested: that the system catches every 72-hour deadline and correctly flags SREs — under realistic load, on your own past cases."
- "We're protecting engineering time for the four things that are genuinely new — offline sync, the SRE flag, the clock, and MOH submission. The rest is configuring the product you already saw demoed."

**Framing what's excluded**
- "AI and Power BI aren't cut — they're sequenced. Building them before the core flow is validated risks building the wrong version, on data we don't have yet."
- "Stand-in is manual at go-live by choice: wiring it to HR adds integration risk against an 8-week runway, and a stale chain is an SOP problem we can manage in the interim."
- "EC-CARE integration would muddy the medico-legal boundary your clinical directors asked us to protect. 'Report once in IRMS' solves the duplication pain without that risk."

**Handling pushback**
- If pushed on AI/Power BI: "Let's agree now what signal would make it worth building. If the pilot produces that signal, it moves to the top of the next cycle."
- If pushed to add scope before 29 Jul: "We can add it if we move the date by N weeks, or if we swap it for something of equal size. Which trade-off do you want?"
- The goal is to make the trade-off visible, not to win — the sponsor holds the budget and the date.

---

## Stage 2 complete — recommended next step
Blueprint, IA, and scope are done. Before Stage 3 (Specify): run the **sentinel-event walkthrough with Dr Irwin + Gen Z** to close OQ-1 (clock-start) and OQ-2 (SRE rule table) — the two open questions that gate the riskiest assumption. Then proceed to `prd-generator` + `user-story-creator` + `ux-writer-sg` + `werkdone-data-fields-compliance-annotation`.
