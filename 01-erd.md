# 01 — Entity Relationship Diagram

**Project:** MWS IRMS · **Stage:** 05 / Phase 4 · **Version:** 0.1 — Draft · **Date:** 2026-06-01
**Mode:** Healthcare · **Domain:** Non-finance. Schema namespace: `irms`. Companion: `02-data-fields-reference.md` (PDPA classification per field).

---

## 1. Mermaid ERD

Encrypted fields follow the envelope convention (§6); for readability the diagram shows the representative crypto columns on `affected_parties` and `incidents` and names the convention elsewhere.

```mermaid
erDiagram
    clusters ||--o{ centres : "groups"
    centres ||--o{ users : "staffs"
    centres ||--o{ incidents : "scopes"
    users ||--o{ incidents : "reports"
    incidents ||--o{ affected_parties : "involves"
    incidents ||--o{ severity_classifications : "classified by"
    incidents ||--o| rca : "investigated by"
    incidents ||--o{ statements : "witnessed by"
    incidents ||--o{ actions : "remediated by"
    actions ||--o{ followup_reviews : "reviewed at"
    incidents ||--o{ approvals : "approved via"
    incidents ||--o{ discussion_notes : "discussed in"
    incidents ||--o| statutory_submissions : "notified via"
    incidents ||--o{ attachments : "documented by"
    centres ||--o{ incident_types : "configures"
    incident_types ||--o{ incident_type_questions : "asks"
    centres ||--o{ severity_matrices : "configures"
    centres ||--o{ sre_rules : "configures"
    centres ||--o{ approver_matrices : "configures"
    centres ||--o{ retention_policies : "configures"

    clusters {
        uuid id PK
        text name
    }
    centres {
        uuid id PK
        uuid cluster_id FK
        text name
        text centre_type "nursing_home|scc|hchh|allied_health"
    }
    users {
        uuid id PK
        uuid centre_id FK
        text role "reporter|reviewer|approver|quality|centre_admin|super_admin"
        text display_name
        text employee_id
        text mobile_e164 "for OTP 2FA"
    }
    incidents {
        uuid id PK
        uuid centre_id FK
        text case_no UK "system-generated"
        uuid reporter_id FK
        text party_kind "client_related|staff_related"
        uuid incident_type_id FK
        timestamptz occurrence_datetime
        text location
        text clinical_narrative_ciphertext "envelope (SBAR+actions+factors+nok)"
        text clinical_narrative_key_id
        smallint clinical_narrative_encryption_version
        timestamptz clinical_narrative_encrypted_at
        bool nok_communicated
        bool serious_impairment "SPD enum, RLS+ROLE-CLINICAL"
        text sre_flag "none|candidate|confirmed"
        bool preventability_answer
        text preventability_reason_ciphertext "envelope"
        timestamptz clock_start "= occurrence_datetime (SRE)"
        uuid clock_owner_id FK
        text stage "draft|submitted|under_review|investigation|capa|closed|archived"
        text submission_uuid UK "client-generated, idempotent sync"
        timestamptz created_at
        uuid created_by FK
        timestamptz updated_at
        uuid updated_by FK
    }
    affected_parties {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text kind "resident|staff|other"
        text resident_name_ciphertext "envelope"
        text resident_name_key_id
        text nric_last4_ciphertext "envelope"
        text nric_last4_key_id
        smallint nric_last4_encryption_version
        timestamptz nric_last4_encrypted_at
        text nric_last4_masked "app-computed e.g. ****567A"
        text staff_name_ciphertext "envelope"
        text employee_id
        text other_freetext_ciphertext "envelope"
    }
    severity_classifications {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text matrix "SAC|RAM"
        text grade "SPD enum, RLS+ROLE-CLINICAL"
        uuid classified_by FK
        timestamptz classified_at
    }
    rca {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text method "five_why|fishbone"
        text root_cause_category "human|process|environment|equipment|system"
        text causal_factors_ciphertext "envelope"
        text root_causes_ciphertext "envelope"
    }
    statements {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text invite_token UK "isolated link"
        uuid submitter_id FK
        text body_ciphertext "envelope"
        timestamptz submitted_at "immutable"
    }
    actions {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text action_type "corrective|preventive"
        text description_ciphertext "envelope"
        uuid assignee_id FK
        date due_date
        text status "open|in_progress|done|overdue"
    }
    followup_reviews {
        uuid id PK
        uuid action_id FK
        uuid centre_id FK
        text interval "one_week|one_month|three_month"
        date due_date
        text outcome_ciphertext "envelope"
        text status "scheduled|done|overdue"
    }
    approvals {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text level "L1_rca|L2_capa|L3_closure|clinical_oversight"
        uuid approver_id FK
        uuid standin_id FK
        timestamptz signed_at "immutable"
        text escalation_state "pending|escalated|signed"
    }
    discussion_notes {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text body_ciphertext "envelope"
        uuid author_id FK
        timestamptz created_at
    }
    statutory_submissions {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text submission_status "generated|uploaded|confirmed"
        text moh_file_path "Supabase Storage"
        jsonb incident_snapshot "immutable snapshot at generate"
        timestamptz submitted_at
        uuid submitted_by FK
    }
    attachments {
        uuid id PK
        uuid incident_id FK
        uuid centre_id FK
        text storage_path
        text content_type
    }
    audit_log {
        uuid id PK
        uuid centre_id
        text table_name
        uuid record_id
        text action "INSERT|UPDATE|DELETE|REVEAL|EXPORT|SUBMIT|RETURN|ADDENDUM"
        jsonb before_data
        jsonb after_data
        uuid actor_user_id
        text reason "required for REVEAL/EXPORT/RETURN"
        timestamptz created_at
    }
    incident_types {
        uuid id PK
        uuid centre_id FK
        text name
        text party_kind
        bool active
    }
    incident_type_questions {
        uuid id PK
        uuid incident_type_id FK
        text question
        text answer_type
    }
    severity_matrices {
        uuid id PK
        uuid centre_id FK
        text matrix "SAC|RAM"
        jsonb grid "type x severity grid"
        date effective_from
        date effective_to
    }
    sre_rules {
        uuid id PK
        uuid centre_id FK
        uuid incident_type_id FK
        text min_grade
        bool requires_preventability "gate before confirm"
        date effective_from
        date effective_to
    }
    approver_matrices {
        uuid id PK
        uuid centre_id FK
        text level
        uuid approver_id FK
        uuid standin_id FK
        int timeout_hours
    }
    retention_policies {
        uuid id PK
        uuid centre_id FK
        text category "active|archive|audit"
        int retain_years
        bool archive_not_purge
    }
```

