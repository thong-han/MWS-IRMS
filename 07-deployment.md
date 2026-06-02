# 07 — Deployment

**Project:** MWS IRMS · **Stage:** 05 / Phase 4 · **Version:** 0.1 — Draft · **Date:** 2026-06-01
Stack: Next.js 15 + Supabase + Vercel SG (see `06-architecture.md`). Supabase CLI deployment conventions.

---

## 1. Environments matrix

| Env | Purpose | Domain | Branch | Promotion |
|---|---|---|---|---|
| Dev (local) | Local development | localhost:3000 | feature branches | PR → staging |
| Preview | Per-PR deploy (Vercel) | auto preview URL | PR branches | merge → staging |
| Staging | Integration + UAT | staging.mws-irms.werkdone.sg | `staging` | manual promote → prod |
| Production | Live | mws-irms.werkdone.sg | `main` | tagged release |

UAT runs on Staging with synthetic data plus the seeded historical-SRE "golden incident" set (see `09-test-plan.md`). Production go-live: 29 Jul 2026.

---

## 2. Environment variables (names only — never commit values)

| Variable | Type | Secret? | Purpose | Source |
|---|---|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | string | No | Browser → Supabase REST/RPC | Supabase project |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | string | No | Browser auth with RLS | Supabase project |
| `SUPABASE_SERVICE_ROLE_KEY` | string | **Yes** | Server-side admin ops (never exposed to browser) | Supabase project |
| `SUPABASE_ACCESS_TOKEN` | string | **Yes** | CLI auth (CI only) | Supabase account access tokens |
| `SUPABASE_PROJECT_REF` | string | **Yes** | Target project for `supabase link` (CI only) | Supabase project URL |
| `SUPABASE_DB_PASSWORD` | string | **Yes** | Required for `supabase db push` (CI only) | Supabase DB settings |
| `ENCRYPTION_KEY_2026_Q3` | string (64-char hex) | **Yes** | App-layer envelope encryption (current key) | Generated, stored in Vercel + CI secrets |
| `ENCRYPTION_KEY_2026_Q4` | string (64-char hex) | **Yes** | Next rotation key | Generated (rotation) |

**Do NOT use:** `DATABASE_URL` (no direct DB connections — Supabase CLI handles migrations); `PGSODIUM_DEV_KEY_RAW` (pgsodium deprecated); `SUPABASE_MIGRATION_DB_URL`.

Encryption-key naming follows `ENCRYPTION_KEY_<KEY_ID>` so `*_key_id` columns can point at the key that sealed each row; rotation adds a new key and re-points new writes without rewriting history.

---

## 3. CI/CD pipeline (GitHub Actions)

Three workflows.

`.github/workflows/ci.yml` — on every PR: type-check, lint, unit + integration + contract tests (Vitest/Supertest), build. Fails the PR if coverage gates (see `09-test-plan.md`) are not met.

`.github/workflows/codeql.yml` — CodeQL security scanning + dependency review on PR and on `main` (Layer 1 of the MOH CSE pipeline).

`.github/workflows/migrate.yml` — on push to `main` touching `supabase/migrations/**`:

```yaml
name: Database Migrations
on:
  push:
    branches: [main]
    paths: ['supabase/migrations/**']
jobs:
  migrate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: supabase/setup-cli@v1
        with:
          version: latest
      - name: Link to project
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
        run: supabase link --project-ref ${{ secrets.SUPABASE_PROJECT_REF }}
      - name: Push migrations
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
          SUPABASE_DB_PASSWORD: ${{ secrets.SUPABASE_DB_PASSWORD }}
        run: supabase db push --include-all
```

Migrations live **only** in `supabase/migrations/` (one folder, atomic migrations — table + indexes + RLS + triggers in the same file). Naming: `YYYYMMDDHHMMSS_descriptive_name.sql` (UTC). Never `drizzle-kit migrate`; never `db/migrations/`. App deploys are handled by the Vercel Git integration (Preview on PR, Production on `main`).

---

## 4. Feature flags

Schema-affecting build gaps ship behind flags for gradual rollout:
- `ff_offline_sync` — offline capture + idempotent sync.
- `ff_sre_autoflag` — SRE rule engine + preventability gate.
- `ff_statutory_tracking` — 72h clock + MOH file + submission status.

Flags stored in an `irms.config` feature-flags row (centre-scoped where useful), toggleable by super-admin. Default OFF in Production until the retrospective-SRE pilot passes, then ON. This lets the deadline-tracking machinery be validated against seeded historical SREs before it governs live incidents.

---

## 5. Rollback procedure

Supabase has no `db push` rollback — migrations are **forward-only**.

- **Trigger criteria:** error rate >2% over 5 min, or compliance-dashboard/SRE-clock endpoints failing, or any data-integrity alarm on `audit_log` / submitted-incident immutability.
- **App rollback:** Vercel — promote the previous production deployment (instant).
- **Schema rollback:** Pattern B (compensating migration) for schema mistakes; Pattern A (Supabase PITR) for data corruption (emergency only, accepts data loss to the restore point); Pattern C (feature flag) for in-development features — disable the flag and fix forward.
- **Post-rollback integrity check:** run an `audit_log` query to confirm no submitted-incident rows were mutated and no `audit_log` rows were updated/deleted during the incident window; confirm every open SRE record still has a live clock and correct `submission_status`.
- **Comms:** notify the MWS project lead + WerkDone on-call; if any live SRE clock was affected, the reviewer/owner is notified directly so no statutory deadline is silently dropped.
- **Never** hand-edit applied migration files (creates divergence) — always a new compensating migration.

---

## 6. Region configuration

Singapore is labelled differently per platform; both must be set, both pointing to Singapore.

| Platform | Singapore label |
|---|---|
| Vercel | `sin1` |
| Supabase | `ap-southeast-1` |
| AWS (underlying) | `ap-southeast-1` |

`vercel.json`:
```json
{ "regions": ["sin1"] }
```

Supabase project region: **Singapore (ap-southeast-1)**, set at project creation. Setting Vercel to `ap-southeast-1` errors; setting Supabase to `sin1` is invalid. Attachments use Supabase Storage in the same region (PDPA residency).

---

## What's next
- `werkdone-spec-qa` → Deployment Spec QA + Supabase Deployment QA (checks: `supabase/migrations/` only, `supabase db push` not drizzle-kit, no `DATABASE_URL`, Vercel `sin1` vs Supabase `ap-southeast-1`, env vars names-only).
