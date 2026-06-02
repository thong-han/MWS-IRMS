# Project Structure — MWS IRMS

> Derived from completed engineering specs (`01`–`09`).
> Last reviewed: 2026-06-01 · Stack: Next.js 15 (App Router) + Supabase + Vercel SG.

## Overview

A single Next.js 15 repo serving two surfaces: an offline-capable **reporter** PWA (frontline mobile) and the **review portal** (web). Application logic lives in `lib/`, API routes under `app/api/v1/` (one `route.ts` per endpoint in `08-api-spec.yaml`), all schema in `supabase/migrations/`. This is a **non-finance** project — there is no `lib/money/`, no `lib/pricing-engine/`, no PayNow. The compliance-critical pure logic is the **SRE rule engine** (`lib/sre-engine/`) and the **72h clock** (`lib/clock/`), which carry the elevated 95% coverage target.

## Folder tree

```
mws-irms/
├── .github/
│   └── workflows/
│       ├── ci.yml                       # type-check, lint, test, build (PR)
│       ├── migrate.yml                  # supabase db push on main (migrations/**)
│       └── codeql.yml                   # CodeQL security scan
├── app/                                 # Next.js App Router
│   ├── (reporter)/                      # offline-capable mobile reporter PWA
│   │   ├── report/                      # new incident (client/staff fork, SBAR)
│   │   └── my-incidents/                # reporter's own submissions
│   ├── (portal)/                        # authenticated review portal
│   │   ├── dashboard/                   # compliance dashboard (nearest deadlines)
│   │   ├── incidents/                   # list + record (tabs: severity, RCA, actions, 72h reporting)
│   │   ├── statutory/                   # MOH file + submission status
│   │   ├── reports/                     # trends
│   │   └── configuration/               # types, matrices, SRE rules, approvers, retention
│   ├── api/
│   │   └── v1/
│   │       ├── incidents/
│   │       │   ├── route.ts             # POST (idempotent), GET (list, no SPD)
│   │       │   └── [id]/
│   │       │       ├── route.ts         # GET detail
│   │       │       ├── return/route.ts
│   │       │       ├── addendum/route.ts
│   │       │       ├── severity/route.ts
│   │       │       ├── sre-assessment/route.ts
│   │       │       ├── rca/route.ts
│   │       │       ├── statements/invite/route.ts
│   │       │       ├── actions/route.ts
│   │       │       ├── approvals/[level]/sign-off/route.ts
│   │       │       ├── statutory-submission/route.ts   # POST generate, PATCH status
│   │       │       └── export/route.ts
│   │       ├── statements/[token]/route.ts             # capability URL, no bearer
│   │       ├── followups/[id]/route.ts
│   │       ├── dashboard/compliance/route.ts
│   │       ├── reports/route.ts
│   │       └── config/
│   │           ├── incident-types/route.ts
│   │           └── sre-rules/route.ts
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   ├── sre-engine/                      # PURE, deterministic, effective-dated (ADR-009)
│   │   ├── index.ts                     # evaluate(type, severity, effectiveDate) → candidate?
│   │   ├── preventability.ts            # the mandatory gate before confirm
│   │   ├── types.ts
│   │   └── __tests__/
│   │       ├── golden/                  # seeded historical-SRE fixtures (incl. ambiguous fall-fracture)
│   │       └── rules/
│   ├── clock/                           # 72h compliance clock (ADR-007)
│   │   ├── index.ts                     # clock_start = occurrence; hours_to_deadline
│   │   ├── submission-status.ts         # generated→uploaded→confirmed (independent of stage)
│   │   └── breach.ts                    # breach detection job (reads submission_status)
│   ├── sync/                            # offline idempotent sync (ADR-008)
│   │   ├── queue.ts                     # IndexedDB local queue
│   │   └── reconcile.ts                 # submission_uuid dedupe on reconnect
│   ├── crypto/                          # app-layer envelope encryption (ADR-003)
│   │   ├── index.ts
│   │   ├── envelope.ts                  # encrypt/decrypt (4-col + 5-col patterns)
│   │   └── keys.ts                      # ENCRYPTION_KEY_<id> resolution + rotation
│   ├── sg/
│   │   └── nric.ts                      # last-4 capture + masking ONLY (never full NRIC)
│   ├── audit/
│   │   └── reveal.ts                    # clinical-field read with reason → audit_log
│   ├── statutory/
│   │   └── moh-file.ts                  # generate MOH SRE submission-format file
│   ├── supabase/
│   │   ├── server.ts                    # RLS-respecting server client
│   │   └── service-role.ts              # admin client (server-only, careful use)
│   └── incidents/                       # incident domain orchestration (lifecycle, stages)
│       └── ...
├── components/
│   ├── ui/                              # OneCare design-system re-exports (StatusChip, StageChip)
│   ├── reporter/                        # mobile capture composites
│   └── portal/                          # portal composites
├── db/
│   └── schema/                          # Drizzle schema (definition only — migrations via Supabase CLI)
│       ├── incidents.ts
│       ├── config.ts
│       └── audit.ts
├── supabase/
│   ├── migrations/                      # ALL schema changes here (only folder)
│   │   ├── 20260601120000_initial_schema.sql        # tables + indexes + RLS + triggers (atomic)
│   │   ├── 20260601121000_audit_log.sql
│   │   └── 20260601122000_seed_sre_rules_placeholder.sql   # OQ-02 — reseed when locked
│   └── config.toml
├── tests/
│   ├── unit/                            # mirrors lib/ (sre-engine, clock, sync, crypto, sg)
│   ├── integration/                     # API route tests (Supertest) mirroring app/api/v1/
│   ├── e2e/                             # Playwright (offline→sync; triage→SRE→submission; sign-off)
│   ├── golden/                          # golden-incident fixtures (also referenced by sre-engine)
│   └── invariants/                      # schema-001..011 (09-test-plan §10)
├── docs/                                # _shaper-summary.md, 00-index, 01-10, CLAUDE.md, PRD, microcopy
├── public/
├── package.json
├── tsconfig.json
├── next.config.mjs
├── vercel.json                          # { "regions": ["sin1"] }
├── .env.example                         # variable NAMES only (07-deployment §2)
└── README.md
```

