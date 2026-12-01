# ZARE002 — Implementation Phases

ทำทีละ phase — จบ phase แล้ว push → ฝั่ง SAP pull + activate → verify → ค่อยขึ้น phase ถัดไป

สัญลักษณ์: `⬜` ยังไม่ทำ · `🟨` กำลังทำ / ส่ง code ให้แล้วรอ activate · `✅` เสร็จ

> **ผลจริง (2026-09-07): เดินถึง Phase 4 แล้ว และ draft ถูกเปิดใช้** — object ทั้งหมดของ
> Phase 1–4 activate + push ขึ้น repo แล้ว (commit `7936197`) เหลือแค่ยืนยันผลทดสอบ 4.1 / 4.8
>
> **ลำดับนี้ถูกจัดใหม่เมื่อ 2026-09-07** — เดิมเอา DDIC (draft table + แก้ table ของ ZARI002)
> ไว้ก่อน CDS เพราะคิดว่า draft เป็นของบังคับ · ตอนนี้เดินแบบ **non-draft ก่อนแล้ววัดผลจริง**
> DDIC จึงถูกเลื่อนไปเป็น Phase 4 และเป็น **phase ที่อาจไม่ต้องทำเลย**

---

## Phase 0 — Repository & package setup

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 0.1 | สร้าง local repo + `docs/` + `README.md` + `CLAUDE.md` | Claude | ✅ |
| 0.2 | Push commit แรก (เอกสารล้วน) ขึ้น GitHub | ผู้ใช้ | ⬜ |
| 0.3 | สร้าง package `ZARE002` บน tenant | ผู้ใช้ | ✅ |
| 0.4 | ผูก abapGit repo กับ package `ZARE002` | ผู้ใช้ | ✅ |
| 0.5 | abapGit push ให้ SAP serialize `.abapgit.xml` + `package.devc.xml` ขึ้นมาเป็น baseline | ผู้ใช้ | ✅ |
| 0.6 | Claude ตรวจ baseline แล้วอัปเดต path ในเอกสารให้ตรง | Claude | ✅ |

**Exit criteria**: pull/push ระหว่าง GitHub ↔ tenant ผ่านทั้ง 2 ทาง

> ⚠️ **ห้ามเขียน `.abapgit.xml` / `package.devc.xml` เองล่วงหน้า** — ZARI002 เจอมาแล้วว่า
> folder logic ที่เขียนมือไม่ตรงกับที่ ADT wizard ตั้ง ทำให้ link ไม่ผ่าน (HTTP 500)

---

## Phase 1 — CDS read layer

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 1.1 | `ZI_ZARE002_PYMT` — interface view บน `ztar_i002_pymt` (1:1) | Claude → ผู้ใช้ | ✅ |
| 1.2 | `ZI_ZARE002_BP` — interface view บน `I_BusinessPartner` ต่อ `OrganizationBPName1..4` เป็น `CustomerName` | Claude → ผู้ใช้ | ✅ |
| 1.3 | `ZI_ZARE002_ITEM` — interface view บน `ztar_i002_item` (1:1) + association `_Payment` `_BusinessPartner` | Claude → ผู้ใช้ | ✅ |
| 1.4 | ใส่ `@Semantics.amount.currencyCode` ให้ field จำนวนเงินทุกตัว | Claude → ผู้ใช้ | ✅ |
| 1.5 | Data Preview `ZI_ZARE002_BP` — ยืนยันว่าชื่อที่ต่อออกมาตรงกับที่ต้องการ ไม่มีช่องว่างซ้อน | ผู้ใช้ | ⬜ |
| 1.6 | Data Preview `ZI_ZARE002_ITEM` — เห็นข้อมูลจริงที่ ZARI002 ยิงเข้ามาครบทุกคอลัมน์ **รวม Customer Name** | ผู้ใช้ | ⬜ |

**Exit criteria**: Data Preview แสดงครบทั้ง 12 คอลัมน์ตาม `04_field_mapping.md`

> phase นี้ **ไม่ขึ้นกับข้อสงสัยที่ค้างอยู่เลยสักข้อ** เริ่มได้ทันที

---

## Phase 2 — RAP Business Object (non-draft)

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 2.1 | `ZR_ZARE002` — root view entity (projection บน `ZI_ZARE002_ITEM`) | Claude → ผู้ใช้ | ✅ |
| 2.2 | `ZR_ZARE002` — behavior definition **managed ไม่มี draft · update อย่างเดียว** | Claude → ผู้ใช้ | ✅ |
| 2.3 | `field ( readonly )` ทุก field ยกเว้น `RejectReason` | Claude → ผู้ใช้ | ✅ |
| 2.4 | `ZBP_R_ZARE002` — behavior pool + `lhc_Item` (ยังว่าง) | Claude → ผู้ใช้ | ✅ |
| 2.5 | activate BDEF ผ่าน — ยืนยันว่าไม่มี mapping error | ผู้ใช้ | ✅ |
| 2.6 | ทดสอบ EML update `reject_reason` ได้จริง | ผู้ใช้ | ✅ |

**Exit criteria**: EML update `reject_reason` แล้วค่าลง `ztar_i002_item` จริง

`authorization master ( global )` — ทุกคนที่เข้า app ได้เห็นทุกแถว (OQ-15)
**ไม่ประกาศ `total etag`** เพราะยังไม่มี draft (ZARI002 พิสูจน์แล้วว่าประกาศไม่ได้ถ้าไม่มี draft)

---

## Phase 3 — Projection + UI annotation

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 3.0 | เพิ่ม `StatusCriticality` (case → int1) ที่ `ZI_ZARE002_PYMT` — แก้ view ที่ activate ไปแล้ว | Claude → ผู้ใช้ | ✅ |
| 3.1 | `ZC_ZARE002` — projection view + path expression ดึง field header ครบ + `CustomerName` | Claude → ผู้ใช้ | ✅ |
| 3.2 | `ZC_ZARE002` — behavior projection (`use update`) | Claude → ผู้ใช้ | ✅ |
| 3.3 | `ZC_ZARE002` — metadata extension: `@UI.lineItem` เรียง header → item → reject_reason | Claude → ผู้ใช้ | ✅ |
| 3.4 | Status ใช้ `@UI.criticality` ให้ได้ icon 3 สีตาม mockup | Claude → ผู้ใช้ | ✅ |
| 3.5 | `@UI.selectionField` — filter bar (ดู `05_ui_spec.md` §6) | Claude → ผู้ใช้ | ✅ |
| 3.6 | `reject_reason` ใช้ `@UI.multiLineText` | Claude → ผู้ใช้ | ✅ |
| 3.7 | **ไม่ใส่ `@UI.facet`** — ยืนยันว่าไม่มี Object Page | Claude | ✅ |
| 3.8 | `ZUI_ZARE002` service definition + `ZUI_ZARE002_O4` service binding (V4 UI) → publish → preview | ผู้ใช้ | ✅ |

**Exit criteria**: preview ได้หน้าจอตรง mockup — คอลัมน์ครบ ลำดับถูก icon ขึ้น

---

## Phase 4 — 🔀 จุดตัดสิน: inline edit ได้ไหม

**ผลจริง: เดินสาย draft** — 4.3–4.7 ทำครบและ push แล้ว · เหลือยืนยันผลทดสอบ 4.8

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 4.1 | **ทดสอบใน preview — คลิกช่อง Reject Reason แล้วพิมพ์แก้ได้ไหม** | ผู้ใช้ | ⬜ |
| 4.2 | ถ้า **ได้** → ปิด OQ-06 · ข้าม 4.3–4.7 ไป Phase 5 เลย | Claude | ➖ ไม่ได้ใช้เส้นนี้ |
| 4.3 | ถ้า **ไม่ได้** → เพิ่ม `last_changed_at : abp_lastchange_tstmpl` ที่ `ZTAR_I002_ITEM` (repo `ZARI002`) | ผู้ใช้ | ✅ |
| 4.4 | ZARI002 activate + push table ที่แก้แล้ว | ผู้ใช้ | ✅ |
| 4.5 | สร้าง draft table `ZTAR_E002_ITEM_D` ใน package `ZARE002` | ผู้ใช้ | ✅ |
| 4.6 | เติม `with draft` + `draft table` + `total etag LastChangedAt` ใน BDEF | Claude → ผู้ใช้ | ✅ |
| 4.7 | เติม `use draft;` ใน behavior projection | Claude → ผู้ใช้ | ✅ |
| 4.8 | ทดสอบ 4.1 ซ้ำ | ผู้ใช้ | ⬜ |

**Exit criteria**: คลิกช่อง Reject Reason พิมพ์แก้แล้ว Save ค่าลง `ztar_i002_item` จริง

การเพิ่ม field ท้ายตารางที่มีข้อมูลอยู่เป็น `ALTER TABLE` ธรรมดา **ข้อมูลเดิมไม่หาย**
และ ZARI002 **ไม่ต้องแก้โค้ด** — managed runtime เติมค่าให้เองจาก annotation
(ZARI002 พิสูจน์ไว้แล้ว 2026-08-28)

---

