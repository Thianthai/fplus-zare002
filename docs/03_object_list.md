# ZARE002 — Object List

รายชื่อ repository object ทั้งหมด + ไฟล์ที่จะเกิดใน repo
(`⬜` = ยังไม่สร้าง · `🟨` = ส่ง code ให้ใน chat แล้ว รอผู้ใช้สร้างบน tenant ·
`🟦` = activate ผ่านบน tenant แล้ว **รอ abapGit push** · `✅` = อยู่ใน repo แล้ว)

> **ABAP object ทุกตัวในเอกสารนี้ผู้ใช้เป็นคนสร้างใน ADT และ push เอง** — Claude ส่ง code ให้ทาง chat
> ไม่เขียนไฟล์ ABAP ลง repo (ดู `CLAUDE.md` §Git) คอลัมน์ "ไฟล์" คือ path ที่ abapGit จะ serialize ไปลง

## Package

ทุก object ลง package **`ZARE002`** ตัวเดียว ไม่มี sub-package

| Package | Folder | Description | Status |
|---------|--------|-------------|--------|
| `ZARE002` | `src/` | Automatic Incoming Payments (Report) | ✅ |

baseline ที่ tenant serialize มาแล้ว (commit `7936197`) — object ทุกตัวลง `src/` ตรง ๆ
เหมือน ZARI002 · มี `src/6891044ca05f5bb3d7f71a02635465ht.sush.xml` ติดมาด้วย
เป็น service authorization ที่ระบบสร้างให้เองตอน publish service binding

## DDIC

| Object | Type | ไฟล์ | Phase | Status |
|--------|------|------|-------|--------|
| `ZTAR_E002_ITEM_D` | Draft table ของ `ZR_ZARE002` — สร้างด้วย quick-fix จาก BDEF · include `SYCH_BDL_DRAFT_ADMIN_INC` เป็น `%ADMIN` ครบ | `src/ztar_e002_item_d.tabl.xml` | 4 | ✅ |
| `ZARE002` | Message class — `001` reject reason missing (per item) · `002` already rejected · `003` rejected OK · ~~`004` payment > 200 items (8J)~~ ลบแล้ว `1ea5a33` · `005` SFDC success=false · `006` SFDC unreachable · `001–099` Reject · `100+` Submit · 8M `116` Ref. Key 3 not updated (เตือน ต่อท้าย `submit_message`) · 8N `009` Refresh started (กด Go อีกครั้ง) | `src/zare002.msag.xml` | 7 / 8A / 8M / 8N | ✅ 001–003 · 005–009 · 101–116 (116 `d1ce8a9` · 009 `eda9c40` · ลบ 004 `1ea5a33`) |

**ไม่สร้าง data element / domain ใหม่** — reuse `ZE_REQUEST_STATUS` (package `ZARI002`)

| `ZCL_ZARE002_STATUS_BUFFER` | Class — static buffer `payment_uuid → status` ส่งจาก action ไป saver · `add` / `get_all` / `clear` · 3 unit test | `src/zcl_zare002_status_buffer.clas.abap` | 7 | ✅ |
| `ZCL_ZARE002_REFRESH_BG` | Class — bgPF uncontrolled ของปุ่ม Refresh · `schedule` (เรียกจาก saver) · `execute` หาใบ S ที่ invoice ถูก clear มือครบทุก item → `ZCL_ZARI003_CLEARING_RESULT->process` · `decide` (pure) + 4 unit test · Description `Automatic Incoming Payments - Refresh Clearing (BGPF)` | `src/zcl_zare002_refresh_bg.clas.abap` | 8N | ✅ `eda9c40` |

| `ZCL_ZARE002_UTIL` | ⚠️ **ชั่วคราว** — `if_oo_adt_classrun` รวม spike: `test_sfdc_bearer` (8C.7) · `reset_payment` (หลายใบจาก `gt_payment_document_no` ใน `class_constructor` · ล้าง reject_reason · status→N · ล้างผล SFDC · ทิ้ง draft · 2026-09-21) · (`describe_sfdc_object` ลบแล้ว `651ec78` — อ้าง scenario เก่า · `test_sfdc_bearer` ทำแทน) · main ปิดทั้งคู่ไว้ เปิด comment ก่อน F9 · **ลบทิ้งก่อน handover** · แทน `ZCL_ZARE002_SPIKE` + `ZCL_ZARE002_SPIKE_SFDC` ที่ลบแล้ว (2026-09-20) | `src/zcl_zare002_util.clas.abap` | 7 / 8A | ✅ temporary — **ลบก่อน handover** |

