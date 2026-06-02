# 09 — Test Plan

**Project:** MWS IRMS · **Stage:** 05 / Phase 4 · **Version:** 0.1 — Draft · **Date:** 2026-06-01
Derived from `prd-irms.md`, `03-user-stories-irms.md`, `01-erd.md`, `08-api-spec.yaml`, `06-architecture.md`.
Non-finance domain: the finance "pricing engine / golden invoice" scenarios are replaced by the **SRE rule engine** and **72h clock** scenarios, which are the compliance-critical logic here.

---

## 1. Test framework

- **Vitest** — unit + integration tests
- **Supertest** — API contract tests against `08-api-spec.yaml`
- **Playwright** — E2E user journeys (reporter mobile offline→sync; reviewer triage→SRE→submission; approver sign-off)

---

## 2. Coverage targets

| Module | Target | Gate |
|---|---|---|
| Overall | 80% | CI fails below |
| **SRE rule engine + preventability gate** | **95%** | CI fails below (compliance-critical) |
| **72h clock + submission-status logic** | **95%** | CI fails below (compliance-critical) |
| Offline sync (idempotency) | 90% | CI fails below |
| Auth / RLS | 90% | CI warns below |

The two 95% modules are the IRMS equivalent of the finance pricing engine: a defect here is a missed statutory deadline.

---

## 3. Test scope

- **In scope:** unit, integration, API contract, E2E happy paths + key edge cases, schema invariants, RLS/tenant isolation, the SRE and clock logic, offline sync.
- **Out of scope:** load testing (separate effort, ties to NFR p95 targets), full accessibility audit (axe linting only in CI), multi-language copy (English-only at go-live).

---

## 4. TDD loop

```
1. Write the failing test for the behaviour (RED)
2. Implement until it passes (GREEN)
3. Refactor with the test as a safety net (REFACTOR)
4. Commit with a descriptive message
```
SRE rules, clock, and sync are written test-first — their seeded "golden incident" fixtures (§9) are the acceptance bar.

---

## 5. Authentication scenarios

- Valid JWT → 200.
- Expired JWT → 401.
- Missing JWT → 401.
- Wrong audience / tampered signature → 401.
- OTP: valid mobile + correct OTP → session; wrong OTP → generic failure with constant-time response (no account enumeration).
- Invite-token statement endpoint: valid unused token → 201; reused token → 409; expired/unknown token → 401.

---

## 6. CRUD + RLS scenarios

For each entity:
- **Validation failures:** missing mandatory `occurrence_date` → 422; `nric_last4` not matching `^[0-9]{3}[A-Z]$` → 422; full NRIC submitted → rejected/masked, never stored.
- **Authorisation:** reporter cannot classify severity (403); only reviewer/approver/quality can; only centre_admin/super_admin can write config.
- **Tenant isolation (by centre):** request for an incident in another centre → **404** (not 403 — do not reveal existence); list never returns cross-centre rows; super_admin can read cross-centre.
- **Reporter scope:** a reporter listing incidents sees only their own submissions.
- **Soft delete / retention:** archived incidents excluded from default queries; no hard-delete path exists.

---

## 7. Security scenarios

- **SPD never in list:** `GET /incidents` response contains no `sbar_*`, no `severity grade`, no `nric` field of any kind (only `nric_last4_masked` appears, and only in detail). Assert the list schema.
- **NRIC handling:** full NRIC never persisted; only `nric_last4` envelope columns exist; `nric_last4_masked` is what is displayed; full NRIC never appears in any export or log.
- **Log redaction:** drive an error through each clinical/PD field; assert none of the Pino-redacted keys (`02-data-fields-reference.md` §12) appear in captured logs.
- **Injection:** SQL-injection and XSS payloads in every free-text input (SBAR, statement body, action description, reason) are stored inertly and never executed/reflected.
- **Audit on sensitive ops:** every export and every clinical-field read writes an `audit_log` row with actor + reason where required; attempts to UPDATE/DELETE `audit_log` fail.

---

## 8. Domain scenarios — SRE rule engine & 72h clock (MANDATORY)

**SRE-01 — Preventability branching (the riskiest logic).**
Same incident type × severity, two runs: `preventability_answer = true` → `sre_flag = confirmed`, clock starts, MOH path enabled; `preventability_answer = false` (dismiss) → `sre_flag` stays `candidate→none`, dismissal reason logged, no clock. Assert both branches and that the gate is *required* (confirm without an answer → 422).

**SRE-02 — Clock-start boundary.**
`clock_start == occurrence_datetime` (not created_at, not classified_at). Off-by-one: an incident occurring at 00:00 vs 23:59 yields deadlines exactly 72h later. Late-discovery: an incident entered after its 72h window is flagged past-deadline-on-entry (handling per OQ-01) and surfaces immediately on the dashboard.

**SRE-03 — Submission status independent of stage (reported ≠ notified).**
With incident `stage = closed` but `submission_status != confirmed`, the breach job still fires at deadline. With `submission_status = confirmed` but `stage = investigation`, no statutory breach. Assert the two state machines are decoupled (changing one never mutates the other).

