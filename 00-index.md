# 00 — IRMS Handoff Index

**Project:** MWS IRMS — Incident Reporting & Management System (Phase 1, HealthCare Services)
**Handoff date:** 2026-06-01 · **Go-live:** 29 Jul 2026 · **Stage:** 5 of 5 (Handoff)

This is the manifest for the `docs/` folder handed to engineering. Read in the order below.

---

## What's in this folder

**PM working artefacts (read for context):**
- `_shaper-summary.md` — Stage 1 discovery frame: the problem, the as-is, the footprint, and why the open questions matter. Sorts first (underscore prefix).

**Start here:**
- `00-index.md` — this manifest + the consolidated open-questions log.
- `CLAUDE.md` — the engineering synthesis. The single most useful file for Claude Code; distills the ADRs into operating rules and points at every spec.

**Product specs (Stage 1–3):**
- `prd-irms.md` / `MWS-IRMS-PRD.docx` — product requirements (FR-01..25, NFRs, goals).
- `03-user-stories-irms.md` — 6 epics, 14 dev-ready stories.
- `ui-microcopy-irms.md` — critical-flow + high-sensitivity copy (English-only at go-live).
- Stage 2 references (in the project workspace): `service-blueprint-sentinel-sre.md`, `information-architecture-irms.md`, `mvp-scope-irms.md`.

**Engineering specs (Stage 4 + Phase 5.5):**
- `01-erd.md` — data model.
- `02-data-fields-reference.md` — PDPA field classification + Pino redactor.
- `06-architecture.md` — stack, boundary, NFRs, ADR-001..010.
- `07-deployment.md` — environments, env vars, CI/CD, rollback, region.
- `08-api-spec.yaml` — OpenAPI 3.0.3 contract (validated).
- `09-test-plan.md` — frameworks, coverage gates, golden incidents, schema invariants.
- `10-project-structure.md` — folder map.

*Numbering note:* the numbered series follows the WerkDone reading-order convention (`01`–`10`); the PRD and microcopy are named by content rather than numbered. Gaps in the sequence (04, 05) are unused slots in the convention, not missing documents.

---

## Consolidated open-questions log

Carried unchanged from Stage 1 through Stage 4 — every spec references these IDs. Nothing here blocks *starting* the build, but each blocks *finalising* its dependent area.

| # | Question | Owner | Due by | Blocks |
|---|---|---|---|---|
| OQ-01 | Confirm 72h clock starts at incident-occurrence datetime; define late-discovery (past-deadline-on-entry) handling. Confirm PDPC data-breach 72h-from-assessment is a separate regime (cyber only). | Clinical — Dr Irwin / Gen Z | Pre-pilot Sentinel walkthrough | `lib/clock/`, test SRE-02 |
| OQ-02 | Exact incident-type × severity × preventability thresholds for the SRE rule table. | Quality / Clinical | Business-process mapping (before config freeze) | `lib/sre-engine/`, `sre_rules` seed — **placeholder until resolved** |
| OQ-03 | RAM/SAC level at which full RCA becomes mandatory vs preliminary. | MWS SOP | Config sign-off | RCA gating (Story 4.1) |
| OQ-04 | Approver-conflict rule when the same person is L1 and L2. | Approver-matrix exercise | Config sign-off | `approvals` escalation (Story 5.2) |
| OQ-05 | Reporter account scope — can HCAs/NAs report directly, or only via EN/SN? (~700 accounts.) | MWS internal policy | Config sign-off | account provisioning, RLS reporter scope |
| OQ-06 | Ownership + review cadence of the manually maintained approver matrix (no HR sync). | MWS admin SOP | Go-live readiness | approver-matrix staleness risk |
| OQ-07 | Retention: RFP 10-year minimum vs kickoff 3-year-from-audit + archive. | Dr Raymond / Doris / WerkDone contract | Before UAT | `retention_policies` period (category wired, period unset) |

Assumptions (confirm in writing): AS-01 stack default; AS-02 operative go-live is 29 Jul 2026 (RFP Appendix A timeline obsolete); AS-03 only the four build gaps are net-new; AS-04 resident identity = free text + NRIC-last-4, no resident master.

---

## Build-readiness note

**Ready to start:** the data model, API contract, architecture, deployment pipeline, and test scaffolding are complete and internally consistent. The API spec validates as OpenAPI 3.0.3. Claude Code can scaffold the repo from `10-project-structure.md`, stand up migrations from `01-erd.md`, and begin test-first on the two compliance-critical modules.

**Two guardrails for the build:**
1. **`sre_rules` ships with placeholder thresholds (OQ-02).** Read thresholds from the table, never hardcode them in `lib/sre-engine/`. Reseed by migration when Quality/Clinical confirm. The ambiguous fall-with-fracture golden fixture must fail any implementation that auto-confirms on type×severity alone.
2. **Retention period is unset (OQ-07).** The category is wired and archive-not-purge holds regardless, but the actual period must be set before UAT.

**Recommended before code (not yet done):** `werkdone-spec-qa` across all six engineering specs (Architecture, Deployment, ERD, Data Fields, API, Test Plan + the Supabase deployment check) for an Approve/Revise/Escalate decision. This was offered at the end of Stage 3 and Stage 4; it remains the one open quality gate. It does not block scaffolding, but it should run before the SRE engine and clock logic are considered done.

**PM on call:** answer engineering questions within 24h; resolve the open questions to their owners' deadlines; keep specs ahead of code; prepare the UAT plan (use `uat-analyser-pm` when results come in). On call through UAT (~6–12 weeks).