## Table ที่ใช้ — เป็นของ package `ZARI002` ไม่ใช่ของเรา

| Object | Owner | ZARE002 ทำอะไร | หมายเหตุ |
|---|---|---|---|
| `ZTAR_I002_PYMT` | ZARI002 | read | (เฟสถัดไป) update `status` |
| `ZTAR_I002_ITEM` | ZARI002 | read + **update `reject_reason`** | **เพิ่ม `last_changed_at` แล้ว** — push ขึ้น repo `fplus-zari002` แล้ว (commit `0762ada`) |
| ~~`ZTAR_E002_EDIT`~~ | — | **ยกเลิกแล้ว** | ใช้ `ZTAR_I002_ITEM.REJECT_REASON` แทน — เหตุผลใน `01_architecture.md` §2 |

## CDS

| Object | Type | ไฟล์ | Phase | Status |
|--------|------|------|-------|--------|
| `ZI_ZARE002_PYMT` | Interface view บน `ztar_i002_pymt` (1:1) · + `StatusText` ผ่าน `_StatusText` · ~~`StatusCriticality` `StatusIcon`~~ ลบแล้ว `f010aa5` · **ไม่มี `SapPaymentMethod`** (2026-09-17) · ⚠️ `PaymentMethod` ขาด label — ใส่ `'Payment Method'` กลับรอบหน้า | `src/zi_zare002_pymt.ddls.asddls` | 3 | ✅ |
| `ZI_ZARE002_STATUS_VH` | CDS — ข้อความของ `ZD_REQUEST_STATUS` จาก `DDCDS_CUSTOMER_DOMAIN_VALUE_T` (ภาษาที่ login) · text ของคอลัมน์ Status + dropdown ของ filter | `src/zi_zare002_status_vh.ddls.asddls` | 8E | ✅ `f010aa5` (2026-09-29) |
| `ZI_ZARE002_ITEM` | Interface view บน `ztar_i002_item` (1:1) + assoc `_Payment` `_BusinessPartner` | `src/zi_zare002_item.ddls.asddls` | 1 | ✅ |
| `ZI_ZARE002_BP` | Interface view บน `I_BusinessPartner` — ต่อ `OrganizationBPName1..4` เป็น `CustomerName` | `src/zi_zare002_bp.ddls.asddls` | 1 | ✅ |
| `ZR_ZARE002` | **Root view entity** — projection บน `ZI_ZARE002_ITEM` · 8M assoc `_RefKey3` | `src/zr_zare002.ddls.asddls` | 2 / 8M | ✅ · 8M `d1ce8a9` |
| `ZI_ZARE002_REF_KEY3` | CDS view — Reference Key 3 ที่อยู่ในเอกสารจริง 1 row ต่อ item (มี billing document) · `AccRefKey3` (บรรทัดลูกค้าของ invoice) · `SubmitRefKey3` (บรรทัดลูกหนี้ของ JE ที่ Submit post) · ได้ค่าเฉพาะเมื่อเท่ากับค่าเต็ม (เลขเอกสาร + billing) ไม่งั้นว่าง · `concat` ใน ON ใช้ได้ | `src/zi_zare002_ref_key3.ddls.asddls` | 8M | ✅ `d1ce8a9` |
| `ZC_ZARE002` | Projection view — + path expression ดึง field header · 8M `AccRefKey3` `SubmitRefKey3` ผ่าน `_RefKey3` | `src/zc_zare002.ddls.asddls` | 3 / 8M | ✅ · 8M `d1ce8a9` |
| `ZC_ZARE002` | Metadata extension — UI annotation ทั้งหมด · **ไม่มี `@UI.multiLineText`** (ตัดออก 7.6b) · 8M lineItem 95 `AccRefKey3` · 125 `SubmitRefKey3` | `src/zc_zare002.ddlx.asddlxs` | 3 / 7 / 8M | ✅ · 8M `d1ce8a9` |

## Behavior

