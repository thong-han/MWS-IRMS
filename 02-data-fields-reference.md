# 02 — Data Fields Reference (PDPA / MOH CSE Annotated)

**Project:** MWS IRMS — Incident Reporting & Management System (Phase 1)
**Version:** 0.1 — DRAFT — **pending DPIA approval**
**Date:** 2026-06-01
**Compliance status:** No project DPIA exists yet. Classifications below apply the conservative default (classify upward when uncertain). All classifications are provisional until ratified against the project DPIA. Items marked *DPO-review* warrant explicit sign-off.

> **Stage 4 reconciliation note (2026-06-01):** This reference has been reconciled to the data model in `01-erd.md`. Field names here map to the `irms` schema columns in the ERD; where a field is envelope-encrypted, the physical storage is the 4- or 5-column pattern defined in `01-erd.md` §6 (e.g. `nric_last4` → `nric_last4_ciphertext/_key_id/_encryption_version/_encrypted_at/_masked`; clinical free-text bundled into `incidents.clinical_narrative_*`). The classifications, PII levels, and protection tags below stand unchanged. Two engineering decisions from `06-architecture.md` are reflected: (ADR-003) free-text SPD is envelope-encrypted and therefore not searchable — trend analytics run on the structured NP enums (`incident_type`, `severity_classifications.grade`, `rca.root_cause_category`, `location`, `centre_id`); (ADR-004) the queryable clinical enums `severity grade`, `serious_impairment`, and `sre_flag` are protected by RLS + `ROLE-CLINICAL` + `AL-RW` rather than envelope encryption. The Pino log-redaction list for these fields is maintained in §12.

---

## 1. Reading guide — the five compliance columns

Every field carries five compliance columns alongside the product columns (label, type, required).

- **Classification** — `PD` (Personal Data) · `SPD` (Sensitive Personal Data — health/clinical) · `NP` (Non-Personal). Free-text fields that may hold clinical content are classified **PD treated as SPD**.
- **PII Level** — `Direct` (identifies alone) · `Indirect` (identifies with 1–2 fields) · `Quasi` (re-identification in combination) · `None`.
- **Protection** — operational control tags (glossary in §8).
- **Source** — where the field originates (reporter, reviewer, system, derived, regulator).
- **Retention** — pointer to a retention category (period lives in the retention policy, doc 13): `Active` · `Archive` · `Audit` · `Operational`.

Minimum protection floors: every PD field ≥ `E, AL-W`; every SPD field ≥ `E, AL-RW, EX-R, MASK-LOG`; every Direct identifier ≥ `E, AL-RW, EX-R, MASK-LOG`.

---

## 2. Subject fields by lifecycle stage