---

## 2. Entity index

| Entity | Purpose | PK | Soft delete | Audit | PDPA footprint |
|---|---|---|---|---|---|
| clusters | Cluster grouping of centres | uuid | n/a | No | NP |
| centres | Tenant unit (NH/SCC/HCHH/Allied) | uuid | `active` | Yes | NP |
| users | Staff accounts + role | uuid | `active` | Yes | PD |
| incidents | Incident record (core) | uuid | `stage=archived` | Yes (trigger) | PD + SPD |
| affected_parties | Resident/staff/other involved | uuid | with parent | Yes | PD (NRIC-last4) |
| severity_classifications | SAC/RAM grade rows | uuid | with parent | Yes | SPD |
| rca | Root-cause analysis | uuid | with parent | Yes | PD as SPD |
| statements | Isolated witness statements | uuid | with parent | Yes | PD as SPD |
| actions | CAPA items | uuid | with parent | Yes | PD as SPD |
| followup_reviews | 1wk/1mo/3mo reviews | uuid | with parent | Yes | PD as SPD |
| approvals | 4-level sign-off | uuid | never (immutable) | Yes | PD |
| discussion_notes | Committee/discussion trail | uuid | never | Yes | PD as SPD |
| statutory_submissions | MOH file + submission status | uuid | never | Yes | SPD |
| attachments | Files | uuid | with parent | Yes | PD as SPD |
| audit_log | Append-only evidence trail | uuid | **never** | n/a (is the log) | PD + SPD |
| incident_types / _questions | Taxonomy config | uuid | `active` | Yes | NP |
| severity_matrices | SAC/RAM grids (effective-dated) | uuid | effective_to | Yes | NP |
| sre_rules | SRE rule table (effective-dated) | uuid | effective_to | Yes | NP |
| approver_matrices | Approver + stand-in per level | uuid | n/a | Yes | PD (refs) |
| retention_policies | Retention config | uuid | n/a | Yes | NP |