| Object | Type | ไฟล์ | Phase | Status |
|--------|------|------|-------|--------|
| `ZR_ZARE002` | Behavior definition — managed · with draft · with additional save · update only · features : instance บน RejectReason + 2 action | `src/zr_zare002.bdef.asbdef` | 2 / 7 | ✅ |
| `ZBP_R_ZARE002` | Behavior pool — **`rejectItem` ยิง SFDC จริงผ่าน `ZCL_ZARI003_SFDC_RESULT=>send( )` แล้ว (stub เอาออก `7653f57` 2026-09-29)** · `lhc_Item` (global auth · instance features · rejectItem: validate → SFDC ทีละ payment (sObject Collections · 8J `b9cbfb1`) → buffer) + `lsc_Item` (save_modified → `UPDATE ztar_i002_pymt` status R + salesforce_status S · cleanup_finalize) | `src/zbp_r_zare002.clas.abap` | 2 / 7 / 8A | ✅ |
| `ZC_ZARE002` | Behavior projection (`use update` · `use action` · `use draft` ถ้าอัปเกรด) | `src/zc_zare002.bdef.asbdef` | 3 | ✅ |

`ZBP_C_ZARE002` (behavior pool ของ projection) **ยังไม่ต้องสร้าง** — สร้างเมื่อมี logic ที่ต้องอยู่ชั้น projection เท่านั้น

## Service

| Object | Type | ไฟล์ | Phase | Status |
|--------|------|------|-------|--------|
| `ZUI_ZARE002` | Service definition (UI) | `src/zui_zare002.srvd.srvdsrv` | 3 | ✅ |
| `ZUI_ZARE002_O4` | Service binding (UI, OData V4) | `src/zui_zare002_o4.srvb.xml` | 3 | ✅ |

`ZI_ZARE002_PYMT` ได้ element `StatusCriticality` เพิ่มที่ Phase 3.0 (`case` → `abap.int1`) — **ลบแล้ว 2026-09-29** แทนด้วยข้อความจาก domain

**ไม่ทำ Web API service** — RICEFW นี้เป็น UI ล้วน ไม่มี consumer ภายนอก

## Authorization / Fiori — ผู้ใช้สร้างเองทั้งหมด (Phase 6 · 2026-09-16)

object type จริงบน tenant นี้ (ปิด OQ-11) และชื่อที่ใช้จริง — **ไม่ตรงกับที่ Claude เสนอไว้ตอนแรก**
(`ZARE002` / `ZARE002_BC`) ยึดตามของจริง:

| Object | Type (abapGit) | ชื่อจริง | หมายเหตุ | Status |
|---|---|---|---|---|
| IAM App | `SIA6` | `ZIAM_ZARE002_EXT` | type **EXT** = External App — ใช้เมื่อ UI เป็น UI5 app ที่ deploy จาก BAS (`UI_APP_ID = ZARE002_UI5R`) · ผูก `ZUI_ZARE002_O4` (`G4BA`) · published | ✅ |
| Business Catalog | `SIA1` | `ZBC_ZARE002` | หน่วยที่ business role เอาไปผูก · published · `IS_RESTRICTABLE_EDITABLE = X` (รองรับ restriction ถ้า OQ-15 เปลี่ยน) | ✅ |
| Business Catalog App Assignment | `SIA7` | `ZBC_ZARE002_0001` | ระบบสร้างตอนผูก IAM App เข้า catalog | ✅ |
| Launchpad App Descriptor Item | `UIAD` | `ZARE002_UI5R` | UI5 app id `com.fplus.fi.ar.zare002` · semantic object `ZARE002` action `manage` · static tile "Automatic Incoming Payments" · ไฟล์เป็น `.uiad.json` | ✅ |
| Fiori app (UI5) | — | สร้าง + deploy จาก BAS โดยผู้ใช้ | inline edit ของ Reject Reason อยู่ใน manifest ของ app นี้ · abapGit อาจไม่ serialize ตัว app | — |
| Business Role + assign user | — (config) | ตั้งใน Maintain Business Roles | ไม่ขึ้น git | ⬜ |

## Connectivity — outbound ไป Salesforce (Phase 8A)

