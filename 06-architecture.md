# 06 — Architecture

**Project:** MWS IRMS — Incident Reporting & Management System (Phase 1, HealthCare Services cluster)
**Stage:** 05 / Phase 4 (Engineer Specs) · **Version:** 0.1 — Draft · **Date:** 2026-06-01
**Mode:** Healthcare · **Domain:** Non-finance · Source: `prd-irms.md`, `03-user-stories-irms.md`, `02-data-fields-reference.md`.

---

## 1. Module identity

- **Module:** MWS IRMS — a standalone incident reporting and management system for MWS HealthCare Services.
- **Product family:** WerkDone IRMS (configure-and-gap-fill on the demoed IRMS product).
- **One-sentence purpose:** Capture incidents from the frontline, classify and investigate them, and make the MOH/AIC 72-hour Sentinel/SRE deadline visible, owned, and impossible to miss.
- **Release:** Phase 1 — HealthCare Services cluster (3 nursing homes, SCC, HCHH, Allied Health). Go-live 29 Jul 2026.

---

## 2. Tech stack (specific versions)

```
- Next.js 15 (App Router)
- React 19
- TypeScript 5.x
- Supabase (Postgres 15 + Auth + Realtime + Storage)
- Vercel (Singapore region: sin1)
- Drizzle ORM (schema definition only — migrations via Supabase CLI)
- Tailwind CSS 4
- shadcn/ui mapped to the OneCare design system tokens (StatusChip, StageChip, primary Button)
- Supabase Auth — phone (mobile number) + OTP for 2FA
- Local-first mobile capture: IndexedDB queue + idempotent sync (PWA / wrapper)
```

Default applied — confirm with engineering (AS-01). The mobile reporter is a responsive PWA with an offline queue; the review portal is server-rendered Next.js.

---

## 3. System boundary

**Owned by this service:**
- All tables in the `irms` schema.
- API routes under `/api/v1/` (incidents, severity, SRE assessment, RCA, statements, actions, approvals, statutory submission, dashboard, reports, config).
- Auth/session (Supabase Auth), RLS, audit log, file storage for attachments.

**External / out of boundary (none live at go-live — standalone by design):**
- MOH/AIC SRE portal — **manual file upload**, not a live integration. IRMS generates the submission-format file; a human uploads it; IRMS tracks the submission status.
- EC-CARE, NEHR, HRIQ, Salesforce — explicitly **not** integrated (medico-legal boundary + 8-week runway). Resident identity is captured in-app (free text + NRIC-last-4), not looked up.

---

## 4. Integration contracts

| System | Method | Auth | Credential owner | Phase |
|---|---|---|---|---|
| MOH/AIC SRE portal | Manual file export (download from IRMS → human upload) | None (out-of-band) | MWS reviewer | 1 |
| EC-CARE / NEHR / HRIQ / Salesforce | None | — | — | Out of scope (Phase 2+) |

No inbound integrations. No service-to-service auth at go-live. This is the single most de-risking architecture decision against the runway.

---

## 5. Non-functional requirements

- **Data residency:** Singapore — Vercel `sin1` + Supabase `ap-southeast-1`. IM8 + PDPA residency. (Both labels denote Singapore; they differ by platform — see `07-deployment.md` §Region.)
- **PDPA:** encryption at rest + in transit; app-layer envelope encryption for high-sensitivity fields (ADR-003); RLS per centre + role; append-only audit log; retention default **3 years from audit date**, legal-hold aware, archive-not-purge. *(RFP states 10-year minimum — unresolved conflict, OQ-07.)*
- **MOH CSE / security:** 2FA (mobile + OTP); session timeout + auto-logout; RBAC; CodeQL + dependency scanning in CI; ISO 27001 / CSA Cyber Essentials / DPTM SS714-aligned.
- **WCAG:** 2.2 AA on user-facing surfaces; plain-language frontline copy (English-only UI at go-live).
- **Availability:** ≥99.5% uptime monthly (RFP 1.9a), excluding planned maintenance.
- **Performance (targets, confirm in load test):** incident list p95 < 800 ms; compliance dashboard query p95 < 1.2 s; SRE rule evaluation < 50 ms; offline sync of a queued report < 3 s on reconnect.
- **Offline:** full offline capture with idempotent auto-sync, no data loss or duplication (RFP 1.8).
- **Scalability:** multi-centre, centre-scoped data segregation; onboard a new centre via configuration without redevelopment (RFP 1.9b). ~700 reporter accounts.

---

## 6. Architecture decision records

**ADR-001 — Stack: Next.js 15 + Supabase + Vercel SG.**
*Context:* configure-and-gap-fill, 8-week runway, Singapore residency, the WerkDone default stack. *Decision:* Next.js 15 App Router on Vercel `sin1`; Supabase (Postgres 15 + Auth + Storage) in `ap-southeast-1`; Drizzle for schema definition; migrations via Supabase CLI. *Consequences for Claude Code:* one `supabase/migrations/` folder; no `DATABASE_URL`; RLS-first data access. *Regulations:* PDPA residency, IM8.

**ADR-002 — Standalone; MOH submission is a manual file export, not a live integration.**
*Context:* clinical leadership require a medico-legal boundary; integration risk is unacceptable against the runway. *Decision:* zero external integrations at go-live; IRMS is the single system of record; MOH SRE submission is a generated file that a human uploads, with submission status tracked in IRMS. *Consequences:* no integration code, no external auth; a human-in-the-loop step the system must track explicitly (see ADR-007). *Regulations:* CIRAS, JCI QPS.7.

