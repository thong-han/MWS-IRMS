# MWS IRMS — UI Microcopy

**Stage 3 (Specify) · UX Writer SG · v1.0 · 2026-06-01**

Scope note: the go-live UI is **English-only** (multi-language is deferred — see PRD §5). The MS / TA / 简体中文 rows are provided for the deferred multi-language phase and as a translation reference. UK English spelling throughout. Plain language is the priority because frontline reporters include HCAs/NAs who may not be English-dominant.

Components below cover the critical flow and the high-sensitivity moments: final-on-submit, offline/sync, the SRE preventability gate, the 72h deadline alerts, mandatory-field validation, returning a report, and the reporter empty state.

---

## 1. Modal confirmation — Submit incident report (final) · Reporter · High sensitivity

Irreversible action: once submitted, the reporter cannot edit. The gravity sits in the body; CTAs stay short.

```
COMPONENT:   Modal confirmation
CONTEXT:     Report an incident — submit action
USER:        Frontline reporter (SN/EN, HCA/NA)
SENSITIVITY: High

--- VARIANT A (Minimal body) ---
  TITLE:   Submit incident report
  BODY:    Once submitted, this report is final and cannot be edited.
           Corrections are added later as an addendum.
  CONFIRM: Submit
  CANCEL:  Cancel

--- VARIANT B (Explicit body) ---
  TITLE:   Submit this incident report?
  BODY:    After you submit, this report becomes part of the record and cannot be changed.
           If something needs correcting later, you can add an addendum, or your reviewer
           can return the report to you.
  CONFIRM: Submit
  CANCEL:  Cancel

--- MULTILINGUAL (Variant A: Title / Body) ---
English (UK)  | Submit incident report / Once submitted, this report is final and cannot be edited. Corrections are added later as an addendum.
Bahasa Melayu | Hantar laporan insiden / Setelah dihantar, laporan ini adalah muktamad dan tidak boleh diubah. Pembetulan ditambah kemudian sebagai adendum.
Tamil         | சம்பவ அறிக்கையைச் சமர்ப்பிக்கவும் / சமர்ப்பித்த பிறகு, இந்த அறிக்கை இறுதியானது, திருத்த முடியாது. திருத்தங்கள் பின்னர் இணைப்பாகச் சேர்க்கப்படும்.
简体中文        | 提交事件报告 / 提交后，此报告即为最终版本，无法修改。如需更正，可稍后以附录形式补充。
```

**Rationale A:** Shortest path for experienced staff; body states the consequence plainly without alarm. **Rationale B:** Adds the correction route up front — useful on first use and for less confident staff. **A/B Recommendation:** Default to Variant B for the first 90 days post-go-live (reporters are new to final-on-submit), then A. CTAs stay "Submit / Cancel" either way.

---

## 2. Toast / banner — Offline saved and synced · Reporter · Standard

Two related states: a persistent offline banner during entry, and a confirmation toast on successful sync. Non-blaming, system-centred framing.

```
COMPONENT:   Toast / banner
CONTEXT:     Report an incident — offline capture and reconnection
USER:        Frontline reporter
SENSITIVITY: Standard

--- VARIANT A (Direct) ---
  OFFLINE BANNER: You are offline. Your report is saved on this device.
  SYNC TOAST:     Report sent.
  SYNC PENDING:   Saved. Will send when you are back online.

--- VARIANT B (More reassuring) ---
  OFFLINE BANNER: No connection right now. Your report is saved safely on this device and
                  will send automatically when you are back online.
  SYNC TOAST:     Your report has been sent.
  SYNC PENDING:   Saved on this device. It will send on its own once you have a connection.

--- MULTILINGUAL (Variant A: Offline banner / Sync toast) ---
English (UK)  | You are offline. Your report is saved on this device. / Report sent.
Bahasa Melayu | Anda di luar talian. Laporan anda disimpan dalam peranti ini. / Laporan dihantar.
Tamil         | நீங்கள் இணைப்பில் இல்லை. உங்கள் அறிக்கை இந்தச் சாதனத்தில் சேமிக்கப்பட்டது. / அறிக்கை அனுப்பப்பட்டது.
简体中文        | 您当前处于离线状态。报告已保存在本设备上。 / 报告已发送。
```

**Rationale A:** Quick, low-noise for repeat use on the ward. **Rationale B:** Extra reassurance reduces the fear of losing work — the main reason offline reporting matters. **A/B Recommendation:** Variant B for the offline banner (reassurance is the point), Variant A for the success toast (brevity).

---

## 3. Modal confirmation — Confirm SRE status (preventability gate) · Reviewer · High sensitivity

The riskiest decision in the system. The reviewer must answer preventability before the SRE is confirmed; confirming starts the 72h clock. No alarming language; the body carries the weight.

