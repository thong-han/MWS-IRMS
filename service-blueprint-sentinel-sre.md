# MWS IRMS — Service Blueprint: Client-Related Sentinel/SRE Incident Lifecycle

**Stage 2 (Shape) · Service Blueprint Designer · v1.0 · 2026-06-01**
Source: `_shaper-summary.md` (Stage 1 Discovery) + kickoff transcript, RFP Appendix A, six-framework reference.

---

## Scope statement

- **Scenario:** A client-related serious incident — resident fall resulting in serious injury that is a candidate Sentinel Event / SRE — flowing end-to-end from frontline detection through MOH/AIC 72h notification and closure.
- **Primary operational user:** frontline nurse (SN/EN) or care associate (HCA/NA) as reporter; Nurse Manager / HON / Clinical Director as reviewers and owners. The resident is the affected party, not the system user.
- **Channels:** mobile app (frontline reporting, offline-capable) + web portal (review, investigation, reporting).
- **Lifecycle model:** ISO 27035 five-phase — detect → report → assess → respond → learn — with the 72h statutory clock running across the top.
- **In scope:** client-related serious/sentinel incident through to MOH SRE submission file + internal closure.
- **Out of scope (this blueprint):** staff/WSH variant (forks at the client-vs-staff gate, same spine, WSH classification + template); near-miss path (no statutory clock); data/cyber breach (separate PDPC 72h-from-assessment regime); Phase-2 items — AI layer, Power BI, HR/HRIQ sync, EC-CARE integration.

---

## Part A — AS-IS Blueprint (today: paper + email + scattered systems)

```mermaid
flowchart LR
  classDef evidence fill:#E8F4FD,stroke:#2196F3,color:#000
  classDef patient fill:#E8F5E9,stroke:#4CAF50,color:#000
  classDef frontstage fill:#FFF9C4,stroke:#FFC107,color:#000
  classDef backstage fill:#FCE4EC,stroke:#E91E63,color:#000
  classDef support fill:#F3E5F5,stroke:#9C27B0,color:#000
  classDef policy fill:#FBE9E7,stroke:#FF5722,color:#000
  classDef failure fill:#FF5252,stroke:#B71C1C,color:#fff

  subgraph EV["🪪 Evidence"]
    aev1["Paper IR form"] --> aev2["Hardcopy statements"] --> aev3["Email threads + Excel log"]
  end
  subgraph PT["👤 Resident Journey"]
    apt1["Fall + injury"] --> apt2["Attended / stabilised"] --> apt3["NOK told verbally"]
  end
  subgraph FS["👩‍⚕️ Frontstage"]
    afs1["SN fills paper IR"] --> afs2["Tells supervisor verbally"] --> afs3["Writes own statement"]
  end
  subgraph BS["⚙️ Backstage"]
    abs1["NM reviews paper"] --> abs2["Collects + scans statements"]:::failure --> abs3["HOD investigates, committee discusses"] --> abs4["Senior mgmt endorses"]
    abs5["72h clock - nobody owns"]:::failure
    abs6["SRE recognised by memory only"]:::failure
    abs7["CAPA tracked in Excel / not at all"]:::failure
  end
  subgraph SP["🗄️ Support Systems"]
    asp1["Salesforce + EC-CARE"] --> asp2["Teams / email / shared drive"] --> asp3["MOH SRE portal - manual"]
  end
  subgraph PL["🛡️ Policy"]
    apl1["SOP 24h report / 72h investigate"] --> apl2["SAC external reporting"] --> apl3["HCSA 3yr + medico-legal"]
  end

  apt1 -.-> afs1
  afs1 -.-> abs1
  abs3 -.-> asp2
  abs4 -.-> asp3
```

**As-is failure points (🔴):** the 72h clock is owned by no one; SRE recognition depends on individual knowledge (SREs have been missed); near-misses go unreported (friction); statements collected on paper and scanned (double-keying with EC-CARE + IR); CAPA tracked informally in Excel or not at all; data scattered across ≥5 systems with no trend view; approver chains go stale (offboarded staff still routed to).

---

## Part B — TO-BE Blueprint (IRMS)