---

## 3. Relationship summary

- `centres → incidents` (RESTRICT): never delete a centre with incidents.
- `incidents → affected_parties / severity_classifications / rca / statements / actions / approvals / discussion_notes / attachments` (CASCADE on archive, never hard-delete): children belong to the incident; archival cascades, deletion is forbidden by retention.
- `actions → followup_reviews` (CASCADE).
- `incidents → statutory_submissions` (RESTRICT): a submission, once generated, is immutable evidence.
- `users` referenced by `reporter_id / clock_owner_id / assignee_id / approver_id / standin_id / submitted_by / created_by / updated_by` (SET NULL on user deactivation — keep historical attribution via audit_log even if a user is removed; users are soft-deleted via `active`, not hard-deleted).
- Config tables (`incident_types`, `severity_matrices`, `sre_rules`, `approver_matrices`, `retention_policies`) are centre-scoped; `incidents` reference type by FK; severity/SRE rules are resolved by lookup at classification time and the resolved values are stored on the incident/classification rows (so later config edits never rewrite history).

---

## 4. Schema namespace

```sql
CREATE SCHEMA IF NOT EXISTS irms;
SET search_path TO irms, public;
```

All tables in `irms` (never `public`).

---

## 5. Common columns pattern

Every multi-tenant subject table includes:
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
centre_id   uuid NOT NULL REFERENCES irms.centres(id),
created_at  timestamptz NOT NULL DEFAULT now(),
created_by  uuid NOT NULL REFERENCES irms.users(id),
updated_at  timestamptz NOT NULL DEFAULT now(),
updated_by  uuid NOT NULL REFERENCES irms.users(id)
```
`centre_id` is the tenant key for RLS. Audit attribution columns are immutable (ADR-006).

---

## 6. Encryption pattern — app-layer envelope encryption (ADR-003)

**5-column variant (discrete value with a meaningful mask) — `nric_last4`:**
```sql
ALTER TABLE irms.affected_parties
  ADD COLUMN nric_last4_ciphertext text,           -- base64(IV || ciphertext || authTag)
  ADD COLUMN nric_last4_key_id text,                -- which ENCRYPTION_KEY_<id> sealed this row
  ADD COLUMN nric_last4_encryption_version smallint,-- algorithm version
  ADD COLUMN nric_last4_encrypted_at timestamptz,
  ADD COLUMN nric_last4_masked text;                -- app-computed at write, e.g. '****567A'