```
COMPONENT:   Modal confirmation (with required decision field)
CONTEXT:     Triage — SRE candidacy prompt
USER:        Reviewer (Nurse Manager / HON)
SENSITIVITY: High

--- VARIANT A (Minimal body) ---
  TITLE:   Confirm SRE status
  BODY:    Based on its type and severity, this incident may be a Serious Reportable Event.
           Confirming starts the 72-hour MOH notification clock.
  FIELD:   Was this incident preventable (for example, clinical negligence or a process failure)?
           ( ) Yes   ( ) No        Reason (required): __________
  CONFIRM: Confirm
  CANCEL:  Cancel

--- VARIANT B (Explicit body) ---
  TITLE:   Confirm whether this is a Serious Reportable Event
  BODY:    This incident matches the SRE rule for its type and severity. Whether it is reportable
           also depends on preventability. Record your assessment below. If you confirm an SRE,
           the 72-hour MOH notification clock starts now and an owner is assigned.
  FIELD:   Was this incident preventable (for example, clinical negligence or a process failure)?
           ( ) Yes   ( ) No        Reason (required): __________
  CONFIRM: Confirm
  CANCEL:  Cancel

--- MULTILINGUAL (Variant A: Title / Body) ---
English (UK)  | Confirm SRE status / Based on its type and severity, this incident may be a Serious Reportable Event. Confirming starts the 72-hour MOH notification clock.
Bahasa Melayu | Sahkan status SRE / Berdasarkan jenis dan tahap keterukannya, insiden ini mungkin merupakan Serious Reportable Event. Pengesahan akan memulakan jam notifikasi MOH 72 jam.
Tamil         | SRE நிலையை உறுதிப்படுத்தவும் / வகை மற்றும் தீவிரத்தின் அடிப்படையில், இந்தச் சம்பவம் ஒரு Serious Reportable Event ஆக இருக்கலாம். உறுதிப்படுத்தினால் 72 மணிநேர MOH அறிவிப்புக் கடிகாரம் தொடங்கும்.
简体中文        | 确认 SRE 状态 / 根据类型和严重程度，此事件可能属于严重应报事件（SRE）。确认后将启动 72 小时 MOH 通报计时。
```

**Rationale A:** Compact for experienced reviewers; the preventability field forces the judgement the clinicians required. **Rationale B:** Spells out that preventability — not type alone — decides, and names the clock consequence. **A/B Recommendation:** Variant B. This decision has caused missed SREs in the past; the extra framing is intentional friction. Retain English terms "SRE" and "MOH" in all languages.
⚠️ LOCALISATION NOTE (SG Malay): retain "Serious Reportable Event", "SRE", and "MOH" rather than coining Malay equivalents.

---

## 4. Toast / alert — 72-hour deadline approaching and breached · Reviewer/Owner · High sensitivity

```
COMPONENT:   Toast / in-app alert (mirrored in email)
CONTEXT:     Compliance clock — approach and breach
USER:        Reviewer / clock owner
SENSITIVITY: High

--- VARIANT A (Direct) ---
  APPROACHING: 72-hour MOH deadline approaching for INC-0001. [hours] left.   [Open record]
  BREACHED:    72-hour MOH deadline missed for INC-0001. Submit and record now.   [Open record]

--- VARIANT B (With owner cue) ---
  APPROACHING: INC-0001 needs MOH notification within [hours]. You are the owner.   [Open record]
  BREACHED:    INC-0001 has passed its 72-hour MOH deadline. Record the submission status now.   [Open record]

--- MULTILINGUAL (Variant A: Approaching / Breached) ---
English (UK)  | 72-hour MOH deadline approaching for INC-0001. [hours] left. / 72-hour MOH deadline missed for INC-0001. Submit and record now.
Bahasa Melayu | Tarikh akhir MOH 72 jam menghampiri untuk INC-0001. [jam] lagi. / Tarikh akhir MOH 72 jam terlepas untuk INC-0001. Hantar dan rekod sekarang.
Tamil         | INC-0001க்கான 72 மணிநேர MOH காலக்கெடு நெருங்குகிறது. [மணி] மீதம். / INC-0001க்கான 72 மணிநேர MOH காலக்கெடு தவறிவிட்டது. இப்போது சமர்ப்பித்துப் பதிவு செய்யவும்.
简体中文        | INC-0001 的 72 小时 MOH 通报期限即将到期，剩余 [小时]。 / INC-0001 已超过 72 小时 MOH 通报期限，请立即提交并记录。
```

**Rationale A:** States the fact and the action; no blame. **Rationale B:** Names ownership explicitly, which the blueprint requires ("owner is explicit, not implied"). **A/B Recommendation:** Variant B for the approaching alert (ownership prompts action); Variant A for the breach (brevity + clear next step). Breach copy avoids the word "failed" — it states what to do.

---

## 5. Inline error — Mandatory date validation · Reporter · Standard