```mermaid
flowchart LR
  classDef evidence fill:#E8F4FD,stroke:#2196F3,color:#000
  classDef patient fill:#E8F5E9,stroke:#4CAF50,color:#000
  classDef frontstage fill:#FFF9C4,stroke:#FFC107,color:#000
  classDef backstage fill:#FCE4EC,stroke:#E91E63,color:#000
  classDef support fill:#F3E5F5,stroke:#9C27B0,color:#000
  classDef policy fill:#FBE9E7,stroke:#FF5722,color:#000
  classDef failure fill:#FF5252,stroke:#B71C1C,color:#fff

  subgraph EV["🪪 Evidence"]
    ev1["Mobile form - client/staff fork"] --> ev2["SBAR + NRIC-masked picker"] --> ev3["Offline banner + sync OK"] --> ev4["Live 72h countdown chip"] --> ev5["Isolated statement link"] --> ev6["MOH file + audit pack"]
  end
  subgraph PT["👤 Resident Journey"]
    pt1["Fall + injury"] --> pt2["Attended / 995 if needed"] --> pt3["NOK communicated (Y/N)"]
  end
  subgraph FS["👩‍⚕️ Frontstage"]
    fs1["SN selects client-related"] --> fs2["Picks Fall, fills SBAR"] --> fs3["Submits - FINAL"] --> fs4["NM opens record on web"]
  end
  subgraph BS["⚙️ Backstage"]
    bs1["NM classifies SAC/RAM + SI"] --> bs2["System auto-flags SRE candidacy"]:::failure --> bs3["Reviewer answers preventability gate"] --> bs4["72h clock starts @ occurrence"] --> bs5["RCA 5-Why / Fishbone"] --> bs6["Invite witnesses - isolated"] --> bs7["HON sets CAPA + 1wk/1mo/3mo"] --> bs8["L3 verifies + closes"]
    bs9["MOH file generated -> manual upload"]:::failure
    bs10["Auto-escalate on timeout / manual stand-in"]:::failure
  end
  subgraph SP["🗄️ Support Systems"]
    sp1["IRMS cloud - AWS SG"] --> sp2["Offline queue + sync engine"]:::failure --> sp3["Notification engine - email + in-app"] --> sp4["Append-only audit store"] --> sp5["Config: matrices, SRE table, approvers"]:::failure --> sp6["Export engine + MOH format"]
  end
  subgraph PL["🛡️ Policy"]
    pl1["PDPA PD/SPD + masking"] --> pl2["72h MOH/AIC - CIRAS, JCI QPS.7"] --> pl3["SAC external + IPSG-2 ID"] --> pl4["ISO 27035 append-only"] --> pl5["HCSA 3yr-from-audit + archive"]
  end

  pt1 -.-> fs1
  fs3 -.-> bs1
  bs2 -.-> sp5
  bs4 -.-> pl2
  bs8 -.-> sp4
  bs9 -.-> sp6
```

---

## Swim-lane table (to-be, by phase)

| Lane | P1 Detect & Report | P2 Triage & Severity | P3 72h Clock & Notify | P4 Investigate / RCA | P5 CAPA → Closure | P6 Report & Audit |
|---|---|---|---|---|---|---|
| **Evidence** | Mobile form, client/staff fork, SBAR, NRIC-masked picker, offline banner | Severity matrix (SAC/RAM), SRE-candidacy prompt | Live countdown chip (warning→error), compliance dashboard | Isolated statement link, RCA canvas | CAPA card (assignee/due/status), follow-up prompts | MOH submission file, PDF/Excel/Word pack |
| **Resident journey** | Fall + injury; attended | — (resident passive) | NOK communicated (Y/N captured) | — | — | — |
| **Frontstage** | SN reports on mobile, submits FINAL | NM opens record, classifies | Owner sees clock; alerts on approach | NM runs RCA, invites witnesses | HON defines CAPA; L3 closes | Quality runs dashboards, exports |
| **Backstage** | Offline queue, dedupe on sync | Auto-flag SRE from type×severity + preventability gate; clock start @ occurrence | MOH file generated; **manual upload**; submission status tracked separately from closure | Root-cause classify; causal vs root (RCA²) | Schedule 1wk/1mo/3mo; auto-escalate on timeout; manual stand-in; committee notes as attachments | Append-only snapshots; digital sign-off per approval |
| **Support** | IRMS mobile, sync engine, 2FA (mobile+OTP) | Config: taxonomy, conditional matrices, SRE rule table | Notification engine (email + in-app); clock service | RCA module; isolated-link access control | CAPA tracker; escalation engine; approver matrix | Export engine + MOH format; audit store |
| **Policy** | PDPA PD/SPD, masking, IPSG-2 ID | Severity-at-review (CIRAS); SAC external | **72h MOH/AIC (CIRAS, JCI QPS.7)**; PDPC clock only for cyber | RCA mandatory above threshold; no retrospective edits | HCSA retention, legal hold | ISO 27035 append-only chain of evidence; IM8 residency |