### Stage A — Reporting (incident capture)

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| case_no | text | sys | NP | None | `AL-W, IMMUTABLE` | System | Audit |
| party_kind (client/staff) | enum | yes | NP | None | `AL-W` | Reporter | Active |
| incident_type | enum (ref) | yes | NP | None | `AL-W` | Reporter | Active |
| occurrence_date | date | yes | NP | None | `AL-W` | Reporter | Active |
| occurrence_time | time | no | NP | None | `AL-W` | Reporter | Active |
| location | text | yes | PD | Indirect | `E, AL-W` | Reporter | Active |
| sbar_situation | free text | yes | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT, ROLE-CLINICAL` | Reporter | Active |
| sbar_background | free text | yes | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT, ROLE-CLINICAL` | Reporter | Active |
| sbar_assessment | free text | yes | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT, ROLE-CLINICAL` | Reporter | Active |
| sbar_recommendation | free text | yes | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT, ROLE-CLINICAL` | Reporter | Active |
| immediate_actions | free text | no | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT` | Reporter | Active |
| contributing_factors | free text | no | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, MASK-EXPORT-OPT` | Reporter | Active |
| nok_communicated | bool | yes | NP | None | `AL-W` | Reporter | Active |
| nok_communication_notes | free text | no | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN` | Reporter | Active |
| attachments | file[] | no | **PD as SPD** | Indirect | `E, AL-RW, EX-R, ROLE-CLINICAL, MASK-LOG` | Reporter | Active |

#### Affected party (polymorphic sub-record)

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| affected.kind (resident/staff/other) | enum | yes | NP | None | `AL-W` | Reporter | Active |
| affected.resident_name | text (free) | cond | PD | Direct | `E, AL-RW, EX-R, MASK-LOG` | Reporter | Active |
| affected.nric_last4 | text (masked) | cond | PD | Direct | `E, AL-RW, EX-FORBID (full), MASK-DEFAULT, MASK-LOG` | Reporter | Active |
| affected.staff_name | text | cond | PD | Direct | `E, AL-RW, EX-R, MASK-LOG` | Reporter | Active |
| affected.employee_id | text | cond | PD | Indirect | `E, AL-W, EX-R` | Reporter | Active |
| affected.other_freetext (NOK/visitor/vendor) | free text | cond | PD | Indirect | `E, AL-W, UI-WARN` | Reporter | Active |

*NRIC non-negotiable: only the last 4 characters are stored, masked by default; the full NRIC is never persisted or exported. If a full NRIC ever arrives (e.g. via attachment OCR), it must be masked before persistence. — DPO-review.*

### Stage B — Triage & severity

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| reporter_id | ref → user | sys | PD | Indirect | `E, AL-W` | System | Active |
| reviewer_id | ref → user | sys | PD | Indirect | `E, AL-W` | System | Active |
| severity_matrix (SAC/RAM) | enum | yes | NP | None | `AL-W` | Reviewer | Active |
| severity_grade | text | yes | SPD | Indirect | `E, AL-RW, EX-R, ROLE-CLINICAL, MASK-LOG` | Reviewer | Active |
| serious_impairment | bool | yes | SPD | Indirect | `E, AL-RW, EX-R, ROLE-CLINICAL` | Reviewer | Active |
| sre_flag (none/candidate/confirmed) | enum | yes | SPD | Indirect | `E, AL-RW, EX-R, ROLE-CLINICAL, ALERT-DPO` | Reviewer | Active |
| preventability_answer | bool | cond | SPD | Indirect | `E, AL-RW, EX-R, ROLE-CLINICAL` | Reviewer | Active |
| preventability_reason | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, ROLE-CLINICAL` | Reviewer | Active |

### Stage C — Compliance / statutory

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| clock_start_datetime | datetime | sys | NP | None | `AL-W, IMMUTABLE` | Derived (= occurrence) | Audit |
| clock_owner_id | ref → user | sys | PD | Indirect | `E, AL-W` | System | Active |
| submission_status (generated/uploaded/confirmed) | enum | cond | NP | None | `AL-W` | Reviewer | Audit |
| moh_file_ref | file | cond | **PD as SPD** | Direct (in context) | `E, AL-RW, EX-R, ROLE-CLINICAL, ALERT-DPO` | System | Audit |
| submitted_at | datetime | cond | NP | None | `AL-W, IMMUTABLE` | Reviewer | Audit |
| submitted_by | ref → user | cond | PD | Indirect | `E, AL-W, IMMUTABLE` | Reviewer | Audit |

