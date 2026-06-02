# CLAUDE.md — MWS IRMS

Engineering brief for Claude Code. Read this first, then the numbered specs in `docs/`. This file is the synthesis; the specs are authoritative on detail. If anything here and a spec disagree, the spec wins — and flag it.

---

## What this is

MWS IRMS — an Incident Reporting & Management System for Methodist Welfare Services' HealthCare Services cluster (3 nursing homes, a Senior Care Centre, Home Care & Home Hospice, Allied Health). Frontline staff report incidents from an offline-capable mobile app; reviewers and clinical leadership classify, investigate, and close them in a web portal. The reason the system exists: make the **MOH/AIC 72-hour Sentinel/SRE notification deadline** visible, owned, and impossible to miss. Go-live **29 Jul 2026**.

This is **configure-and-gap-fill** on an already-demoed WerkDone IRMS product, not greenfield. Most of the lifecycle exists. Build effort concentrates on four gaps (below).

**Domain: healthcare, non-finance.** Do **not** import finance patterns — no Money/Decimal type, no pricing engine, no Fee Structure, no PayNow, no `customer_tier`, no golden *invoices*. The WerkDone spec-builder skills are finance-tuned; their finance scaffolding has been deliberately omitted. The IRMS equivalent of the "pricing engine" is the **SRE rule engine + 72h clock**, and "golden invoices" become **golden incidents**.

---

## Stack (see `06-architecture.md`)

Next.js 15 (App Router) · React 19 · TypeScript 5 · Supabase (Postgres 15 + Auth + Storage) · Vercel `sin1` / Supabase `ap-southeast-1` · Drizzle (schema definition only; migrations via **Supabase CLI**) · Tailwind 4 · shadcn/ui mapped to OneCare tokens. Reporter is an offline PWA; portal is server-rendered.

---

## The four build gaps (where the real work is)

1. **Offline sync** — full offline capture, queue, idempotent auto-sync on reconnect, zero duplicates. `lib/sync/`, `submission_uuid` unique constraint. (ADR-008)
2. **SRE preventability gate** — type×severity flags a *candidate*; the reviewer must answer a preventability/negligence question before it can become *confirmed*. `lib/sre-engine/`. (ADR-009) **This is the riskiest logic in the system.**
3. **72h clock + separate submission status** — clock starts at incident occurrence; `submission_status` (generated→uploaded→confirmed) is a **separate axis** from internal `stage`. `lib/clock/`. (ADR-007)
4. **MOH file + submission tracking** — generate the submission-format file for manual upload; track the human upload step; breach if unconfirmed at deadline. `lib/statutory/`. (ADR-007)

---

## Non-negotiable rules (distilled from the ADRs — do not drift)

- **Reported ≠ notified.** `submission_status` is never coupled to `stage`. A closed incident with an unconfirmed submission still breaches at deadline; a confirmed submission on an open incident does not. (ADR-007, test SRE-03, invariant schema-007)
- **Preventability gates SRE confirmation.** Never auto-confirm an SRE from type×severity alone — that is the historical failure mode (the ambiguous fall-with-fracture). The gate is server-validated and required. (ADR-009, test SRE-01, golden fixture)
- **Clock starts at occurrence**, set by trigger, not app code: `clock_start = occurrence_datetime`. (ADR-007, invariant schema-009)
- **Final on submit.** Once `stage >= submitted`, reporter columns are immutable (BEFORE UPDATE trigger). Corrections are addenda or reviewer return-resubmit (new version) — never in-place edits. (ADR-006, invariant schema-006)
- **NRIC: last 4 only, masked, never exported, never logged.** No full-NRIC column, no reveal endpoint (nothing to reveal). (ADR-003, invariant schema-010)
- **Audit log is written by Postgres triggers only**, append-only, before/after JSONB. App code never writes it. No UPDATE/DELETE on `audit_log`. (ADR-005, invariants schema-002/003)
- **Envelope-encrypt free-text SPD** (4-col pattern) and `nric_last4` (5-col). But **do NOT encrypt the queryable clinical enums** (`severity grade`, `serious_impairment`, `sre_flag`) — they are RLS + clinical-role + read-audit gated, because the dashboard and rule engine must filter/aggregate them. (ADR-003/004 — documented deviation, DPO-review)
- **Idempotent sync.** Client-generated `submission_uuid` + unique constraint; a retried sync returns the existing record (200), never a duplicate (201). (ADR-008, test SRE-04, invariant schema-008)
- **RLS by centre.** Every subject table carries `centre_id`; cross-centre access returns 404, not 403. Super-admin is the only cross-centre role. (ADR-010)
- **Migrations:** `supabase/migrations/` only, `supabase db push`, atomic (table + indexes + RLS + triggers per file). Never `db/migrations/`, never `drizzle-kit migrate`, never `DATABASE_URL`, never pgsodium/`bytea`. (`07-deployment.md`)
- **Region:** Vercel `sin1`, Supabase `ap-southeast-1` — both Singapore, set separately; the labels are not interchangeable.