```
COMPONENT:   Inline validation error
CONTEXT:     Report an incident — date field (mandatory; time optional)
USER:        Frontline reporter
SENSITIVITY: Standard

--- VARIANT A (Direct) ---
  ERROR: Enter the date this happened. This field is required.

--- VARIANT B (More guiding) ---
  ERROR: Please add the date this incident happened before you submit.
         If you are unsure of the exact time, you can leave the time blank.

--- MULTILINGUAL (Variant A) ---
English (UK)  | Enter the date this happened. This field is required.
Bahasa Melayu | Masukkan tarikh kejadian ini berlaku. Ruangan ini wajib diisi.
Tamil         | இது நடந்த தேதியை உள்ளிடவும். இந்தப் புலம் கட்டாயம்.
简体中文        | 请输入事件发生的日期。此项为必填。
```

**Rationale A:** Short, points to the fix. **Rationale B:** Reinforces that time is optional (date is the only mandatory temporal field), reducing hesitation. **A/B Recommendation:** Variant B — it pre-empts the common "I don't know the exact time" stall, which otherwise blocks reporting.

---

## 6. Modal confirmation — Return report to reporter · Reviewer · Standard

The reviewer rejects/returns a final-on-submit report for correction. A reason is required so the reporter knows what to change.

```
COMPONENT:   Modal confirmation (with required reason field)
CONTEXT:     Incident record — return to reporter
USER:        Reviewer (Nurse Manager)
SENSITIVITY: Standard

--- VARIANT A (Direct) ---
  TITLE:   Return report to reporter
  BODY:    The reporter will be asked to review and resubmit. The original is kept on record.
  FIELD:   Reason (required): __________
  CONFIRM: Return
  CANCEL:  Cancel

--- VARIANT B (More explanatory) ---
  TITLE:   Return this report for correction?
  BODY:    The reporter will be notified and asked to resubmit. The original version stays on the
           record — returning a report does not delete anything.
  FIELD:   Reason (required): __________
  CONFIRM: Return
  CANCEL:  Cancel

--- MULTILINGUAL (Variant A: Title / Body) ---
English (UK)  | Return report to reporter / The reporter will be asked to review and resubmit. The original is kept on record.
Bahasa Melayu | Kembalikan laporan kepada pelapor / Pelapor akan diminta menyemak dan menghantar semula. Laporan asal disimpan dalam rekod.
Tamil         | அறிக்கையை அறிக்கையாளருக்குத் திருப்பவும் / அறிக்கையாளர் மீளாய்வு செய்து மீண்டும் சமர்ப்பிக்கக் கேட்கப்படுவார். மூல அறிக்கை பதிவில் வைக்கப்படும்.
简体中文        | 将报告退回给报告人 / 报告人将被要求复核并重新提交。原始报告将保留在记录中。
```

**Rationale A:** Efficient for routine returns. **Rationale B:** Reassures that nothing is deleted — relevant given the append-only, medico-legal context. **A/B Recommendation:** Variant A for day-to-day reviewer use; the reason field carries the substance.

---

## 7. Empty state — No incidents reported yet · Reporter · Standard

```
COMPONENT:   Empty state (3-part: heading / body / CTA)
CONTEXT:     Reporter app — My incidents
USER:        Frontline reporter
SENSITIVITY: Standard

--- VARIANT A (Action-forward) ---
  HEADING: No incidents reported yet
  BODY:    Incidents you report will appear here so you can track them.
  CTA:     Report an incident

--- VARIANT B (Context-first) ---
  HEADING: You have not reported any incidents
  BODY:    When you report an incident, it will show here with its current status.
  CTA:     Report an incident

--- MULTILINGUAL (Variant A: Heading / Body / CTA) ---
English (UK)  | No incidents reported yet / Incidents you report will appear here so you can track them. / Report an incident
Bahasa Melayu | Belum ada insiden dilaporkan / Insiden yang anda laporkan akan dipaparkan di sini untuk anda jejaki. / Laporkan insiden
Tamil         | இன்னும் சம்பவங்கள் எதுவும் பதிவாகவில்லை / நீங்கள் பதிவு செய்யும் சம்பவங்கள் இங்கே தோன்றும், கண்காணிக்கலாம். / சம்பவத்தைப் பதிவு செய்யவும்
简体中文        | 尚未报告任何事件 / 您报告的事件将显示在此处，方便您跟踪。 / 报告事件
```

**Rationale A:** Drives the primary action. **Rationale B:** Explains what the screen is for. **A/B Recommendation:** Variant A — the empty state's job is to get the first report made.

---

*All copy uses UK English spelling. English terms SRE, MOH, AIC, SBAR, RCA, CAPA, NRIC are retained across all languages per SG-Malay localisation guidance. Translations are best-effort for the deferred multi-language phase and should be reviewed by a qualified translator before use.*