| Object | Type | ไฟล์ | Phase | Status |
|--------|------|------|-------|--------|
| ~~`ZARE002_REJECT_RESULT_REST`~~ | Outbound Service (SCO3) — เลิกใช้ 8C.8 · **ลบแล้ว 8C.10** | — | 8A | 🗑️ `651ec78` (2026-09-21) |
| ~~`ZCS_REJECT_RESULT`~~ | Communication Scenario outbound (SCO1) — OAuth 2.0 · เลิกใช้ 8C.8 (token cache ค้าง OQ-34) · **ลบแล้ว 8C.10** | — | 8A | 🗑️ `651ec78` (2026-09-21) |
| ~~Communication Arrangement `ZCA_REJECT_RESULT`~~ | Fiori config — OAuth 2.0 × `SFDC_DEV` · **ลบแล้ว 8C.10** · ทางออกไป SFDC ทั้งหมดตอนนี้คือ `ZCA_SFDC_TOKEN` (package `ZBCUTILITY`) | — ไม่ขึ้น git | 8A | 🗑️ 2026-09-21 |
| `ZI_ZARE002_CLEARING` | CDS view entity — คิวของ BOT: 1 row ต่อ item ของใบที่ post JE แล้วแต่ยังไม่ clear · 8M: `InvoiceRefKey3` `PaymentRefKey3` · `AdvancePayment` เป็น flag X (ต้องยอดรวม Z ค้าง = 0 `ba87471`) | `src/zi_zare002_clearing.ddls.asddls` | 8B / 8M | ✅ (2026-09-23) · 8M `5f41076` · `ba87471` |
| `ZAPI_ZARE002` | Service Definition (Web API) — expose `ZI_ZARE002_CLEARING` as `ClearingItems` | `src/zapi_zare002.srvd.srvdsrv` | 8B | ✅ |
| `ZAPI_ZARE002_O4` | Service Binding OData V4 Web API | `src/zapi_zare002_o4.srvb.xml` | 8B | ✅ published |
| `ZCS_CLEARING_ITEM` | Communication Scenario inbound — ครอบ `ZAPI_ZARE002_O4` อย่างเดียว · แทน `ZCS_PAYMENT_CLEARING` (สร้างใหม่แล้วลบตัวเดิม `6c420da` 2026-09-29 ให้คู่กับ `ZCS_CLEARING_RESULT`) | `src/zcs_clearing_item.sco1.xml` | 8B | ✅ published locally |
| Communication Arrangement `ZCA_CLEARING_ITEM` | × `SBPA_DEV` · inbound user ของ BOT (ตัวเดิม) · แทน `ZCA_PAYMENT_CLEARING` ที่ลบแล้ว | — ไม่ขึ้น git | 8B | ✅ |
| ~~API #3~~ `ZARE002_CLEARING` · `ZCL_ZARE002_CLEARING_HTTP` · `ZCL_ZARE002_CLEARING_RESULT` · message 120–124 | **ย้ายไป package `ZARI003`** เป็น `ZARI003_CLEARING` · `ZCL_ZARI003_CLEARING_*` · message `ZARI003` 005–009 · scenario `ZCS_CLEARING_RESULT` / arrangement `ZCA_CLEARING_RESULT` | — | 8B | 🗑️ `9b0d575` (2026-09-28) |
| `ZCL_ZARE002_JOURNAL_ENTRY` | Class — สร้าง + post journal entry ของ 1 payment ผ่าน `I_JournalEntryTP~Post` (EML) · `build`/`check_balance`/`describe`/`derive_house_bank` pure · `post` (มี `COMMIT ENTITIES` ห้ามเรียกใน RAP) · `find_document` · 8M Reference Key 3: `build_payment_ref3` (pure) · `read_invoice_ref3` · `change_reference3` (`I_JournalEntryTP~Change` + `COMMIT ENTITIES`) · `ty_line_no` ย้ายเป็น public | `src/zcl_zare002_journal_entry.clas.abap` | 8B / 8M | ✅ `2ed2145` · 8M `d1ce8a9` |
| `ZCL_ZARE002_JOURNAL_ENTRY` testclasses | builder อย่างเดียว ไม่ post · 8M `payment_ref3_skips_advance` `payment_ref3_mismatch` | `src/zcl_zare002_journal_entry.clas.testclasses.abap` | 8B / 8M | ✅ เขียวทั้งหมด (8M `d1ce8a9`) |
| `ZI_ZARE002_CLEARING_PARTIAL` | CDS view — เอกสารรับชำระบางส่วนก่อนหน้าของใบสุดท้าย (10 ตัวท้ายของ Reference3 = billing document · ยังไม่ clear · ไม่ reverse · เดิมใช้ Reference1 เลิกแล้ว `5b47880`) · expose `PartialPayments` ใน `ZAPI_ZARE002` · association `_PartialPayments` จาก `ZI_ZARE002_CLEARING` | `src/zi_zare002_clearing_partial.ddls.asddls` | 8L / 8M | ✅ `3b7ee6c` · 8M `PartialRefKey3` `5f41076` · หาด้วย Ref3 `5b47880` |
| `ZI_ZARE002_ADVANCE_USED` | CDS view — company code + ลูกค้าที่มี payment post JE แล้ว ไม่ใช่ Reject advance ติดลบ และมี item partial X · ใช้ใน `AdvancePayment` ของ `ZI_ZARE002_CLEARING` | `src/zi_zare002_advance_used.ddls.asddls` | 8M | ✅ `5f41076` |
| `ZI_ZARE002_SPECIAL_GL_OPEN` | CDS view — company code + ลูกค้าที่ยังมีบรรทัด Special G/L Z ไม่ clear (group by + `OpenItemCount` · `OpenAmount` ยอดรวม `ba87471`) · ใช้ใน `AdvancePayment` ของ `ZI_ZARE002_CLEARING` | `src/zi_zare002_special_gl_open.ddls.asddls` | 8M | ✅ `5f41076` · `OpenAmount` `ba87471` |
| `ZCL_ZARE002_SUBMIT` | Class — Submit 1 payment: validate (101–107) → post → บันทึก `payment_accounting_document` + `submit_message` · 1 payment = 1 LUW · `is_cheque` (payment_method รูปแบบใหม่ · 8K) · 8M `update_reference3` หลัง post (payment JE 1 ครั้ง + invoice ทีละใบ · ไม่ผ่าน = เตือน 116 ไม่ทำให้ Submit ล้ม) + test classes | `src/zcl_zare002_submit.clas.abap` | 8B / 8K / 8M | ✅ `2ed2145` · 8K `90f43a5` · 8M `d1ce8a9` |
| `ZCL_ZARE002_SUBMIT_HTTP` | Class — handler ของ API #1 (`if_http_service_extension`) · parse/build response static ทดสอบได้ | `src/zcl_zare002_submit_http.clas.abap` | 8B | ✅ `2ed2145` · 4 test · เพดาน 300 ใบ `5f898b3` (8P) |
| `ZARE002_SUBMIT` | HTTP Service — `/sap/bc/http/sap/ZARE002_SUBMIT` · ผูกใน IAM `ZIAM_ZARE002_EXT` | `src/zare002_submit.http.xml` | 8B | ✅ `2ed2145` |
| ~~`ZCL_ZARE002_SFDC_RESULT`~~ | Class — Composite API PATCH ผล Reject ไป SFDC · **ลบแล้ว** — Reject ยิงผ่าน `ZCL_ZARI003_SFDC_RESULT=>send( )` แทน (`7653f57`) · test ย้ายไป ZARI003 | — | 8A / 8C | 🗑️ `10ef08e` (2026-09-29) |

## Action ที่ประกาศ

| Action | ชนิด | Phase | Logic | Status |
|---|---|-------|-------|--------|
| `submitItem` | instance action · `#CHANGE_SET` · features : instance | 5 / 7 | **ว่าง** — รอเฟส post FI · dim เมื่อ `R` | ✅ |
| `rejectItem` | instance action · `#CHANGE_SET` · features : instance · `result [1] $self` | 5 / 7 | validate reason ทุก item → buffer → saver stamp `R` | ✅ |
| `refreshClearing` | static action · ปุ่ม Refresh · ไม่ต้องเลือกแถว | 8N | จด flag + message 009 → saver ลงทะเบียน bgPF `ZCL_ZARE002_REFRESH_BG` | ✅ `eda9c40` |
| `Edit` `Activate` `Discard` `Resume` `Prepare` | draft action (standard) | 4 | framework · **ต้องไล่ประกาศทีละตัวใน projection เพราะมี `strict`** | ✅ |