## Phase 5 — Action Submit / Reject (ปุ่มเปล่า)

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 5.1 | ประกาศ `action submitItem;` `action rejectItem;` ใน BDEF | Claude → ผู้ใช้ | ✅ |
| 5.2 | `use action submitItem; use action rejectItem;` ใน behavior projection | Claude → ผู้ใช้ | ✅ |
| 5.3 | implement ใน `lhc_Item` — **ไม่ทำอะไร ไม่ raise error** + เติม `%action-*` ใน `get_global_authorizations` | Claude → ผู้ใช้ | ✅ |
| 5.4 | `@UI.lineItem: [{ type: #FOR_ACTION, invocationGrouping: #CHANGE_SET }]` ให้ปุ่มขึ้น toolbar + multi-select + keys มาถึง handler รอบเดียว | Claude → ผู้ใช้ | ✅ |

**Exit criteria**: ปุ่ม Submit / Reject ขึ้นบน toolbar · ติ๊กหลายแถวแล้วกดได้โดยไม่ error

---

## Phase 6 — Fiori app · IAM · Launchpad — **ผู้ใช้ทำเองทั้งหมด** (ตกลง 2026-09-15)

งานของ Claude ใน RICEFW นี้จบที่ service definition / binding · เฟสนี้ผู้ใช้ทำเอง แล้ว push
ให้ Claude **รีวิว object ใน git** ย้อนหลัง · การแก้คอลัมน์ Reject Reason เป็นงาน**ทีม Fiori** (OQ-17)

**ก่อนส่ง service ให้ทีม Fiori ต้องปิด OQ-18 ก่อน** — BDEF ต้องกลับเป็น managed ธรรมดา
ไม่งั้น update ที่ทีม Fiori ยิงมาไม่ลง table

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 6.1 | ~~service definition / binding~~ — **สร้างไปแล้วที่ Phase 3.8** ตัวเดียวกัน ไม่ใช่ของชั่วคราว | — | ✅ ยุบเข้า 3.8 |
| 6.3 | IAM App `ZIAM_ZARE002_EXT` (type EXT · ผูก `ZUI_ZARE002_O4` + UI5 app) | ผู้ใช้ | ✅ |
| 6.4 | Business Catalog `ZBC_ZARE002` + assignment `ZBC_ZARE002_0001` · Launchpad App Descriptor Item `ZARE002_UI5R` · Fiori app deploy จาก BAS | ผู้ใช้ | ✅ |
| 6.5 | Business Role + assign ให้ user ทดสอบ (Fiori — ไม่ขึ้น git) | ผู้ใช้ | ✅ |
| 6.6 | เปิดจาก Fiori Launchpad ได้จริง — 17 แถวจากข้อมูลจริงของ ZARI002 (2026-09-16) | ผู้ใช้ | ✅ |
| 6.7 | ยืนยัน Customer Name ยังขึ้นตอนเปิดด้วย business user จริง — ขึ้นครบ รวมชื่อไทยหลายท่อนที่ต่อด้วยช่องว่าง | ผู้ใช้ | ✅ |

**Exit criteria**: เปิด app จาก launchpad ด้วย business user ปกติได้ · Customer Name ไม่ว่าง

> object type ของ IAM App / Business Catalog ต้องยืนยันใน ADT ตอนทำจริง (OQ-11)
> ⚠️ ถ้า OQ-15 กลายเป็น "ต้องแยกตาม company code" ต้องกลับไปรื้อ BDEF ที่ Phase 2 ก่อน

---

## Phase 7 — Reject logic · sort (เปิด 2026-09-16)

ขอบเขตหลังตกลง: OQ-13 / 19 / 20 / 21 / 22 / 23 / 24 · **company code (OQ-15) hold** ·
`submitItem` ยังว่าง · `authorization master ( global )` และ `#NOT_REQUIRED` คงเดิม

| # | งาน | ฝั่ง | Status |
|---|-----|------|--------|
| 7.5 | metadata ext — เติม `visualizations: [ { type: #AS_LINEITEM } ]` ให้ sort ทำงาน (OQ-20) — เห็นบน launchpad แล้ว 16.09 → 15.09 → 14.09 | Claude → ผู้ใช้ | ✅ |
| 7.1 | Message class `ZARE002` — `001` reason missing (per item) · `002` already rejected · `003` success | Claude → ผู้ใช้ | ✅ |
| 7.2 | `ZCL_ZARE002_STATUS_BUFFER` — static buffer `payment_uuid → status` ระหว่าง action กับ saver · 3 unit test เขียว | Claude → ผู้ใช้ | ✅ |
| 7.3 | BDEF — `with additional save` · `action ( features : instance )` ทั้งสองปุ่ม · `rejectItem result [1] $self` · `field ( features : instance ) RejectReason` | Claude → ผู้ใช้ | ✅ |
| 7.4 | `ZBP_R_ZARE002` — `get_instance_features` · `rejectItem` logic (distinct payment → validate reason ทุก item → buffer → บังคับ save ด้วย update ค่าเดิม) · `lsc_Item` `save_modified` → `UPDATE ztar_i002_pymt SET status = 'R'` | Claude → ผู้ใช้ | ✅ |
| 7.6 | ABAP Unit ของ validation ใน `ZBP_R_ZARE002` | Claude → ผู้ใช้ | ⬜ |
| 7.6a | ~~ทดสอบ backend ผ่าน EML~~ — ไม่ต้องแล้ว 7.7 ข้อ 4 ยืนยัน OQ-24 ผ่าน UI จริง | — | ✅ ยุบเข้า 7.7 |
| 7.6b | inline edit ทำงานบน launchpad — manifest `inlineEdit` + ตัด `@UI.multiLineText` (OQ-25) | ผู้ใช้ + Claude | ✅ |
| 7.7 | ทดสอบบน launchpad — **ผ่าน 4/5** (2026-09-16): validate per item ✅ · reject ทั้ง payment ✅ · readonly + ปุ่ม dim ✅ · `status = R` ใน DB ✅ · ข้อ 5 (2 ใบพร้อมกัน) = all-or-nothing ตาม `#CHANGE_SET` → OQ-26 รอ confirm ว่าต้องการแบบนี้ไหม | ผู้ใช้ | 🟨 |
| 7.8 | ทดสอบ 2 user แก้คนละ item ในใบเดียวกันพร้อมกัน · draft ค้างแล้วกลับมา | ผู้ใช้ | ⬜ |
| 7.9 | รีวิว OQ ทั้งตาราง + object list ตรงกับ tenant | Claude | ⬜ |

**Exit criteria**: Reject ใบที่มีหลาย item แล้ว `ztar_i002_pymt.status = 'R'` จริง · item ที่ไม่มีเหตุผลถูกกันด้วย message · แถวเรียงตาม posting date ล่าสุดก่อน

## Phase 8A — Reject → แจ้ง Salesforce (เปิด 2026-09-17 · กำลังเคลียร์ spec)