```
Only the **last 4** characters are ever captured; the full NRIC is never stored or exported.

**4-column variant (free-text clinical narrative, no meaningful mask):** `*_ciphertext`, `*_key_id`, `*_encryption_version`, `*_encrypted_at` — applied to: `incidents.clinical_narrative` (JSONB bundle of SBAR + immediate_actions + contributing_factors + nok_notes), `incidents.preventability_reason`, `affected_parties.resident_name`, `affected_parties.staff_name`, `affected_parties.other_freetext`, `statements.body`, `rca.causal_factors`, `rca.root_causes`, `actions.description`, `followup_reviews.outcome`, `discussion_notes.body`.

Encrypted free-text is **not** searchable — acceptable because trend/dashboard queries run on structured fields (§7), not narrative (ADR-003).

**Anti-pattern (REJECT):** `ADD COLUMN nric_full bytea` (pgsodium). Never store full NRIC; never use `bytea`/pgsodium.

**Queryable clinical enums (ADR-004) are NOT envelope-encrypted:** `severity_classifications.grade`, `incidents.serious_impairment`, `incidents.sre_flag` — plaintext enums protected by RLS + `ROLE-CLINICAL` + audit-log-on-read, because the dashboard and SRE rule engine must filter/aggregate them.

---

## 7. Index strategy

```sql
CREATE INDEX incidents_centre_idx        ON irms.incidents (centre_id);
CREATE INDEX incidents_stage_idx         ON irms.incidents (stage);
CREATE INDEX incidents_sre_open_idx      ON irms.incidents (clock_start)
  WHERE sre_flag = 'confirmed';                       -- compliance dashboard: nearest deadline
CREATE INDEX incidents_occurrence_idx    ON irms.incidents (occurrence_date);
CREATE UNIQUE INDEX incidents_submission_uuid_uk ON irms.incidents (submission_uuid); -- idempotent sync
CREATE INDEX incidents_reporter_idx      ON irms.incidents (reporter_id);             -- reporter "my incidents"
CREATE INDEX severity_incident_idx       ON irms.severity_classifications (incident_id);
CREATE INDEX actions_incident_idx        ON irms.actions (incident_id);
CREATE INDEX followups_due_idx           ON irms.followup_reviews (due_date) WHERE status <> 'done';
CREATE INDEX approvals_incident_idx      ON irms.approvals (incident_id);
CREATE INDEX statutory_status_idx        ON irms.statutory_submissions (submission_status);
CREATE INDEX audit_record_idx           ON irms.audit_log (record_id);
CREATE INDEX audit_table_action_idx     ON irms.audit_log (table_name, action);
```

---

## 8. Trigger inventory

| Table | Trigger | Fires | Function | Purpose |
|---|---|---|---|---|
| all subject tables | `*_audit_trg` | AFTER INSERT/UPDATE/DELETE | `write_audit_log()` | Append-only audit (ADR-005) |
| incidents | `incidents_immutable_trg` | BEFORE UPDATE | `prevent_report_mutation_after_submit()` | Reporter columns frozen once `stage >= submitted` (ADR-006) |
| incidents | `incidents_clock_trg` | BEFORE INSERT/UPDATE | `set_clock_start()` | `clock_start := occurrence_datetime` when sre_flag→candidate/confirmed (ADR-007) |
| approvals | `approvals_immutable_trg` | BEFORE UPDATE | `prevent_signed_mutation()` | `signed_at`/approver immutable once signed |
| statements | `statements_immutable_trg` | BEFORE UPDATE | `prevent_submitted_mutation()` | Submitted statement immutable |
| statutory_submissions | `statutory_snapshot_trg` | BEFORE INSERT | `snapshot_incident()` | Freeze `incident_snapshot` JSONB at generate (ADR-006) |
| actions | `actions_followup_trg` | AFTER INSERT | `schedule_followups()` | Create 1wk/1mo/3mo `followup_reviews` |
| audit_log | (no triggers) | — | — | Append-only; **no UPDATE/DELETE policy** |

`write_audit_log()`, `prevent_*`, `set_clock_start()`, `snapshot_incident()`, `schedule_followups()` are defined in the same migration as their tables (atomic — see `07-deployment.md` §3).

---

## 9. RLS policy per table

Every subject table enables RLS. Canonical centre-scoped policies (JWT carries `centre_id`, `cluster_id`, `role`):

```sql
ALTER TABLE irms.incidents ENABLE ROW LEVEL SECURITY;