**SRE-04 — Offline idempotent sync.**
Submit the same `submission_uuid` twice (simulating a retried sync) → exactly one incident row; second call returns 200 with the existing record, not 201. Concurrent double-submit → unique-constraint protects against a duplicate.

**SRE-05 — Conditional SAC/RAM severity.**
Nursing-home centre + clinical type → SAC offered (RAM if configured); SCC/HCHH → RAM; non-clinical type → SAC not offered. `serious_impairment` required on every classification.

**SRE-06 — Isolated witness statements.**
Two invite tokens on one incident; collaborator A cannot read collaborator B's statement nor the incident record; each statement records submitter + timestamp; a used token cannot be reused.

**SRE-07 — Approval escalation & stand-in.**
Approver inaction past `timeout_hours` → auto-escalate + notify; configured stand-in receives the task; same person at L1 and L2 triggers the approver-conflict rule (behaviour per OQ-04).

---

## 9. Golden incident tests

Seed a fixture set of historical/synthetic incidents with known correct outcomes, run on Staging/UAT before go-live (the retrospective-SRE pilot). Each fixture: input incident JSON + expected `sre_flag`, expected clock/deadline, expected `submission_status` path, and `rules_applied`.

```
tests/__golden__/
├── fall-fracture-preventable-nh.json        → sre_flag=confirmed, clock starts, SAC grade
├── fall-fracture-nonpreventable-nh.json     → sre_flag dismissed (ambiguous case — must NOT auto-confirm)
├── medication-error-scc.json                → RAM grade, RCA mandatory above threshold
├── pressure-injury-hchh-late-discovery.json → past-deadline-on-entry flag
├── near-miss-no-harm.json                   → sre_flag=none, no clock
└── data-breach-cyber.json                   → PDPC 72h-from-assessment regime, NOT the clinical clock
```

The ambiguous fall-with-fracture fixture is the keystone test: it must reach the reviewer's preventability gate and **not** be auto-confirmed by type × severity alone (the historical failure mode).

---

## 10. Schema invariant tests (CI gates — block merge on failure)

Tailored to IRMS (not the finance set). Run against the migrated test DB.

| ID | Assertion |
|---|---|
| schema-001 | Every multi-tenant `irms` table has RLS enabled with SELECT/INSERT/UPDATE policies; DELETE denied (no policy) |
| schema-002 | Every subject table has an `*_audit_trg` AFTER INSERT/UPDATE/DELETE trigger |
| schema-003 | `irms.audit_log` has **no** UPDATE and **no** DELETE policy (append-only) |
| schema-004 | Every envelope-encrypted field has the 4 crypto columns (`*_ciphertext, *_key_id, *_encryption_version, *_encrypted_at`); `nric_last4` additionally has `*_masked` |
| schema-005 | No SPD column is type `bytea` and no pgsodium objects exist (app-layer envelope only) |
| schema-006 | `incidents` has `incidents_immutable_trg` BEFORE UPDATE; reporter-submitted columns cannot change once `stage >= submitted` |
| schema-007 | `submission_status` is not coupled to `stage` (no FK/derived/check constraint links them) |
| schema-008 | `incidents.submission_uuid` has a UNIQUE constraint (idempotent sync) |
| schema-009 | `clock_start` equals `occurrence_datetime` for SRE records (trigger-set, not app-set) |
| schema-010 | No column anywhere stores a full NRIC; only `nric_last4` envelope columns exist |
| schema-011 | `approvals.signed_at` and audit attribution columns are immutable (BEFORE UPDATE trigger blocks change) |

---

## 11. Test data

- **Synthetic only — never real PII.**
- NRIC: only the last-4 form, using fake values (e.g. `567A`); never a full NRIC in fixtures.
- Names: synthetic (`Resident Test-01`, `SN Test-02`).
- Dates: random within plausible ranges; explicit boundary fixtures for SRE-02.
- Centres: at least two centres of different types (nursing_home + scc) to exercise RLS isolation and SAC/RAM branching.
- Preventability: 50/50 split across SRE fixtures for branch coverage.

---

## 12. Performance benchmarks (tie to `06-architecture.md` NFRs)

- SRE rule evaluation on classify: < 50 ms.
- `GET /incidents` list (centre-scoped, 20/page) p95: < 800 ms.
- `GET /dashboard/compliance` (cluster) p95: < 1.2 s.
- Offline sync of one queued report on reconnect: < 3 s.
- Clock/deadline recompute job over all open SRE records: well within the alert cadence.

---

## What's next
- `werkdone-spec-qa` → API Spec QA + Test Plan QA. Critical checks: API parses as OpenAPI 3.0.3 (done — validated), field names match `01-erd.md` / `02-data-fields-reference.md`, no money fields, SPD excluded from list endpoints, no full-NRIC reveal endpoint (correct — never stored); test plan has 95% gates on the SRE engine + clock, golden incident fixtures present (incl. the ambiguous fall-with-fracture keystone), schema invariants numbered schema-001+.