## Folder purpose reference

- **`app/`** — App Router (not `pages/`). Two route groups: `(reporter)` for the offline PWA, `(portal)` for the web review surface. API routes are versioned under `app/api/v1/`, one `route.ts` per endpoint in `08-api-spec.yaml`.
- **`lib/sre-engine/`** — the pure, deterministic, effective-dated SRE evaluation plus the mandatory preventability gate. Golden fixtures are its acceptance bar. 95% coverage.
- **`lib/clock/`** — clock-start derivation, deadline math, and the `submission_status` machine kept independent of `stage`. 95% coverage.
- **`lib/sync/`** — offline queue + `submission_uuid` dedupe (idempotent reconnect).
- **`lib/crypto/`** — envelope encryption (4-col free-text, 5-col `nric_last4`); key resolution + rotation by `ENCRYPTION_KEY_<id>`.
- **`lib/sg/nric.ts`** — captures and masks the last 4 only; there is no full-NRIC path anywhere.
- **`lib/audit/`** — reveal/read helpers that write `audit_log` with a reason (the trigger writes the row; this records intent/reason for clinical reads and exports).
- **`lib/statutory/`** — generates the MOH submission-format file for manual upload.
- **`supabase/migrations/`** — the single source of truth for schema; table + indexes + RLS + triggers co-located per migration (atomic).
- **`tests/invariants/`** — the schema-001..011 CI gates that block merge.

## Key files

| File | Purpose |
|---|---|
| `vercel.json` | Region pin `["sin1"]` (Supabase is `ap-southeast-1` — set separately) |
| `.env.example` | Variable names from `07-deployment.md` §2; no `DATABASE_URL`, no pgsodium |
| `supabase/config.toml` | Supabase project config (region Singapore) |
| `lib/sre-engine/index.ts` | The riskiest logic in the system — type×severity → candidate, gated by preventability |
| `lib/clock/submission-status.ts` | Enforces "reported ≠ notified" |

## Mapping to specs

| Folder / file | Driven by spec |
|---|---|
| `app/api/v1/**/route.ts` | `08-api-spec.yaml` (one route file per endpoint) |
| `lib/sre-engine/`, `lib/clock/`, `lib/sync/` | `06-architecture.md` ADR-007/008/009 + `09-test-plan.md` SRE-01..07 |
| `lib/crypto/`, `lib/sg/nric.ts` | `02-data-fields-reference.md` (envelope fields) + ADR-003 |
| `db/schema/`, `supabase/migrations/` | `01-erd.md` (entities, triggers, RLS) + `07-deployment.md` (Supabase CLI) |
| `tests/golden/` | `09-test-plan.md` §9 golden incidents |
| `tests/invariants/` | `09-test-plan.md` §10 schema-001..011 |
| `app/(reporter)/`, `app/(portal)/` | `information-architecture-irms.md` (two-shell IA) |

## Conventions

- snake_case for all SQL identifiers (matches `01-erd.md`); camelCase TS variables; kebab-case filenames.
- One route file per endpoint, named `route.ts`.
- Test files mirror source (`lib/clock/breach.ts` → `tests/unit/clock/breach.test.ts`).
- ALL schema changes in `supabase/migrations/` only — never `db/migrations/`, never `drizzle-kit migrate`.
- Single business domain (incident management) → flat `lib/` domain folders, no `lib/finance|clinical` split.
- No finance modules: do not scaffold `lib/money/`, `lib/pricing-engine/`, or `lib/sg/paynow-qr.ts`.