-- SELECT: same centre + a portal role; super_admin cross-centre; reporters see own only
CREATE POLICY incidents_select ON irms.incidents FOR SELECT USING (
  (auth.jwt() ->> 'role') = 'super_admin'
  OR (centre_id = (auth.jwt() ->> 'centre_id')::uuid AND (auth.jwt() ->> 'role') IN
        ('reviewer','approver','quality','centre_admin'))
  OR (reporter_id = (auth.jwt() ->> 'user_id')::uuid)          -- reporter's own
);
-- INSERT: reporter creating in own centre
CREATE POLICY incidents_insert ON irms.incidents FOR INSERT WITH CHECK (
  centre_id = (auth.jwt() ->> 'centre_id')::uuid
);
-- UPDATE: reviewer/approver/quality in centre (column-level immutability enforced by trigger)
CREATE POLICY incidents_update ON irms.incidents FOR UPDATE USING (
  centre_id = (auth.jwt() ->> 'centre_id')::uuid
  AND (auth.jwt() ->> 'role') IN ('reviewer','approver','quality','centre_admin')
);
-- DELETE: forbidden (no policy → denied; retention via stage=archived)
```

Per-table notes:
- **Clinical free-text / severity / sre_flag:** read access additionally requires a clinical role at the application layer (`ROLE-CLINICAL`); reads are audit-logged (`AL-RW`).
- **audit_log:** SELECT for `quality`/`super_admin`/auditor only; **no INSERT policy** for app roles (only the trigger's `SECURITY DEFINER` function writes); **no UPDATE/DELETE policy** (append-only).
- **statements (collaborator link):** a scoped token grants INSERT to one statement row only; no SELECT of the incident or other statements (isolation, US-08/Story 4.2).
- Config tables: SELECT for all centre roles; write for `centre_admin`/`super_admin` only.

---

## 10. Audit log table

```sql
CREATE TABLE irms.audit_log (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  centre_id      uuid NOT NULL,
  table_name     text NOT NULL,
  record_id      uuid NOT NULL,
  action         text NOT NULL,   -- INSERT|UPDATE|DELETE|REVEAL|EXPORT|SUBMIT|RETURN|ADDENDUM|SIGN_OFF
  before_data    jsonb,
  after_data     jsonb,
  actor_user_id  uuid REFERENCES irms.users(id),
  actor_ip       inet,
  actor_session_id text,
  reason         text,            -- required for REVEAL/EXPORT/RETURN
  created_at     timestamptz NOT NULL DEFAULT now()
);
-- written ONLY by write_audit_log() (SECURITY DEFINER); append-only (no UPDATE/DELETE policy)
```

---

## 11. SRE rules as configuration data (ADR-009)

`sre_rules` is effective-dated lookup data, seeded by SQL migration (not application code), evaluated at classification time:

- **Lookup key:** `incident_type_id`, `min_grade` (SAC/RAM threshold).
- **Result:** sets `sre_flag = 'candidate'`; `requires_preventability = true` means the reviewer must answer the preventability gate before `sre_flag` can become `'confirmed'`.
- **Effective dating:** `effective_from` / `effective_to`; the resolved decision is recorded on the incident so later rule edits never rewrite a historical flag.

Thresholds (`min_grade`, which types require the gate) are **OQ-02** — seed values are placeholders until Quality/Clinical confirm; the migration name will cite the source criteria when locked.

---

## What's next
- `02-data-fields-reference.md` — reconciled to these column names (already produced in Stage 3; see its Stage-4 reconciliation note).
- `spec-builder-contract` → `08-api-spec.yaml` (field names match this ERD) + `09-test-plan.md` (schema invariants reference §8/§9).
- `werkdone-spec-qa` → ERD Spec QA (checks: envelope encryption not pgsodium, audit via triggers, every table RLS, append-only audit_log, every field PDPA-classified in doc 02).