---

## Step detail cards (to-be, critical steps)

**P1 · Frontline report (mobile, offline)**
🔴 Offline sync conflict / duplicate records on reconnect · 🔴 reporter account scope unresolved (HCA/NA direct vs via EN/SN, OQ-5)
📊 % near-misses reported; report-to-review TAT · 💻 IRMS mobile + offline queue + sync engine · 🛡️ PDPA (NRIC masked + mono), IPSG-2 (name + NRIC, not face ID) · ⏱️ report within 24h of incident (SOP)

**P2 · Severity + SRE auto-flag (reviewer)**
🔴 Auto-flag false-negative if SRE rule table lacks preventability gate (OQ-2) — *the gap that has caused missed SREs*
📊 SRE flag precision/recall · 💻 config service (conditional SAC/RAM by centre+type), SRE rule table · 🛡️ severity-at-review (CIRAS); SAC for NH external reporting; Serious Impairment Y/N

**P3 · 72h compliance clock + MOH notification**
🔴 Clock-start ambiguous for late-discovered events (OQ-1) — could be past deadline on submission · 🔴 "file generated" ≠ "actually submitted" — manual upload to MOH portal leaves a human-in-the-loop gap
📊 72h notification compliance rate (target: zero missed) · 💻 clock service + notification engine; export to MOH format · 🛡️ 72h MOH/AIC (CIRAS, JCI QPS.7); submission status tracked **separately** from internal closure · ⏱️ 72h hard from incident occurrence

**P4 · Investigate / RCA (L1)**
🔴 Approver L1=L2 self-review when deputising (OQ-4) · 🔴 RCA mandatory cutoff undefined (OQ-3)
📊 RCA completion rate above threshold · 💻 RCA module (5-Why / Fishbone), isolated statement links · 🛡️ no retrospective edits — addendum or reject-resubmit (medico-legal); RCA² causal-vs-root distinction

**P5 · CAPA → Closure (L2 → L3)**
🔴 Stale approver matrix (manual, no HR sync, OQ-6) → escalation routes to a vacant role
📊 CAPA on-time closure; follow-up completion (1wk/1mo/3mo); recurrence rate · 💻 CAPA tracker, escalation engine, approver matrix config · 🛡️ committee-decision trail as due-diligence evidence; digital sign-off per approval · ⏱️ cascade: no action in ~48h → escalate to next level

**P6 · Report & audit**
🔴 Retention conflict: RFP 10yr vs kickoff 3yr-from-audit (OQ-7)
📊 audit-export turnaround · 💻 export engine (PDF/Excel/Word + MOH file), append-only audit store · 🛡️ ISO 27035 append-only chain of evidence; HCSA 3yr-from-audit + archive-not-purge + legal hold; IM8 residency

---

## Gap analysis (disconnects between lanes)