spec จากผู้ใช้ 2026-09-17 (IN #3 Payment Result): หลัง Reject ต้อง PATCH สถานะ + reject reason
กลับ SFDC ที่ `cgcloud__Order_Payment__c` **ราย item** (record Id = `salesforce_item_id`)
· ตัวอย่าง JSON กับ auth ดู `docs/09_sfdc_api.md` (จะสร้างตอน confirm object)

**ตกลงแล้ว (2026-09-17)**
- ชื่อ field API ยึดตาม JSON example (มี `_` คั่น): `BST_Payment_Collection__c` `BST_SAP_Status__c`
  `BST_SAP_Reject_Reason__c` `BST_SAP_Batch_Id__c` `BST_SAP_Response_Date__c`
- Communication Scenario **สร้างเอง** `ZCS_REJECT_RESULT` · ใช้ Communication System `SFDC_DEV` — *(ถูกแทนด้วย `ZCA_SFDC_TOKEN` กลางใน 8C · ลบแล้ว 8C.10)*
  ของ ZARI002 (client id เดียวกัน · secret ผู้ใช้ถือ ใส่ใน Fiori)
- `BST_SAP_Batch_Id__c` = `ztar_i002_pymt.request_id`
- ยิงแบบ **composite** (SFDC dev แนะนำ) — 1 คลิก = 1 call · `allOrNone`
- **ส่ง SFDC ไม่สำเร็จ → ห้าม stamp `R`** ผู้ใช้ต้องกด Reject ซ้ำได้ (re-send)
  → **ย้ายจุดยิงจาก `save_modified` ไป `rejectItem`** (interaction phase ยิง HTTP ได้ ห้ามแค่เขียน DB)
  ผล SFDC ผ่าน → buffer + save · พัง → `failed` + `reported` ไม่มีอะไรลง DB
- ผลข้างเคียง: `salesforce_status` มีแต่ `S` (กรณี `E` ไม่ถูก save) — ความล้มเหลวเห็นแค่บนจอ

**ตกลงเพิ่ม (2026-09-17 รอบ 2)**
- composite = **Composite API** `POST /services/data/v66.0/composite` · `compositeRequest[]` · `allOrNone: true` (SFDC dev ยืนยัน 2026-09-20 · sObject Collections ไม่ใช้)
- เกิน **25** item ต่อคลิก (limit ของ Composite API) → **ปฏิเสธ** ด้วย message `ZARE002 004`
- `BST_SAP_Response_Date__c` ต้องเป็น **`+0700`** ตาม spec — UTC + 7 ชม. แล้วต่อ `+0700` คงที่ (ไทยไม่มี DST)
- log ตอนส่งพลาด: **ยังไม่ทำ** แต่ API class คืนผลเป็น structure ไว้ให้ต่อ log table ทีหลังได้

- OQ-26 = **(ก) all-or-nothing** · Batch Id ~~ส่งเต็ม~~ **ตัด 15 ชั่วคราว** (2026-09-21) จนกว่า SFDC ขยาย field (OQ-28)

**Object (เสนอ 2026-09-17 · รอ confirm ชื่อ)**

| # | Object | Type | ชื่อ | Status |
|---|---|---|---|---|
| 8.1 | Outbound Service | SCO3 | ~~`ZARE002_REJECT_RESULT_REST`~~ | ✅ `b76c74c` → 🗑️ 8C.10 |
| 8.2 | Communication Scenario outbound | SCO1 | ~~`ZCS_REJECT_RESULT`~~ — OAuth 2.0 client credentials | ✅ `b76c74c` → 🗑️ 8C.10 |
| 8.3 | Communication Arrangement | Fiori | ~~`ZCA_REJECT_RESULT`~~ × `SFDC_DEV` | ✅ → 🗑️ 8C.10 |
| 8.4 | API class | CLAS | `ZCL_ZARE002_SFDC_RESULT` — Composite API · `build_payload` / `parse_response` (sXML) / `build_response_date` (pure) · `send` / `check_connection` · ชื่อ field เป็น constant รอ OQ-30 · `check_connection` = 200 | ✅ `907155b` |
| 8.5 | Message class | MSAG | `ZARE002` — `001` แก้เป็นต่อ payment · `004` (>25) `005` (SFDC error) `006` (unreachable) | ✅ `9799508` |
| 8.6 | Behavior pool | CLAS | `lhc_Item->rejectItem` validate ทุกใบ (reason ≥ 1 item/ใบ) → composite → success เท่านั้นจึง buffer · `error_index` → แถวต้นเหตุ · `lsc_Item` เพิ่ม `salesforce_status = S` | ✅ `9799508` |
| 8.7 | Unit test | | 10 test เขียว: payload ×5 (รวม truncate batch id) · parse ×4 · date — ไม่ต่อ SFDC | ✅ |
| 8.8 | ทดสอบ (รีวิวใหม่ 2026-09-21 — ข้อเดิม "20 ตัว → STRING_TOO_LONG" ตกไปเพราะตัด batch id เหลือ 15) · **SFDC call ปิดชั่วคราวใน `rejectItem` (stub success) เพื่อทดสอบฝั่ง SAP ก่อน — เปิดกลับก่อน 3/8/9 และก่อน handover** | (1) happy path ใบ 5 item กรอก 1 → 003 · icon แดง · reason read-only · ปุ่ม disable · (2) DB: `status R` · `salesforce_status S` · `salesforce_message` ว่าง · `last_changed_by/at` · ไม่มี draft ค้าง · (3) SFDC: `Rejected` · reason · batch id 15 ตัวแรก · response date +0700 [ต้องเปิด SFDC call + OQ-35] · (4) filter บัง 1 ใน 2 item → R ทั้ง 2 · (5) ไม่กรอก → 001 · ยัง N · (6) ติ๊กใบไม่กรอก + ใบกรอก → ทั้งคู่ไม่ R · (7) ยิงซ้ำใบ R ผ่าน OData → 002 · (8) id ปลอม → 005 NOT_FOUND · ยัง N · กดซ้ำได้ [ผ่านบางส่วน 2026-09-21 · ต้องเปิด SFDC call] · (9) password `SFDC_DEV` ผิดชั่วคราว → 006/005 TOKEN_ · ยัง N [ต้องเปิด SFDC call] · (10) เกิน 25 → 004 (ถ้ามีใบ) | ✅ ปิด 2026-09-29 — stub เอาออกแล้ว ยิง SFDC จริงผ่าน `ZCL_ZARI003_SFDC_RESULT` (`7653f57`) · ผู้ใช้ทดสอบกับ SFDC จริงผ่าน · เหลือรับ issue จากฟังก์ชันนอล |

ลำดับ: 8.1 → 8.2 → 8.3 (ADT + Fiori ก่อน) → 8.5 → 8.4 + 8.7 → check_connection → 8.6 → 8.8

## Phase 8C — Token กลาง: เลิกพึ่ง cache ของ Communication Arrangement (เปิด 2026-09-21 · OQ-34)

Salesforce ไม่ส่ง `expires_in` → arrangement ถือ token ค้าง ไม่ refresh แม้เจอ 401 (SAP Community ยืนยัน)
→ class กลางขอ token ใหม่ทุกครั้งผ่าน scenario **Basic auth** ไป `/services/oauth2/token`
(secret อยู่ใน Communication System — class ไม่เห็น) แล้ว RICEFW ใส่ `Authorization: Bearer` เอง
· ตก (User Name < 85 / SFDC ไม่รับ Basic จาก SAP) → `ZTBC_PARAM` ตามที่ผู้ใช้ตัดสิน

| # | Object | ชื่อ (เสนอ · รอ confirm) | Status |
|---|---|---|---|
| 8C.0 | เช็ค Fiori: User Name รับ 85 ตัว ✓ · scenario มี Basic + Unauthenticated ✓ (2026-09-21) — **ทาง arrangement เดินได้ ไม่ต้อง `ZTBC_PARAM`** | — | ✅ |
| 8C.1 | outbound user Basic ใน `SFDC_DEV` (user = client id · pw = secret) | Fiori | 🟦 (2026-09-21 · Check Connection ✓) |
| 8C.2 | Outbound Service SCO3 | `ZBC_SFDC_TOKEN_REST` | 🟦 (2026-09-21 · Check Connection ✓) |
| 8C.3 | Communication Scenario SCO1 · outbound · Basic | `ZCS_SFDC_TOKEN` | 🟦 (2026-09-21 · Check Connection ✓) |
| 8C.4 | Communication Arrangement | `ZCA_SFDC_TOKEN` × `SFDC_DEV` | 🟦 (2026-09-21 · Check Connection ✓) |
| 8C.5 | class กลาง **`ZCL_UTILITY`** (ผู้ใช้ตั้ง 2026-09-21 · ข้ามRICEFW ไม่มี prefix APP) · `get_sfdc_token( )` → access_token · ไม่ cache · `parse_sfdc_token_response( )` pure | `ZCL_UTILITY` · package **`ZBCUTILITY`** (ตกลง 2026-09-21 · 8C.2/8C.3 ลงที่เดียวกัน) | 🟦 4 test เขียว · token จริง 200 |
| 8C.6 | unit test ของ 8C.5 | | 🟦 4 test เขียว · token จริง 200 |
| 8C.7 | spike `test_sfdc_bearer`: token HTTP 200 (length 112) · describe ผ่าน arrangement Basic + Bearer เอง = **200** (2026-09-21) → header ของเราชนะ ใช้ `ZCA_SFDC_TOKEN` ตัวเดียวทั้ง token และ data | ตัดสินแล้ว | ✅ |
| 8C.8 | `ZCL_ZARE002_SFDC_RESULT` ใช้ token กลาง + Bearer เอง ผ่าน `ZCA_SFDC_TOKEN` · ping → `/limits` · token fail → `TOKEN_<code>` เข้า message 005/006 เดิม | | ✅ `46aba51` |
| 8C.8b | ย้ายการสร้าง client ไป **`ZCL_UTILITY=>create_sfdc_client`** (token + Bearer + arrangement อยู่ที่เดียว) · `ZCL_ZARE002_SFDC_RESULT` ไม่รู้จักชื่อ arrangement อีกต่อไป · RICEFW อื่นเรียกตัวเดียวกัน | `ZCL_UTILITY` `9d3da87` · `ZCL_ZARE002_SFDC_RESULT` | ✅ `11b4185` (2026-09-21) |
| 8C.8c | ping ย้ายไป **`ZCL_UTILITY=>check_sfdc_connection`** · ลบ `check_connection` / `gc_path_ping` / `gc_sobject_type` (ไม่มีผู้เรียก) ออกจาก `ZCL_ZARE002_SFDC_RESULT` | `ZCL_UTILITY` `d56f201` · `ZCL_ZARE002_SFDC_RESULT` | ✅ `c20f7b2` (2026-09-21) |
| 8C.9 | ~~scenario ขา data~~ — **ไม่ต้อง** (8C.7 = 200) | — | ✅ ยกเลิก |
| 8C.10 | ลบชุด OAuth เดิม `ZCA_REJECT_RESULT` (Fiori) → `ZCS_REJECT_RESULT` → `ZARE002_REJECT_RESULT_REST` · ลบ `describe_sfdc_object` ใน `ZCL_ZARE002_UTIL` (ผู้อ้างคนสุดท้าย) · แถว OAuth 2.0 บน `SFDC_DEV` ยังอยู่ — ARI001 / ARI002 ใช้ | | ✅ `651ec78` (2026-09-21) |

object กลาง (8C.2 · 8C.3 · 8C.5 · 8C.6) อยู่ใน repo **`fplus-zbcutility`** (local `~/Claude/projects/fplus/zbcutility` · code ทั้งหมดอยู่ใน repo แล้ว `9d3da87`) · ZARI002 ต้องทำแบบ 8C.8 ในรอบของตัวเอง — จดไว้ให้ฝั่งนั้น

## Phase 8B — Submit → post JE + BOT clearing + SFDC (design: `docs/09` §0)

| # | งาน | Object | Status |
|---|---|---|---|
| 8B.1 | table +6 field (ZARI002) | `ZTAR_I002_PYMT` `payment_accounting_document` `payment_fiscal_year` `clearing_accounting_document` `clearing_fiscal_year` `submit_message` `clearing_message` | ✅ `fplus-zari002` `08c105c` + `aa68dd4` (2026-09-24) |
| 8B.2 | CDS + 2 คอลัมน์ Payment Doc / Clearing Doc (position 120/130 · RejectReason → 140) · features ดู status + 2 doc · Reject ปฏิเสธใบที่ post แล้ว (007) · `ZR_ZARE002` ไม่ต้องแก้ (header มาทาง `_Payment`) | `ZI_ZARE002_PYMT` `ZC_ZARE002` (+ddlx) `ZBP_R_ZARE002` message 007 | ✅ `aa9fea9` (2026-09-22) |
| 8B.3 | post JE ต่อใบ + validate + `submit_poc` (simulate เป็นค่าเริ่มต้น) · 5 บรรทัดตาม spec · house bank เฉพาะ `11011211` · bank charge `WP` + business place · rounding ไม่มี tax code · กัน post ซ้ำด้วย `find_document` | `ZCL_ZARE002_JOURNAL_ENTRY` (+5 test) `ZCL_ZARE002_SUBMIT` message 101–109 `ZCL_ZARE002_UTIL` | ✅ `2ed2145` · comment `c83f7ea` (2026-09-22) — **post จริงผ่านแล้ว 2026-09-22 เอกสาร `3500000004`** |
| 8B.4 | API #1 Fiori → ABAP · `POST {"Payments":[uuid]}` → `{Success,Error,Results[]}` · ต่อใบ 1 LUW · tenant ไม่บังคับ CSRF | HTTP `ZARE002_SUBMIT` · `ZCL_ZARE002_SUBMIT_HTTP` (+4 test) · IAM `ZIAM_ZARE002_EXT` | ✅ `2ed2145` — ยิงจาก browser ผ่าน chain ครบ (2026-09-22) |
| 8B.5 | **API #4 BOT ดึงคิวเอง** (OData V4 Web API read-only) · entity set `ClearingItems` · 1 row ต่อ item ของใบที่ post JE แล้วแต่ยังไม่ clear · `$filter` posting date ได้ · ~~API #2 ABAP → BOT ตัดทิ้ง~~ | `ZI_ZARE002_CLEARING` · `ZAPI_ZARE002` · `ZAPI_ZARE002_O4` · `ZCS_PAYMENT_CLEARING` · `ZCA_PAYMENT_CLEARING` | ✅ (2026-09-23) |
| 8B.6 | API #3 BOT → ABAP · สำเร็จ = stamp clearing doc + ปี + status C แล้วให้ **ZARI003** แจ้ง SFDC · ไม่สำเร็จ = เก็บ `clearing_message` ใบค้างคิวให้ทำใหม่ · ใบที่มี clearing แล้วไม่เขียนทับ | HTTP `ZARE002_CLEARING` · `ZCL_ZARE002_CLEARING_HTTP` (+5 test) · `ZCL_ZARE002_CLEARING_RESULT` · message 120–124 · scenario `ZCS_PAYMENT_CLEARING` → **ย้ายไป ZARI003 แล้ว 2026-09-28** (`ZARI003_CLEARING` · `ZCL_ZARI003_CLEARING_*` · `ZARI003` 005–009 · `ZCS_CLEARING_RESULT`) | ✅ (2026-09-24) · ย้าย `9b0d575` |
| 8B.7 | validate `salesforce_id` / `salesforce_item_id` ว่าง = record ไม่สมบูรณ์ ห้าม Submit (113) ห้าม Reject (008) · `set_test_data` เติม id ปลอม · ปุ่มบนจอไม่แตะ (frontend จัดการแล้ว) | `ZCL_ZARE002_SUBMIT` `ZBP_R_ZARE002` `ZCL_ZARE002_UTIL` message 008/113 | ✅ `9880818` (2026-09-25) |
| 8B.8 | filter 4 ช่อง (Submit Status / Submit Document / Clearing Status / Clearing Document) · คอลัมน์ Submit Message + Clearing Message · เปลี่ยน label เป็น Submit Document / Clearing Document | `ZI_ZARE002_PYMT` `ZC_ZARE002` (+ddlx) | ✅ `d7f637c` (2026-09-25) |
| 8B.9 | ลบ comment ที่อ้าง API #2 ใน `handle_post` | `ZCL_ZARE002_SUBMIT_HTTP` | ✅ `9880818` |
| 8B.10 | end-to-end | Submit → API #4 → API #3 (`ZARI003_CLEARING` · POST ผ่านแล้ว 2026-09-29) → SFDC Completed · Reject → SFDC Rejected | ✅ ปิด 2026-09-29 — รอรับ issue จากฟังก์ชันนอล / SBPA · ทีม BOT รับทราบ URL ใหม่ของ API #3 แล้ว |

## Phase 8E — status S (Submitted) (ทำก่อน 8D · 2026-09-29)

Submit ผ่าน → `S` รอ BOT clear → API #3 สำเร็จ → `C` (Cleared) · API #4 / API #3 **ไม่แก้** (คัดด้วยเลขเอกสารอยู่แล้ว ได้ใบ S พอดี)

| # | งาน | Object | Status |
|---|---|---|---|
| 8E.1 | domain + `S` Submitted · ข้อความ `C` → Cleared · `R` → Rejected | `ZD_REQUEST_STATUS` (ZARI002) | ✅ `fplus-zari002` `12d266f` |
| 8E.2 | duplicate check นับ `N` + `S` — ⚠️ ไม่แก้ = ใบที่ SFDC ส่งซ้ำช่วงรอ clearing เข้ามาใหม่แล้ว post JE ซ้ำได้ (invoice ยังเปิด AR check ไม่ดัก) | `ZCL_ZARI002_PROCESSOR` | ✅ `fplus-zari002` `12d266f` |
| 8E.3 | `save_result` เขียน `S` คู่เลขเอกสาร · `gc_status_complete` → `gc_status_cleared` (ผู้ใช้ rename) | `ZCL_ZARE002_SUBMIT` | ✅ `caf0216` · comment `8ea04b4` · ZARI003 rename เป็น `gc_status_cleared` `bb88592` |
| 8E.4 | ~~`StatusCriticality` 4 state~~ → **Status แสดงข้อความจาก domain** (`ZI_ZARE002_STATUS_VH` ใหม่ · ลบ `StatusCriticality` / `StatusIcon` `f010aa5`) · domain `S` = `Submitted - Not Cleared` (zari002 `129bc17`) | `ZI_ZARE002_PYMT` | ✅ `caf0216` |
| 8E.5 | ย้ายข้อมูลเก่า N ที่มี payment doc แต่ไม่มี clearing → S (ใช้ครั้งเดียว) | `ZCL_ZARE002_UTIL->migrate_submitted_status` | ✅ `caf0216` · รันบน tenant แล้ว 2026-09-29 |

## Phase 8D — Reject batch id + แจ้ง SBPA (เริ่ม 2026-09-29)

ออกแบบ (ผู้ใช้ตัดสิน 2026-09-29):
1. `rejectItem` สร้าง `reject_batch_id` = `YYYYMMDD_hhmmss` **เวลาไทย** ครั้งเดียวต่อการกด 1 ครั้ง → ใช้เป็น `BST_SAP_BatchId__c` ของ PATCH ราย item ไป SFDC แทน `request_id` (15 ตัวพอดี ไม่ถูกตัด) → record ที่ SFDC และ SBPA ได้ link กันได้ · field `request_id` ใน table ไม่แตะ
2. PATCH ผ่าน → จด batch id ลง `ZCL_ZARE002_STATUS_BUFFER`
3. saver เขียน `reject_batch_id` + `reject_message` = ข้อความ 003 (Reject สำเร็จ) ใน `UPDATE` เดิม แล้วเรียก `ZCL_ZARI003_REJECT_BATCH=>schedule( )` ลงทะเบียน bgPF (rollback = งานหายไปด้วย)
4. หลัง commit bgPF ยิง SBPA (OAuth 2.0 client credentials ของ arrangement — ไม่เขียน code ขอ token) แล้ว **เขียนทับ** `reject_message` ด้วยผลของ SBPA ทุกใบใน batch
5. ไม่มี `reject_status` — Reject เองเก็บเป็น `status = R` อยู่แล้ว · หน้าจอ ZARE002 **ไม่แสดง** field ใหม่ทั้งคอลัมน์และ filter

| # | งาน | Object | Status |
|---|---|---|---|
| 8D.1 | table +2 field ลำดับ `reject_batch_id` → `submit_message` → `clearing_message` → `reject_message` (`CHAR 25` / `CHAR 200`) | `ZTAR_I002_PYMT` (ZARI002) | ✅ `fplus-zari002` `44b5281` (2026-09-29) |
| 8D.2 | ตัวยิง SBPA (draft รอ spec OQ-45) + bgPF operation + message 010–013 | `ZCL_ZARI003_REJECT_BATCH` (+test) · `ZCL_ZARI003_REJECT_BATCH_BG` · `ZARI003` 010–014 | ✅ `fplus-zari003` `30ee98b` (2026-09-29) · 4 test เขียว |
| 8D.3 | connectivity ขาออกไป SBPA | `ZARI003_REJECT_BATCH_REST` (path `/`) · `ZCS_REJECT_BATCH` (OAuth 2.0 client credentials) · `ZCA_REJECT_BATCH` × `SBPA_DEV` (ผู้ใช้ผูกเอง) | ✅ `30ee98b` · arrangement ผูกแล้ว (OAuth 2.0 client credentials) |
| 8D.4 | Reject สร้าง batch id + saver เขียน 2 field + เรียก `schedule( )` | `ZBP_R_ZARE002` · `ZCL_ZARE002_STATUS_BUFFER` (+test) | ✅ `85e6935` (2026-09-29) · buffer 4 test |
| 8D.5 | ทดสอบ: batch id เดียวกันทุกใบในรอบ · SFDC ได้ batch id ใหม่ · `reject_message` = 003 ก่อน แล้วเป็นผล SBPA หลัง bgPF | | ✅ ปิด 2026-09-29 — ผู้ใช้สั่งปิด SBPA จะทดสอบเองเมื่อ API พร้อม (OQ-45) · ฝั่งเรารอรับ issue |

ข้อสงสัยที่เปิดไว้: OQ-42 (ส่งซ้ำ) · OQ-43 (เลขซ้ำในวินาทีเดียว) · OQ-44 (หน้า log ZARI002) · OQ-45 (spec SBPA)

## Phase 8F — SBPA query ใบที่ถูก Reject ด้วย reject batch id (ZARI003 · 2026-09-30)

SBPA ได้ batch id จาก 8D แล้วยิงเข้ามาดึงรายการไปสรุป email · สัญญา → `10_api_contract.md` หัวข้อ Rejected items

| # | งาน | Object | Status |
|---|---|---|---|
| 8F.1 | view 1 แถวต่อ item ใบ R ที่มี batch id | `ZI_ZARI003_REJECT_ITEM` | ✅ `fplus-zari003` `a888bcf` |
| 8F.2 | Web API `RejectedItems` | `ZAPI_ZARI003` · `ZAPI_ZARI003_O4` (published) | ✅ `a888bcf` |
| 8F.3 | inbound Basic · user ตัวเดิมของ `SBPA_DEV` | `ZCS_REJECT_ITEM` · `ZCA_REJECT_ITEM` | ✅ `a888bcf` · arrangement ผูกแล้ว |
| 8F.4 | ทดสอบ | | ✅ ปิด — SBPA ทดสอบเอง ฝั่งเรารอรับ issue |

## Phase 8G — filter ของหน้าจอ (issue จากผู้ใช้ 2026-10-01)

| # | งาน | Object | Status |
|---|---|---|---|
| 8G.1 | domain ใหม่ใน **ZARI002**: `ZD_SUBMIT_STATUS` (S Submitted / N Not Submitted) · `ZD_CLEARING_STATUS` (C Cleared / N Not Cleared) + `ZE_*` · `ZD_RESPONSE_STATUS` เพิ่มค่าว่าง = Not Sent | ZARI002 | ✅ `fplus-zari002` `758253c` |
| 8G.2 | VH จาก domain ผ่าน `DDCDS_CUSTOMER_DOMAIN_VALUE_T` · SFDC ตัด `W` | `ZI_ZARE002_SUBMIT_STATUS_VH` · `ZI_ZARE002_CLEARING_STATUS_VH` · `ZI_ZARE002_SFDC_STATUS_VH` | ✅ `587d6db` |
| 8G.3 | `IsSubmitted` / `IsCleared` เปลี่ยนจาก boolean Yes/No เป็นรหัส S/N · C/N + ข้อความ (คงชื่อ element ไว้เพราะ frontend / variant อ้างอยู่) · `SalesforceStatus` dropdown ผ่าน Adapt Filters เท่านั้น · default filter `CompanyCode = 2000` | `ZI_ZARE002_PYMT` · `ZC_ZARE002` + ddlx | ✅ `587d6db` |

## Phase 8H — status E เมื่อ post JE ไม่ผ่าน (requirement ใหม่ 2026-10-01)

post JE ไม่ได้ → `E` ทั้งจาก **validate ไม่ผ่าน** (105 106 107 113 · เพิ่ม 8H.3) และ **FI ปฏิเสธ** (108) · **ยกเว้นใบ Cheque** (คง N) · 102 / 114 ไม่ทับ R / C · post ผ่านแต่ยังไม่เห็นเลข JE → คงเดิม · หลังจากนั้น **E ทำงานเหมือน N ทุกอย่าง** (Submit ซ้ำ → S · Reject → R)

| # | งาน | Object | Status |
|---|---|---|---|
| 8H.1 | `save_result` + `iv_post_failed` · UPDATE `WHERE status IN ('N','E')` ไม่ทับ R/C/S | `ZCL_ZARE002_SUBMIT` | ✅ `d3c15cb` |
| 8H.3 | validate ไม่ผ่านก็ stamp E ด้วย (ช่องโหว่ที่ผู้ใช้เจอ: ใบยอดไม่ balance ยังเป็น New) · ยกเว้นใบ Cheque ดูจาก `payment_method` · rename `iv_post_failed` → `iv_mark_error` | `ZCL_ZARE002_SUBMIT` | ✅ `50c6689` · ผู้ใช้ทดสอบผ่าน 2026-10-01 |
| 8H.2 | duplicate check นับ `N` `S` `E` — ⚠️ ไม่ทำ = SFDC ส่งใบ E ซ้ำเข้ามาได้ มี 2 row ที่ Submit ได้ → post JE ซ้ำ · R ยังส่งซ้ำได้ | `ZCL_ZARI002_PROCESSOR` (+ test: R ส่งซ้ำได้ · E ได้ 010) | ✅ `fplus-zari002` `a9fbef1` |

flow ใหม่: ใบ E แก้ต้นเหตุแล้ว Submit ซ้ำ หรือ Reject แล้วให้ SFDC ส่งใบแก้เข้ามาใหม่ (SFDC ส่งใบ E ซ้ำเองไม่ได้)

## เวลา local ผ่าน `ZCL_UTILITY=>get_local_datetime` (2026-10-05)

เดิมบวก 7 ชั่วโมงเองใน 2 class → ย้ายไปใช้ method กลางของ ZBCUTILITY (timezone จาก parameter `BC/PARAM/TIMEZONE/LOCAL` · ไม่มีใช้ `UTC+7`)

| จุด | Object | หมายเหตุ | Status |
|---|---|---|---|
| `reject_batch_id` | `ZBP_R_ZARE002` → `build_reject_batch_id` | แปลงไม่สำเร็จ → ใช้เวลา UTC แทน (ไม่ให้ batch id ว่าง) | ✅ `eb5470c` |
| `BST_SAP_ResponseDate__c` | `ZCL_ZARI003_SFDC_RESULT=>build_response_date` | offset `+0700` ยังตายตัว (ผู้ใช้เลือก) · แปลงไม่สำเร็จ → UTC + `+0000` | ✅ `fplus-zari003` `a276fb0` |

admin field (`last_changed_at` ฯลฯ) ยังเก็บ UTC ตามมาตรฐาน · วันที่จาก SFDC ไม่แปลง

## Phase 8D (ต่อ) — ยิง API Trigger จริงของ SBPA (2026-10-07)

| เรื่อง | ค่า |
|---|---|
| path | `/public/irpa/runtime/v1/apiTriggers/<TRIGGER_ID>/runs` |
| header | Bearer (OAuth 2.0 client credentials ของ arrangement) + **`irpa-api-key`** |
| body | `{"invocationContext":"${invocation_context}","input":{"RejectBatchID":"<batch id>"}}` — ชื่อ input `RejectBatchID` ตาม automation ของ SBPA |
| config | Additional Properties ของ `ZCS_REJECT_BATCH`: `API_KEY` (`ZE_SBPA_API_KEY` CHAR 128 · Is Secure) · `TRIGGER_ID` (`ZE_SBPA_TRIGGER_ID` CHAR 36) → กรอกใน `ZCA_REJECT_BATCH` **ทุกระบบ** (SBPA ออก key / trigger id ใหม่แต่ละ environment) |
| ไม่มีค่า | message `ZARI003` 015 ลง `reject_message` ไม่ยิง |

Status: ✅ code `fplus-zari003` `a89823e` · unit test ผ่าน 5 ตัว · ⬜ **รอทดสอบยิงจริงบน DEV** — ถ้าได้ 015 ทั้งที่กรอกครบ = ABAP อ่าน property Is Secure ไม่ได้ → เอาติ๊กออก

## Phase 8I — One-time customer ตอน post JE (2026-10-12)

spec ฟังก์ชันนอล: customer code ขึ้นต้น **`OT`** = one-time → อ่านชื่อ/ที่อยู่จาก `I_OneTimeAccountCustomer` (released C1) ของ **invoice ของ item แรก** (company code ของใบ · ปีบัญชีจาก `I_JournalEntry` ตาม invoice posting date · กรอง Customer) → ใส่ `_OneTimeCustomerSupplier` ใน header ของ `I_JournalEntryTP~Post` (structure · 1 ชุดต่อเอกสาร)

| CDS field | API field |
|---|---|
| `BusinessPartnerName1`–`4` | `Name` `Name2`–`Name4` |
| `CityName` · `Country` · `PostalCode` | ชื่อเดียวกัน |
| `TaxID3` | `TaxNumber3` |
| `StreetAddressName` | `BusinessPartnerStreetName` |

ไม่เจอข้อมูล → message **115** + status **E** · ตัวอย่างทดสอบ: payment `0000000368` ลูกค้า `OT00000003` invoice `6000000004`

| Object | Status |
|---|---|
| `ZCL_ZARE002_JOURNAL_ENTRY` (`ty_one_time_customer` · `is_one_time_customer` · `read_one_time_customer` · `build` + `is_one_time`) + 3 test | ✅ `800bd16` · unit test ผ่าน |
| `ZCL_ZARE002_SUBMIT` (ขั้น 3.1 + อ่าน `invoice_posting_date`) · message 115 | ✅ `800bd16` |

⚠️ OQ-46: Clear Incoming Payments ยังไม่รองรับบัญชี one-time (KBA 3776393) — ใบ one-time อาจค้างเป็น S

## คอลัมน์ + filter Reject Batch ID (issue 2026-10-12)

`ZI_ZARE002_PYMT` (`reject_batch_id as RejectBatchId`) → `ZC_ZARE002` (`_Payment.RejectBatchId`) → ddlx: lineItem 170 `#MEDIUM` (ถัดจาก Reject Reason) · selectionField 100 | ✅ `c238f5a`

## Phase 8J — Reject ยิง SFDC ทีละ payment ผ่าน sObject Collections (OQ-47 · 2026-10-14)

ปัญหา: Composite all-or-nothing ได้แค่ ≤ 25 subrequest ต่อ call → Reject จำกัด 25 item ต่อการกด และใบใหญ่อาจเปลี่ยนใน SFDC แค่บางส่วน · ทีม SFDC ตกลงให้ใช้ **sObject Collections** `PATCH /services/data/v66.0/composite/sobjects` · `allOrNone: true` · ≤ 200 record/call

| ขั้นของ `rejectItem` | ก่อน | หลัง |
|---|---|---|
| 1–5 อ่าน + validate | ใบไหนไม่ผ่าน = fail ทั้งชุด | **เหมือนเดิม** (ผู้ใช้ยืนยัน) |
| 6 เช็คจำนวน | รวมทุกใบ > 25 → fail ทั้งชุด (004) | **ทุกใบเช็คก่อนส่งใบแรก** ใบไหน > 200 item → fail ทั้งชุด (004 ใหม่: เลขใบ + จำนวน item) |
| 7 ยิง SFDC | 1 call ทุกใบ | **1 call ต่อ 1 ใบ** · ขอ token ใหม่ทุก call (ไม่รู้ว่า token หมดอายุเมื่อไร) |
| 8 ใบที่ SFDC ไม่รับ | error + failed ทุกแถว | **ไม่รับทุกใบ** → error (แดง) + failed ทุกแถว · **รับบางใบ** → ใบที่ไม่รับได้ **warning (เหลือง)** ไม่ใส่ failed |
| 9 buffer + 003 | ทุกใบ | เฉพาะใบที่ SFDC รับ |
| 10 คืนแถว | ทุกแถวที่ติ๊ก | เหมือนเดิม |

**ทำไมเคสผสมห้ามใส่ failed**: ปุ่มเป็น `#CHANGE_SET` → `failed` แถวเดียว = rollback ทั้ง change set (เห็นจริง 2026-09-16) · ใบที่ SFDC รับไปแล้วจะค้าง N ฝั่ง SAP ขณะที่ SFDC เป็น Rejected · เช็ค 004 จึงต้องทำให้ครบก่อนเริ่มส่ง

`reject_batch_id` / response date ยังเป็น 1 ชุดต่อการกด · ใบที่สำเร็จทั้งหมดใช้เลขเดียวกัน · SBPA ได้รับแจ้ง 1 ครั้ง · saver / buffer ไม่แตะ

| Object | Status |
|---|---|
| ZARI003 `ZCL_ZARI003_SFDC_RESULT` (sObject Collections · `gc_max_records = 200`) + 11 test | ✅ `3fe7013` (repo zari003) |
| `ZBP_R_ZARE002` → `rejectItem` step 6–10 + ABAP Doc · message 004 | ✅ `b9cbfb1` · ขั้น 6 + 004 ถูกลบใน 8O `1ea5a33` |

⚠️ **ZARI003 `3fe7013` กับ ZARE002 `b9cbfb1` ต้องขนพร้อมกัน** — ZARI003 ตัวใหม่รับ 200 record แต่ ZARE002 ตัวเก่าส่งทุกใบรวมกันใน call เดียว (ไม่ all-or-nothing ต่อใบ)

ทดสอบ (ฟังก์ชันนอล): 2 ใบปกติ → R ทั้งคู่ batch id เดียว · 2 ใบ ใบ B item ID ผิด → A = R (เขียว) B = N (เหลือง) SFDC ใบ B ไม่เปลี่ยน · ใบเดียว ID ผิด → แดง ไม่มีอะไรเปลี่ยน · ใบ > 25 item → ผ่าน
ถ้าเคสผสม A กลับเป็น N → RAP ถือ warning เป็น failure ต้องทบทวน (ไม่คาดว่าเกิด)

## Phase 8K — payment_method รูปแบบใหม่จาก Salesforce (2026-10-20)

ที่มา: ZARI002 เปลี่ยน `payment_method` จาก `Cheque` / `Cash` / `Transfer` เป็น `<ประเภทการขาย>-<วิธีจ่าย>` 6 ค่า (`CA-` = Cash Sales · `CR-` = อื่น ๆ) เก็บตามที่ SFDC ส่งมาโดยไม่แปลงตัวพิมพ์ · ขยาย field เป็น char(20) ใน `ZTAR_I002_PYMT` / `ZTAR_I002_HDRLOG` · row เก่ายังเป็นคำเดิม

ปัญหาเดิม: `ZCL_ZARE002_SUBMIT` เทียบ `= 'Cheque'` ตรงตัว → `CA-Cheque` / `CR-Cheque` หลุดเข้า auto post และถูกตั้ง E

| แก้ | รายละเอียด |
|---|---|
| `ZCL_ZARE002_SUBMIT=>is_cheque` (public static ใหม่) | ลบช่องว่าง + ตัวพิมพ์ใหญ่ → ถ้ามี `-` ใช้ส่วนหลังขีดตัวสุดท้าย ไม่มีใช้ทั้งคำ → เท่ากับ `CHEQUE` · `gc_method_cheque` = `'CHEQUE'` |
| `process` (ไม่ตั้ง E ให้ใบเช็ค) · `validate` (message 104) | เรียก `is_cheque( )` แทนการเทียบตรง |
| test include ใหม่ `ltc_submit` (4 test) | true: `CA-Cheque` `CR-Cheque` `cr-cheque` `CA - CHEQUE` `Cheque` · false: `CA-Cash` `CR-Transfer` `Transfer` ค่าว่าง |
| `ZCL_ZARE002_UTIL` | `gc_test_payment_method` = `'CR-Transfer'` |

ไม่ต้องแก้: CDS / UI ไม่มี filter หรือ value help ที่ fix คำไว้ · message 104 ข้อความกลาง · คำ `cheque` ใน test ของ `ZCL_ZARE002_SUBMIT_HTTP` เป็นข้อความตัวอย่าง ไม่ใช่ค่า payment_method
นอก repo (แจ้งไว้): ZARI003 `ZI_ZARI003_REJECT_ITEM` ส่ง `PaymentMethod` ให้ SBPA ตรง ๆ → ถ้า SBPA/BOT มีเงื่อนไขกับคำเดิมต้องแจ้งทีม SBPA

| Object | Status |
|---|---|
| `ZCL_ZARE002_SUBMIT` + test classes · `ZCL_ZARE002_UTIL` | ✅ `90f43a5` · unit test ผ่าน (abapGit reformat บรรทัดว่าง/ชื่อ `CLASS … IMPLEMENTATION` ของ class อื่นด้วย — format อย่างเดียว) |

⚠️ **ขนพร้อม ZARI002 (payment_method char 20) รอบเดียวกัน** — ZARE002 เดี่ยว: util/test activate ไม่ผ่าน · ZARI002 เดี่ยว: ใบเช็คหลุดเข้า auto post

## Phase 8L — Partial payment (OQ-49 · 2026-10-22)

ตัวอย่าง: invoice `O600000134` ยอด 1,000 จ่าย 3 ครั้ง P1 300 (X) · P2 200 (X) · P3 500 (final, partial ว่าง)

| # | เหตุการณ์ | P1 | P2 | P3 | เกิดอะไร |
|---|---|---|---|---|---|
| 1 | Submit P1 | S | – | – | JE-1 ลูกหนี้ −300 · Reference1 = billing document (**เฟส A**) |
| 2 | คิว clearing | ไม่อยู่ | – | – | partial = X ถูกกรองออก (**เฟส B**) |
| 3 | Submit P2 | S | S | – | JE-2 −200 · Reference1 = billing document · ไม่อยู่ในคิว |
| 4 | Submit P3 | S | S | S | JE-3 −500 ไม่มี Reference1 |
| 5 | คิว clearing | – | – | อยู่ | invoice 1,000 ≠ paid 500 → หา Reference1 = billing document เจอ JE-1 JE-2 ส่งให้ BOT (**เฟส B**) |

> **เปลี่ยนใน 8M (`5b47880` · 2026-11-19):** เลิกเขียน Reference1 แล้ว · เอกสาร partial หาด้วย **10 ตัวท้ายของ Reference3** (= billing document) แทน · ตารางนี้คงไว้เป็นประวัติ
| 6 | BOT clear | | | | CL-1 clear invoice + JE-1 + JE-2 + JE-3 |
| 7 | BOT ส่งผลตาม JE-3 | **C** | **C** | **C** | ZARI003 stamp CL-1 ทุกใบ + SFDC `Completed` ทั้งชุด (**เฟส B · ZARI003**) |

ผู้ใช้ยืนยัน 2026-10-22: ก่อนใบ final ทุกใบ partial เป็น S ไม่มีเลข clearing · SFDC รู้ว่า Completed ตอนใบ final เท่านั้น
ไม่มีใบผสม (partial = X ทั้งใบ ยกเว้นใบสุดท้าย) · transaction ก่อนเฟส A ไม่ต้องจัดการ

| เฟส | Object | Status |
|---|---|---|
| A | `ZCL_ZARE002_JOURNAL_ENTRY` (Reference1 · `gc_partial` + 2 test) · `ZCL_ZARE002_SUBMIT` (อ่าน `partial_amount` · validate 105 `billing document of partial payment`) | ✅ `311f474` (2026-10-22) |
| B | `ZI_ZARE002_CLEARING_PARTIAL` (ใหม่) · `ZI_ZARE002_CLEARING` (ตัด item X + `_PartialPayments`) · `ZAPI_ZARE002` (`PartialPayments`) | ✅ `3b7ee6c` (ผู้ใช้เปลี่ยน `ClearingAccountingDocument` → `ClearingJournalEntry`) |
| B | ZARI003 `ZCL_ZARI003_CLEARING_RESULT` (`read_partial_payments` · step 6 ปิดใบ partial + SFDC) · message 016 | ✅ zari003 `c015650` |

รอ: ทดสอบ end-to-end (P1/P2/P3) · ทีม BOT อ่าน `_PartialPayments` (สัญญาใน `10_api_contract.md`) · **ขน ZARE002 + ZARI003 เฟส B พร้อมกัน**

## Phase 8M — Reference Key 3 + AdvancePayment เป็น flag (2026-11-17)

ที่มา: ทีมฟังก์ชันนอลขอให้ (1) เขียน Reference Key 3 (`Reference3IDByBusinessPartner` / BSEG-XREF3) ลงบรรทัดลูกค้าของเอกสารตอน Submit (2) BOT ได้ค่า Ref3 จาก API (3) `AdvancePayment` ใน API เป็น flag

| เอกสาร | บรรทัด | ค่า |
|---|---|---|
| invoice (`ztar_i002_item-accounting_document`) | บรรทัด D ที่ไม่ใช่ Special G/L บรรทัดเดียว · หาปีบัญชีจาก `invoice_posting_date` | เลข invoice + `billing_document` |
| payment JE ที่ Submit post | บรรทัดลูกหนี้ของแต่ละ item (ไม่นับบรรทัด Z) · จับคู่ด้วยเลขบรรทัดที่ `build` ส่งไป (พิสูจน์จากข้อมูล tenant: เลขบรรทัดจริง = `glaccountlineitem`) | เลข JE + `billing_document` |

กติกา (ผู้ใช้ยืนยัน): item ไม่มี billing document ไม่เขียน · เอกสารต้องมีแต่ค่าเต็ม ห้ามค่าชั่วคราว · เขียนพร้อม Submit (หลัง `COMMIT ENTITIES` ของ Post เพราะ late numbering) · ไม่ผ่าน = Submit ยังสำเร็จ ต่อข้อความ 116 ท้าย `submit_message` แล้ว user แก้มือในระบบ

`AdvancePayment` = X เมื่อ advance ของใบนี้ < 0 **หรือ** (partial ว่าง **และ** มีใบก่อนหน้าของลูกค้า + company code เดียวกันที่ post JE แล้ว ไม่ใช่ Reject advance < 0 มี item partial X อย่างน้อย 1 ใบ **และ** ลูกค้ายังมีบรรทัด Special G/L Z ไม่ clear)

**ปรับ 2026-11-25 (เฟส D):** ทั้งสองทางต้องผ่าน **ยอดรวม `AmountInTransactionCurrency` ของบรรทัด Z ที่ยังไม่ clear = 0** ด้วย · ≠ 0 ไม่ส่ง X รอยอดลงตัวครั้งถัดไป (ฟังก์ชันนอลยืนยัน)

| เฟส | Object | Status |
|---|---|---|
| A | `ZI_ZARE002_ADVANCE_USED` · `ZI_ZARE002_SPECIAL_GL_OPEN` (ใหม่) · `ZI_ZARE002_CLEARING` (`InvoiceRefKey3` `PaymentRefKey3` · `AdvancePayment` flag) · `ZI_ZARE002_CLEARING_PARTIAL` (`PartialRefKey3`) | ✅ `5f41076` · สัญญา `10_api_contract.md` `1fb7cd2` |
| B | `ZCL_ZARE002_JOURNAL_ENTRY` (`build_payment_ref3` · `read_invoice_ref3` · `change_reference3` + 2 test) · `ZCL_ZARE002_SUBMIT` (`update_reference3`) · message 116 · `ZI_ZARE002_REF_KEY3` (ใหม่) · `ZR_ZARE002` (`_RefKey3`) · `ZC_ZARE002` + ddlx (คอลัมน์ Acc. Ref. Key 3 / Submit Ref. Key 3) | ✅ `d1ce8a9` · ATC + unit test ผ่าน |
| D | `ZI_ZARE002_SPECIAL_GL_OPEN` (`OpenAmount` = sum cast `abap.dec(23,2)`) · `ZI_ZARE002_CLEARING` (`OpenAmount = 0` ครอบทั้งสองทาง) | ✅ `ba87471` (2026-11-25) |

ยังต้องพิสูจน์ด้วย Submit จริง:
- เลขบรรทัด invoice 3 หลัก → 6 หลัก (`001` → `000001`) ที่ action `Change` รับ
- `Change` แก้ XREF3 ของ invoice SD ได้ (ฟังก์ชันนอลเคยแก้มือได้ → น่าจะได้)
- `%control-_aparitems` ทำงานตามคาด (แก้แค่ Ref3 field อื่นไม่ถูกเขียนทับ)
- คอลัมน์ใน report ขึ้นค่าหลัง Submit · ใบที่ไม่ผ่านได้ข้อความ 116

| C | `ZCL_ZARE002_JOURNAL_ENTRY` (เลิกเขียน Reference1 · ลบ 2 test ของ Ref1) · `ZI_ZARE002_CLEARING_PARTIAL` (`Item.billing_document = right( Partial.Reference3IDByBusinessPartner, 10 )`) | ✅ `5b47880` (2026-11-19) |

เฟส C (ผู้ใช้ยืนยัน 2026-11-19): `PartialRefKey3` คงสูตร `concat` เดิม · ทีม BOT ไม่ได้ใช้ Ref1 แล้ว · ใบ partial เก่าที่มีแต่ Ref1 ไม่ขึ้นใน `_PartialPayments` อีก (รับทราบ) · ใบที่เขียน Ref3 ไม่ผ่าน (116) ไม่ขึ้นจนกว่า user แก้มือ

ข้อจำกัด: ใบที่ Submit ครั้งก่อน post ได้แต่บันทึกเลขไม่ทัน (ขั้น 4 ของ `process` คืน 109 ทันที) ไม่ถูกเขียน Ref3 อัตโนมัติ → report ขึ้นว่าง ให้ user แก้มือ
ค้างตรวจบน tenant: `$metadata` ของ `ZAPI_ZARE002_O4` ต้องเห็น `AdvancePayment` เป็น `Edm.String` (ไม่เห็น → publish ใหม่) · ทีม BOT ต้องรู้ว่า `AdvancePayment` เปลี่ยนจากยอดเป็น flag (breaking)

## Phase 8N — ปุ่ม Refresh ปิดใบที่ user clear เองในระบบ (2026-11-25)

ที่มา: ฟังก์ชันนอลขอว่า ถ้า user clear invoice เองในระบบโดยไม่ผ่าน BOT ใบใน report ต้องปิดได้เหมือนกรณีที่ BOT ส่งผลมา
- แผนแรกคือตรวจตอนกด **Go** แต่ทำไม่ได้ เพราะ Go เป็น OData READ ซึ่ง RAP ห้ามเขียน DB และห้าม COMMIT
- ผู้ใช้จึงเลือกทำเป็นปุ่ม **Refresh** แทน

ลำดับการทำงาน:
1. ปุ่ม Refresh เป็น static action `refreshClearing` จึงไม่ต้องเลือกแถว
2. handler ทำแค่จด flag (`lcl_refresh_request=>gv_requested`) แล้วแสดงข้อความ 009
3. `save_modified` ลงทะเบียน bgPF ผ่าน `ZCL_ZARE002_REFRESH_BG=>schedule( )`
4. `cleanup_finalize` ล้าง flag
5. bgPF ทำงานแบบ uncontrolled:
   - หาใบที่ status S และมี payment JE แต่ยังไม่มีเลข clearing
   - หาบรรทัด D ของ invoice ที่ไม่ใช่ Special G/L ใน `I_OperationalAcctgDocItem` ด้วย company code + `accounting_document` + ปีของ `invoice_posting_date`
6. `decide` (pure method) ตัดสินว่าใบไหนปิดได้:
   - ต้องเจอบรรทัดของ invoice ครบทุก item และทุกบรรทัดมี `ClearingJournalEntry`
   - เลข clearing ใช้ของ item ที่ `accounting_document` น้อยที่สุด (เผื่อ user clear พลาดด้วยเลขต่างกัน)
   - ข้ามใบที่มี item partial X เพราะใบสุดท้ายของ invoice เดียวกันปิดให้แล้ว และกันการแจ้ง SFDC ซ้ำ
7. ใบที่ปิดได้ส่งเข้า `ZCL_ZARI003_CLEARING_RESULT->process` ทีละใบ โดยตั้ง `clearing_status = gc_bot_success` และ `request_id = ZARE002_REFRESH`
   - ผลจึงเหมือนกรณี BOT ทุกอย่าง: ข้อความ 007 ของ ZARI003, status C, ปิดใบ partial และแจ้ง Salesforce

ผลไม่ขึ้นทันที เพราะงานทำแบบ asynchronous ต้องกด Go อีกครั้ง (ผู้ใช้รับได้) · ไม่แก้ ZARI002 / ZARI003 · เลข clearing ยังเก็บที่ header ตามเดิม

| Object | การเปลี่ยน | Status |
|---|---|---|
| `ZR_ZARE002` · `ZC_ZARE002` (BDEF) | `static action refreshClearing` · `use action refreshClearing` | ✅ `eda9c40` |
| `ZBP_R_ZARE002` | `lcl_refresh_request` · handler `refreshClearing` · global auth · `save_modified` schedule · `cleanup_finalize` ล้าง flag | ✅ `eda9c40` |
| `ZC_ZARE002` (ddlx) | ปุ่ม Refresh position 3 | ✅ `eda9c40` |
| `ZCL_ZARE002_REFRESH_BG` (ใหม่) | `if_bgmc_op_single_tx_uncontr` · `schedule` · `decide` + 4 unit test | ✅ `eda9c40` · ATC + unit test ผ่าน |
| message `ZARE002` 009 | `Checking for manual clearing. Press Go again shortly to see the result` | ✅ `eda9c40` |

ค้างตรวจบน tenant:
- RAP เรียก `save_modified` ให้ static action ที่ไม่แก้ข้อมูลใด ๆ หรือไม่
  - ตรวจได้จากแอป Monitor Background Processes หลังกด Refresh
  - ถ้าไม่มีงานเกิดขึ้น ให้ย้ายการลงทะเบียน bgPF ไปจุดอื่นใน object เดิม
- ปุ่ม Refresh กดได้โดยไม่ต้องติ๊กแถว
- ทดสอบ: clear มือครบทุก item → Refresh → Go → ได้เลข clearing, ข้อความแบบ BOT, status Cleared และช่อง Salesforce อัปเดต · ใบที่ clear ไม่ครบต้องยังเป็น Submitted

## Phase 8O — Reject ใบเกิน 200 item หั่นส่ง SFDC (2026-11-30)

ที่มา: ใบ `0000001322` มี 299 item กด Reject แล้วได้ message 004
- ปรับ `selectionLimit` ใน manifest เป็น 500 แล้ว ฝั่ง Fiori เลือกได้ครบ แต่ข้อจำกัด 200 ของ backend ยังอยู่
- ข้อจำกัดนี้มาจาก sObject Collections ที่รับได้ไม่เกิน 200 record ต่อ call (8J)
- ผู้ใช้เลือก **ทาง A**: หั่นส่งทีละ 200 แบบเดียวกับ path Completed

พฤติกรรมใหม่:
- ส่งทีละ 200 record ชุดถัดไปยิงเฉพาะเมื่อชุดก่อนผ่าน
- ชุดไหนล้ม ทั้งใบถือว่าไม่ผ่าน ใช้ logic error / warning เดิม และใบไม่ถูก stamp R
- ชุดที่ SFDC รับไปแล้วไม่ถูกย้อนกลับ ใบใหญ่จึงอาจถูก Reject ใน SFDC แค่บางส่วน (ผู้ใช้รับได้)
  - user กด Reject ซ้ำได้ ระบบส่งทั้งใบใหม่ด้วยค่าเดิมไม่มีผลเสีย
- `error_index` บวก offset ของชุด เพื่อให้ message ชี้ item ถูกตัว

**เจอ bug เดิมใน ZARI003 ระหว่างทำ:** `send_payment_result` (path Completed) เช็ค record สุดท้ายด้วย `sy-tabix` หลัง `APPEND`
- `APPEND` เปลี่ยน `sy-tabix` เป็นลำดับใน `lt_batch`
- ใบ ≤ 200 item ทำงานถูกโดยบังเอิญ
- ใบเกิน 200 item ไม่ส่งชุดสุดท้ายเลยแต่รายงาน S
- แก้โดยเก็บ `sy-tabix` ไว้ก่อน `APPEND`

| Object | การเปลี่ยน | Status |
|---|---|---|
| `ZBP_R_ZARE002` | `rejectItem` ลบขั้น 6 (เช็ค > 200) · ขั้น 7 หั่นส่งทีละ `gc_max_records` · ABAP Doc | ✅ `1ea5a33` |
| message `ZARE002` 004 | ลบ | ✅ `1ea5a33` |
| ZARI003 `ZCL_ZARI003_SFDC_RESULT` | แก้ bug `sy-tabix` ใน `send_payment_result` · ABAP Doc เรื่องหั่นหลาย call | ✅ `81b259f` (repo zari003) |

⚠️ **ZARI003 `81b259f` กับ ZARE002 `1ea5a33` ต้องขนพร้อมกัน**

✅ ทดสอบบน tenant ผ่าน (2026-11-30): Reject ใบ `0000001322` (299 item) สำเร็จ

## Phase 8P — Submit รับได้ 300 ใบต่อ request (2026-12-01)

ที่มา: OQ-50 Submit 299 ใบได้ "Submit failed. Please try again."
- frontend extension ยิง `POST ZARE002_SUBMIT` request เดียวทั้ง 299 ใบ
- backend ตอบ 400 `Too many payments (299), maximum 60` ไม่มีใบไหนถูก post
- ผู้ใช้เลือก **ทาง B**: เพิ่มเพดานที่ backend เพราะไม่อยาก customize frontend มาก

| Object | การเปลี่ยน | Status |
|---|---|---|
| `ZCL_ZARE002_SUBMIT_HTTP` | `gc_max_payments` 60 → 300 (ข้อความ 400 และหน้า GET usage อ่านค่าจาก constant) | ✅ `5f898b3` |

ความเสี่ยง: post ต่อใบประมาณ 1 วินาที 300 ใบ ≈ 5 นาที และยังไม่รู้เพดานเวลา HTTP ของ Public Cloud
- ถ้า request ถูกตัดกลางทาง ใบที่ commit แล้วยังอยู่ หน้าจอได้ error แทนผลสรุป
- Submit ซ้ำปลอดภัย ใบที่ post แล้วได้ `A`

⬜ ทดสอบบน tenant: Submit 299 ใบ วัดเวลา request ในแท็บ Network

### ⚠️ ก่อน handover (ต้องทำ)

| # | งาน | สถานะ |
|---|---|---|
| H-1 | **ลบ `ZCL_ZARE002_UTIL` ทั้ง class** (รวม `submit_poc` · `set_test_data` · `reset_payment` · `test_sfdc_bearer`) | ⬜ |
| H-2 | ~~เปิดการยิง SFDC ของ Reject กลับ (เอา stub ออก)~~ | ✅ `7653f57` |
| H-3 | ~~แจ้งทีม BOT ว่า URL ของ API #3 เปลี่ยนเป็น `ZARI003_CLEARING`~~ | ✅ 2026-09-29 |
| H-4 | transport **ZARI003 ขึ้นก่อนหรือพร้อม ZARE002** (Reject เรียก `ZCL_ZARI003_SFDC_RESULT`) | ⬜ ตอน transport |
| H-5 | ลบ `ZCL_ZARI002_SPIKE` + `ZCL_ZARI002_UTIL` (ZARI002) พร้อม H-1 | ⬜ |
| H-6 | checklist ขึ้น TEST → `docs/11_transport_to_test.md` (ลำดับ ZBCUTILITY → ZARI002 → ZARI003 → ZARE002 · arrangement · ค่า hardcode) | ✅ ตรวจแล้ว 2026-09-29 |

ชื่อ 8B.2–8B.6 เป็น tentative — confirm ทีละขั้นก่อนส่ง code

### บันทึกเดิม (ก่อนได้ spec)

ทั้ง Submit และ Reject ต้องเกี่ยวกับ FI document (ผู้ใช้แจ้ง 2026-09-16) — Reject ทำ SFDC ก่อน (8A)
ส่วน post FI ยังไม่มี spec · คำถามที่ต้องถามทันทีที่ได้ spec:
- Reject post FI document **แบบไหน** (reversal? ใบ reject แยก? หรือแค่ Submit ที่ post)
- **`sap_payment_method` ไม่มีแล้ว** (OQ-27) — แยกประเภทการจ่ายจาก `payment_method` (`Cheque` / `Cash` / `Transfer`)
- released API สำหรับ post: `I_JournalEntryTP` หรืออื่น — เช็ค Released Objects
- หลัง post สำเร็จ stamp `status` = `S`/`W`/`E` + แจ้ง SFDC `Completed` ด้วย class เดียวกับ 8A
- post ผ่าน EML ของ BO SAP ใน handler (commit พร้อม LUW เรา) หรือใน saver — ต้องตัดสิน
- OQ-26 (all-or-nothing) กระทบ post หลายใบใน change set เดียว

ค้างจาก Phase 7 ที่ยังต้องทำ: 7.6 ABAP Unit · 7.8 concurrency / draft ค้าง · ลบ `ZCL_ZARE002_SPIKE`

---

## นอก scope เฟสนี้ — บันทึกไว้กันลืม

- **สิทธิ์ตาม company code** — hold (OQ-15) · เมื่อทำ: auth object + DCL + `#CHECK` + IAM restriction + role
- **Object Page** — ถ้าวันหน้าต้องดูรายละเอียดรายใบ
- **การแจ้งผลกลับ Salesforce** — เป็นงานของ ZARI003