### Stage D — Investigation / RCA & statements

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| rca_method (5-Why/Fishbone) | enum | cond | NP | None | `AL-W` | Reviewer | Active |
| root_cause_category | enum | cond | NP | None | `AL-W` | Reviewer | Active |
| causal_factors | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, ROLE-CLINICAL` | Reviewer | Active |
| root_causes | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, ROLE-CLINICAL` | Reviewer | Active |
| statement.submitter_id | ref/invited | cond | PD | Indirect | `E, AL-RW` | System/invited | Active |
| statement.body | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, ROLE-CLINICAL, MASK-EXPORT-OPT` | Witness | Active |
| statement.submitted_at | datetime | cond | NP | None | `AL-W, IMMUTABLE` | System | Audit |

### Stage E — CAPA, follow-up & approvals

| Field | Type | Req | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|---|
| action.type (corrective/preventive) | enum | cond | NP | None | `AL-W` | HON | Active |
| action.description | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN` | HON | Active |
| action.assignee_id | ref → user | cond | PD | Indirect | `E, AL-W` | HON | Active |
| action.due_date | date | cond | NP | None | `AL-W` | HON | Active |
| action.status | enum | cond | NP | None | `AL-W` | HON | Active |
| followup.schedule (1wk/1mo/3mo) | enum | sys | NP | None | `AL-W` | System | Active |
| followup.outcome | free text | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN` | Reviewer | Active |
| approval.level | enum | sys | NP | None | `AL-W` | System | Audit |
| approval.approver_id | ref → user | cond | PD | Indirect | `E, AL-W, IMMUTABLE` | System | Audit |
| approval.standin_id | ref → user | cond | PD | Indirect | `E, AL-W` | Admin (manual) | Active |
| approval.signed_at | datetime | cond | NP | None | `AL-W, IMMUTABLE` | System | Audit |
| approval.escalation_state | enum | sys | NP | None | `AL-W` | System | Active |
| discussion_note.body | free text/attachment | cond | **PD as SPD** | Indirect | `E, AL-RW, EX-R, UI-WARN, ROLE-CLINICAL` | Committee | Audit |

---

## 3. Audit attribution fields (IMMUTABLE)

| Field | Type | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|
| createdAt | datetime | NP | None | `AL-W, IMMUTABLE` | System | Audit |
| createdBy | ref → user | PD | Indirect | `E, AL-W, IMMUTABLE` | System | Audit |
| updatedAt | datetime | NP | None | `AL-W, IMMUTABLE` | System | Audit |
| updatedBy | ref → user | PD | Indirect | `E, AL-W, IMMUTABLE` | System | Audit |
| history (before/after snapshots) | json | **PD as SPD** | Indirect | `E, AL-RW, IMMUTABLE, ROLE-AUDIT` | System | Audit |

*If the platform cannot enforce row-level immutability at the schema level, this is a gap to flag to the DPO with a compensating control (e.g. append-only table + DB trigger). — DPO-review.*

---

## 4. Archive / terminal-state fields

| Field | Type | Classification | PII | Protection | Source | Retention |
|---|---|---|---|---|---|---|
| stage (reported→…→closed) | enum | NP | None | `AL-W` | System | Audit |
| closed_at | datetime | NP | None | `AL-W, IMMUTABLE` | System | Audit |
| closed_by | ref → user | PD | Indirect | `E, AL-W, IMMUTABLE` | System | Audit |
| archivedAt | datetime | NP | None | `AL-W, IMMUTABLE` | System | Archive |
| archivedBy | ref → user | PD | Indirect | `E, AL-W, IMMUTABLE` | System/Admin | Archive |
| legal_hold | bool | NP | None | `AL-RW, ALERT-DPO` | Admin | Audit |

---

## 5. Enum value tables with onward-flow annotations

**party_kind:** `client_related` · `staff_related` — staff_related routes to the WSH/staff template; no onward external flow at go-live (SRP linkage is a note only, no HR integration).

**sre_flag:**
| Value | Onward flow / consequence |
|---|---|
| none | No statutory action |
| candidate | Activates preventability gate; no external flow yet |
| confirmed | **Cross-controller flow to MOH/AIC** — starts 72h clock, enables MOH submission file. Lawful basis: statutory reporting obligation (not consent). Must be authorised in the DPIA. — DPO-review |

**submission_status:** `generated` → `uploaded` → `confirmed`. `confirmed` records the completed cross-controller transmission to MOH; tracked independently of `stage`.

**root_cause_category:** `human` · `process` · `environment` · `equipment` · `system` — internal only; no onward flow.

**approval.level:** `L1_rca` · `L2_capa` · `L3_closure` · `clinical_oversight` — internal routing; each transition writes an immutable approval record.

**severity_matrix:** `SAC` (drives nursing-home external/MOH reporting consideration) · `RAM` (internal). SAC grade reaching defined thresholds contributes to SRE candidacy evaluation.

---

## 6. CSV / external interface aliases

No inbound external interface at go-live (standalone; no EC-CARE/NEHR/HRIQ). The only external interface is the **outbound MOH SRE submission file** (manual upload). There is no resident-master CSV import — resident identity is captured as free text + NRIC-last-4.

---

## 7. Export field protection

Applies to PDF/Excel/Word audit packs and the MOH SRE submission file.

| Export field group | On-export protection |
|---|---|
| Full NRIC | `EX-FORBID` — never exported under any condition (only last-4, masked, where required) |
| Resident name, staff name | `EX-R` — export requires export role; masking offered as a choice (`MASK-EXPORT-OPT`) |
| SBAR / narrative / RCA / statements / notes (PD as SPD) | `EX-R, ROLE-CLINICAL`; `MASK-EXPORT-OPT` for circulation copies |
| severity, serious_impairment, sre_flag (SPD) | `EX-R, ROLE-CLINICAL`; bulk export triggers `ALERT-DPO` |
| MOH SRE file (statutory) | `EX-R`; transmission is a statutory cross-controller flow — log under `AL-RW`, `ALERT-DPO` |
| case_no, dates, status, stage (NP) | Exportable; no masking required |

---

## 8. Protection Levels Reference (tag glossary)

| Tag | Meaning |
|---|---|
| `E` | Encrypted at rest and in transit |
| `AL-W` | Audit log on write |
| `AL-RW` | Audit log on read AND write (SPD) |
| `EX-R` | Restricted on export (requires export role) |
| `EX-FORBID` | Forbidden on export under any condition (full NRIC) |
| `MASK-LOG` | Masked/redacted in any system log or error message |
| `MASK-DEFAULT` | Stored masked by default; full value never persisted |
| `MASK-EXPORT-OPT` | Masking on export offered as a user choice |
| `UI-WARN` | UI warns at entry that the field is sensitivity-treated (do not enter free clinical detail unnecessarily) |
| `ROLE-CLINICAL` | Read access requires clinical role |
| `ROLE-AUDIT` | Read access requires auditor role |
| `ALERT-DPO` | Bulk access/export or statutory transmission alerts the DPO |
| `IMMUTABLE` | Cannot be modified after creation |

---

## 9. Compliance cross-references

| Field group | Risk (DPIA — to be created) | Other documents |
|---|---|---|
| Free-text SBAR / narrative / notes / statements | **R-FREETEXT** (equiv. FIT-Kit R-13): staff may enter clinical content into operationally-classified fields — mitigated by `PD as SPD` + `UI-WARN` | DPIA [TBD]; consent workflow [TBD] |
| NRIC-last-4 | Re-identification via partial identifier + name | DPIA [TBD]; doc 13 retention |
| sre_flag = confirmed; moh_file_ref; submission_status | Cross-controller transmission to MOH/AIC — lawful basis is statutory obligation | DPIA [TBD] (must authorise onward transmission) |
| Audit + approval + history (IMMUTABLE) | Tamper-evidence / chain of evidence | ISO 27035; medico-legal SOP |
| Retention categories (Active/Archive/Audit) | Over-/under-retention | doc 13 retention (3yr-from-audit default; RFP 10yr conflict — OQ-07) |

---

## 10. Field-level lifecycle summary

| Field group | Entry | Storage | Read roles | Export roles | Purge trigger |
|---|---|---|---|---|---|
| Incident core (NP) | Reporter (mobile) | Encrypted | Reviewer, quality, admin (centre-scoped) | Export role | Retention schedule (Active→Archive) |
| Resident identity (PD, NRIC-last-4) | Reporter | Encrypted, masked | Reviewer, clinical | None (NRIC full forbidden) | With incident record per retention |
| SBAR / narrative / RCA / statements (PD as SPD) | Reporter / reviewer / witness | Encrypted | Clinical role | Export role + masking option | With incident record per retention |
| Severity / SI / sre_flag (SPD) | Reviewer | Encrypted | Clinical role | Export role (ALERT-DPO on bulk) | With incident record per retention |
| Statutory (MOH file, submission_status) | Reviewer / system | Encrypted | Clinical, audit | Export role (statutory) | Audit retention |
| Audit / approval / history (IMMUTABLE) | System | Append-only | Audit role | Audit role | Audit retention (never silent purge) |

---

## 11. Change control

Process for changing any field's annotation:
1. Raise a change request describing the field and the proposed annotation change.
2. Assess PDPA/MOH CSE impact (classification, PII level, protection).
3. Update the DPIA entry for the field (once the DPIA exists).
4. DPO reviews and approves the change.
5. Update this document and increment the version.
6. Propagate to ERD (doc 01), API spec, and code (validation, masking, export rules).
7. Log the change below.

| Date | Field | Change | Approved by | Version |
|---|---|---|---|---|
| 2026-06-01 | — | Initial draft (pending DPIA) | — | 0.1 |

---

## 12. Pino log-redaction list

Every PD-Direct and SPD field must be excluded from application logs and error messages (`MASK-LOG`). The Pino redactor configuration:

```typescript
redact: [
  // NRIC (last-4 only ever stored; never log even masked)
  'nric', 'nricLast4', 'nric_last4', 'nric_last4_ciphertext', 'nric_last4_masked',
  // Identities
  'resident_name', 'resident_name_ciphertext', 'staff_name', 'staff_name_ciphertext',
  'other_freetext_ciphertext',
  // Clinical free-text (SPD)
  'clinical_narrative', 'clinical_narrative_ciphertext',
  'sbar', 'sbar_situation', 'sbar_background', 'sbar_assessment', 'sbar_recommendation',
  'immediate_actions', 'contributing_factors', 'nok_communication_notes',
  'preventability_reason', 'preventability_reason_ciphertext',
  'statement_body', 'body_ciphertext',
  'causal_factors_ciphertext', 'root_causes_ciphertext',
  'action_description', 'description_ciphertext', 'outcome_ciphertext',
  'discussion_note_body',
  // Clinical enums (do not log values)
  'severity_grade', 'serious_impairment', 'sre_flag',
  // Crypto material
  'req.headers.authorization', '*.encryption_key', 'ENCRYPTION_KEY_*',
]
```

Ciphertext columns are never logged (they leak nothing without the key, but logging them invites mistakes). Decryption events and any export are themselves audit-logged (`AL-RW` / `EXPORT` actions) but never write the cleartext to application logs.

---

## Summary of what was applied (for DPO review)

- **Conservative defaults** applied throughout (no DPIA yet). All SBAR/narrative/notes/statement fields classified **PD treated as SPD** with `UI-WARN`, per the free-text rule.
- **NRIC** handled as last-4 only, masked by default, full NRIC never stored or exported.
- **sre_flag = confirmed**, **moh_file_ref**, and **submission_status** flagged as a **cross-controller flow to MOH/AIC** requiring explicit DPIA authorisation; lawful basis is statutory obligation, not consent.
- **Audit, approval, and history** fields marked `IMMUTABLE`; flagged the schema-level immutability requirement as a control to confirm.
- **Retention** categories assigned but the actual period is unresolved (OQ-07: RFP 10-year vs kickoff 3-year-from-audit) — must be settled in doc 13.

*Decisions warranting DPO review are tagged "DPO-review" above. This document is provisional until ratified against the project DPIA.*

---

*Intellectual property of WerkDone Pte Ltd. No redistribution or modification without written permission.*