**ADR-003 — App-layer envelope encryption for high-sensitivity fields (replaces pgsodium).**
*Context:* SPD must be protected at the application layer per current WerkDone/Supabase guidance; pgsodium is deprecated. *Decision:* 5-column envelope pattern (`*_ciphertext`, `*_key_id`, `*_encryption_version`, `*_encrypted_at`, `*_masked`) for `nric_last4`; a 4-column variant (no meaningful `_masked`) for free-text clinical narrative bundled per record. Keys held in `ENCRYPTION_KEY_<id>` env vars, rotation-versioned. *Consequences:* encrypted free-text is **not** full-text searchable — acceptable because trend/dashboard analytics run on structured NP fields (incident_type, severity_grade, root_cause_category, centre, location), not on narrative. *Regulations:* PDPA s.24; MOH CSE. *DPO-review.*

**ADR-004 — Queryable clinical enums are RLS + role-gated, not envelope-encrypted.**
*Context:* `severity_grade`, `serious_impairment`, and `sre_flag` are SPD-adjacent but must be filtered and aggregated by the compliance dashboard and evaluated by the SRE rule engine. Envelope-encrypting them would break both. *Decision:* store these as plaintext enums protected by RLS + `ROLE-CLINICAL` read-gating + audit-log-on-read (`AL-RW`); do **not** envelope-encrypt them. *Consequences:* the dashboard and rule engine function; access is controlled and audited rather than cryptographically sealed. *Regulations:* PDPA s.24. *Documented deviation from the SPD-always-encrypted default — DPO-review.*

**ADR-005 — Audit log via Postgres AFTER triggers, never application code.**
*Context:* append-only, tamper-evident chain of evidence is a hard requirement (medico-legal). *Decision:* `write_audit_log()` fires `AFTER INSERT/UPDATE/DELETE` on every subject table, writing before/after JSONB snapshots to `irms.audit_log`; the application never writes the audit log directly. *Consequences:* audit coverage cannot be bypassed by app code paths. *Regulations:* ISO 27035, CIRAS.

**ADR-006 — Immutability: final-on-submit reports, immutable audit/approval, statutory snapshot.**
*Context:* submitted statements are final; retrospective edits are medico-legally unacceptable. *Decision:* a `BEFORE UPDATE` trigger blocks changes to reporter-submitted columns once `stage >= submitted`; corrections are addenda or reviewer rejection-resubmit (new version). Audit and approval rows are immutable. On statutory submission, snapshot the incident state into `statutory_submissions.incident_snapshot`. *Consequences:* corrections never overwrite; everything is versioned/append-only. *Regulations:* ISO 27035, CIRAS; medico-legal SOP.

**ADR-007 — 72h clock and submission status modelled independently of internal stage.**
*Context:* "reported in IRMS" must never be mistaken for "notified to MOH" (the central blueprint gap). *Decision:* `incidents.clock_start` = incident-occurrence datetime; `statutory_submissions.submission_status` (`generated → uploaded → confirmed`) is a separate axis from `incidents.stage`; a breach alert fires if the deadline passes without `confirmed`, regardless of internal closure. Late-discovered events are flagged past-deadline-on-entry. *Consequences:* two independent state machines per SRE record; the breach job reads submission_status, not stage. *Regulations:* CIRAS, JCI QPS.7. *Clock-start late-discovery handling — OQ-01.*

**ADR-008 — Offline-first capture with idempotent sync.**
*Context:* ward devices have intermittent connectivity; duplicate records would corrupt the audit trail and trend data. *Decision:* the mobile client generates a `submission_uuid` at entry; the server enforces a unique constraint on it so a retried sync is a no-op. *Consequences:* sync is safe to retry; no duplicate incidents. *Regulations:* RFP 1.8.

**ADR-009 — SRE auto-flag = effective-dated rule table + mandatory preventability gate.**
*Context:* SREs have been missed; type × severity alone over/under-flags because preventability/negligence decides SRE status. *Decision:* `sre_rules` is configuration data (effective-dated, seeded by SQL migrations citing the source criteria), evaluated against incident_type × severity to set `sre_flag = candidate`; the reviewer must answer a preventability gate before `sre_flag` can become `confirmed`. *Consequences:* the rule table is data not code; the gate is a required server-validated step. *Regulations:* CIRAS, JCI QPS.7. *Rule thresholds — OQ-02.*

**ADR-010 — Multi-tenancy by centre.**
*Context:* one organisation (MWS), many centres, with cluster grouping; centre admins see only their centre. *Decision:* every subject table carries `centre_id`; RLS enforces `centre_id = jwt.centre_id` (or cluster/super-admin scope) plus role checks; super-admin has cross-centre read. *Consequences:* data segregation is enforced at the database, not the application. *Regulations:* PDPA s.24.

---

## 7. Component library

Healthcare mode → **OneCare design system** (cite components by name): primary Button (one per section), StatusChip (clock state: warning → error), StageChip (lifecycle stage), mono font for NRIC/employee-ID, PDPA-classified fields masked by default. Pull detail from the OneCare context-pack. Implemented via shadcn/ui mapped to OneCare tokens.

---

## What's next
- `spec-builder-data` → `01-erd.md` (+ reconcile `02-data-fields-reference.md`)
- `spec-builder-contract` → `08-api-spec.yaml` + `09-test-plan.md`
- `werkdone-spec-qa` → review (Architecture, Deployment, Supabase Deployment QA)