1. **Frontstage promise vs backstage reality at notification.** The system *generates* the MOH submission file (frontstage/support), but the *actual* notification is a manual upload to the MOH portal (backstage human). "Reported in IRMS" must never be mistaken for "notified to MOH." Needs an explicit, tracked submission-confirmation step with its own status and a breach alert if the file is generated but submission isn't confirmed before 72h.
2. **SRE auto-flag depends on config that doesn't exist yet.** The backstage auto-flag (support) is only as good as the SRE rule table (policy/config, OQ-2). Promising the capability while the rule table is blank — and without a preventability/negligence gate — recreates the exact failure mode (missed SREs) the system is meant to fix.
3. **Approver routing has a single point of failure.** Backstage escalation depends on an approver matrix kept current *manually* (no HR sync, OQ-6). Stale chains route serious incidents to vacant roles — an audit finding MWS itself raised.
4. **Compliance lane is partially blank for late discovery.** Clock-start (policy, OQ-1) is undefined for incidents discovered after the fact; a late-discovered sentinel event could already be past deadline at submission.
5. **Offline capture → sync needs explicit conflict handling.** Frontstage offline capture (support sync engine) must dedupe and resolve conflicts, or the same incident lands as multiple records — corrupting the audit trail and trend data.
6. **Contradictory retention policy.** RFP states 10-year minimum; kickoff negotiated 3yr-from-audit + archive (OQ-7). The compliance lane currently contradicts itself.

---

## Recommendations (prioritised by impact × effort)

| Priority | Recommendation |
|---|---|
| **High** | Lock the SRE rule table **with an investigator preventability/negligence gate** before config freeze (OQ-2); validate via a sentinel-event walkthrough with Dr Irwin + Gen Z. This is the safety check — do it first. |
| **High** | Make MOH submission an explicit, tracked step: separate submission status, plus a breach alert if the file is generated but submission isn't confirmed before the 72h deadline. |
| **High** | Confirm clock-start rule including late-discovery handling (OQ-1); decide what the system does when an incident is logged already past deadline. |
| **Medium** | Define approver-matrix ownership + periodic-review cadence in SOP (OQ-6); evaluate Doris's SSO / periodic-sync idea as a Phase-2 mitigation for stale chains. |
| **Medium** | Specify offline sync dedupe + conflict rules, and surface clear sync-state evidence to the reporter. |
| **Medium** | Resolve the retention conflict in writing so the RFP 10-year clause can't resurface at UAT (OQ-7). |
| **Low** | Define the approver-conflict rule when L1=L2 (OQ-4); confirm reporter account scope, ~700 accounts (OQ-5). |

---

## JSON summary