---

## Architecture Notes (the specs)

| Spec | What it gives you |
|---|---|
| `_shaper-summary.md` | Discovery frame: problem, as-is, footprint, the open questions and why they matter |
| `00-index.md` | Handoff manifest + consolidated open-questions log with owners/deadlines |
| `01-erd.md` | Data model (`irms` schema), entities, relationships, triggers, RLS, indexes |
| `02-data-fields-reference.md` | Per-field PDPA classification, protection tags, Pino redactor list |
| `03-user-stories-irms.md` | 6 epics, 14 dev-ready stories with Given/When/Then ACs |
| `prd-irms.md` / `MWS-IRMS-PRD.docx` | Product requirements, FR-01..25, NFRs, goals/metrics |
| `ui-microcopy-irms.md` | Critical-flow + high-sensitivity copy (English-only at go-live) |
| `06-architecture.md` | Stack, system boundary, NFRs, ADR-001..010 |
| `07-deployment.md` | Environments, env vars (names only), CI/CD, rollback, region |
| `08-api-spec.yaml` | OpenAPI 3.0.3 contract (validated); field names match the ERD |
| `09-test-plan.md` | Vitest/Supertest/Playwright; 95% on SRE engine + clock; golden incidents; schema-001..011 |
| `10-project-structure.md` | Folder map and where each piece of logic lives |

Build test-first on the two 95% modules. The golden-incident fixtures (`tests/golden/`) — especially the ambiguous fall-with-fracture that must **not** auto-confirm — are the acceptance bar for go-live, validated in the retrospective-SRE pilot behind feature flags.

---

## Open questions — resolve before the dependent code is final (see `00-index.md` for the live log)

- **OQ-02 (blocks SRE engine):** exact type×severity×preventability thresholds. `sre_rules` ships with **placeholder seed values** — reseed via migration when Quality/Clinical confirm. Do not hardcode thresholds in `lib/sre-engine/`; read them from `sre_rules`.
- **OQ-01 (clock):** confirm occurrence-datetime start + late-discovery handling (past-deadline-on-entry). The clinical SRE clock is distinct from the PDPC data-breach 72h-from-assessment regime (cyber only) — do not conflate.
- **OQ-04 (approvals):** L1=L2 approver-conflict rule — behaviour is a placeholder until confirmed.
- **OQ-07 (retention):** RFP 10-year vs kickoff 3-year-from-audit. Retention *category* is wired; the *period* is unset. Archive-not-purge, legal-hold aware regardless.
- OQ-03 (RCA mandatory threshold), OQ-05 (reporter scope: HCA/NA direct?), OQ-06 (manual approver-matrix ownership — no HR sync).

When a scope answer lands, update the spec first, then the code — never let code drift from spec.