```json
{
  "blueprint_id": "mws-irms-sentinel-sre-v1",
  "service_name": "MWS IRMS — Incident Reporting & Management",
  "scenario": "Client-related Sentinel/SRE incident: resident fall with serious injury, detect to MOH notification and closure",
  "phases": [
    {
      "phase_id": "P1",
      "phase_name": "Detect & Report",
      "steps": [
        {"step_id": "P1.1", "lane": "frontstage", "actor": "SN/HCA reporter", "action": "Report on mobile (client fork, incident type, SBAR), submit final", "system": "IRMS mobile + offline queue", "failure_points": ["Offline sync duplicate/conflict", "Reporter account scope unresolved (OQ-5)"], "kpis": ["% near-misses reported", "report-to-review TAT"], "sla": "Report within 24h of incident (SOP)", "compliance_tags": ["PDPA PD/SPD", "NRIC masked + mono", "IPSG-2 identification"]}
      ]
    },
    {
      "phase_id": "P2",
      "phase_name": "Triage & Severity",
      "steps": [
        {"step_id": "P2.1", "lane": "backstage", "actor": "Nurse Manager", "action": "Classify severity on conditional SAC/RAM matrix, set Serious Impairment; system auto-flags SRE candidacy + preventability gate", "system": "Config service, SRE rule table", "failure_points": ["Auto-flag false-negative without preventability gate (OQ-2)"], "kpis": ["SRE flag precision/recall"], "sla": "Medium+ reviewed within 72h", "compliance_tags": ["Severity-at-review (CIRAS)", "SAC external reporting"]}
      ]
    },
    {
      "phase_id": "P3",
      "phase_name": "72h Clock & Notify",
      "steps": [
        {"step_id": "P3.1", "lane": "support", "actor": "Clock + notification engine", "action": "Start 72h clock at incident occurrence; alert on approach/breach; generate MOH file; human uploads; track submission status separately from closure", "system": "Clock service, export engine, MOH portal (manual)", "failure_points": ["Clock-start ambiguous for late discovery (OQ-1)", "File generated != submitted (manual upload gap)"], "kpis": ["72h notification compliance rate (target zero missed)"], "sla": "72h hard from incident occurrence", "compliance_tags": ["72h MOH/AIC (CIRAS, JCI QPS.7)", "submission status separate from closure"]}
      ]
    },
    {
      "phase_id": "P4",
      "phase_name": "Investigate / RCA",
      "steps": [
        {"step_id": "P4.1", "lane": "backstage", "actor": "Reviewer (L1)", "action": "Run RCA (5-Why or Fishbone), classify root cause, distinguish causal vs root, invite witnesses via isolated link", "system": "RCA module, isolated statement links", "failure_points": ["Approver L1=L2 self-review (OQ-4)", "RCA mandatory cutoff undefined (OQ-3)"], "kpis": ["RCA completion rate above threshold"], "sla": "Per cascade SOP", "compliance_tags": ["No retrospective edits (medico-legal)", "RCA² causal-vs-root"]}
      ]
    },
    {
      "phase_id": "P5",
      "phase_name": "CAPA -> Closure",
      "steps": [
        {"step_id": "P5.1", "lane": "backstage", "actor": "HON (L2) -> L3", "action": "Define CAPA (assignee/due/status), schedule 1wk/1mo/3mo follow-ups, auto-escalate on timeout, manual stand-in, verify + close", "system": "CAPA tracker, escalation engine, approver matrix", "failure_points": ["Stale approver matrix, no HR sync (OQ-6)"], "kpis": ["CAPA on-time closure", "follow-up completion", "recurrence rate"], "sla": "No action in ~48h -> escalate", "compliance_tags": ["Committee-decision trail", "digital sign-off per approval"]}
      ]
    },
    {
      "phase_id": "P6",
      "phase_name": "Report & Audit",
      "steps": [
        {"step_id": "P6.1", "lane": "support", "actor": "Quality + audit store", "action": "Dashboards by type/location/severity; export PDF/Excel/Word + MOH file; append-only snapshots", "system": "Export engine, append-only audit store", "failure_points": ["Retention conflict RFP 10yr vs 3yr-from-audit (OQ-7)"], "kpis": ["audit-export turnaround"], "sla": "On demand", "compliance_tags": ["ISO 27035 append-only", "HCSA 3yr-from-audit + archive", "IM8 residency"]}
      ]
    }
  ],
  "gap_analysis": [
    "Frontstage 'file generated' vs backstage 'manual MOH upload' — reported-in-IRMS != notified-to-MOH",
    "SRE auto-flag depends on SRE rule table that does not exist yet and needs a preventability gate (OQ-2)",
    "Approver routing depends on manually maintained matrix with no HR sync — single point of failure (OQ-6)",
    "Clock-start undefined for late-discovered events (OQ-1)",
    "Offline capture -> sync needs explicit dedupe/conflict handling",
    "Retention policy contradictory: RFP 10yr vs kickoff 3yr-from-audit (OQ-7)"
  ],
  "recommendations": [
    {"priority": "high", "description": "Lock SRE rule table with investigator preventability gate before config freeze; validate via sentinel-event walkthrough (OQ-2)"},
    {"priority": "high", "description": "Make MOH submission explicit + tracked with separate status and breach alert if not confirmed before 72h"},
    {"priority": "high", "description": "Confirm clock-start rule including late-discovery handling (OQ-1)"},
    {"priority": "medium", "description": "Define approver-matrix ownership and review cadence in SOP; evaluate SSO/periodic sync as Phase-2 mitigation (OQ-6)"},
    {"priority": "medium", "description": "Specify offline sync dedupe/conflict rules with clear sync-state evidence to reporter"},
    {"priority": "medium", "description": "Resolve retention conflict in writing (OQ-7)"},
    {"priority": "low", "description": "Define approver-conflict rule for L1=L2 (OQ-4); confirm reporter account scope (OQ-5)"}
  ]
}
```

---

*FigJam-ready: paste either Mermaid block into [mermaid.live](https://mermaid.live) or a FigJam Mermaid plugin to render and edit. Version and re-date this blueprint after any incident-process change or config decision.*
