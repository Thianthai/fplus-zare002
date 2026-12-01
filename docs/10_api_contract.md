# 10 — API Contract ของ ZARE002

เอกสารสำหรับทีม Fiori และทีม BOT · ฝั่ง ABAP เป็นผู้ดูแล contract นี้
เปลี่ยนอะไรจะแจ้งก่อนเสมอ

| API | ทิศทาง | สถานะ |
|---|---|---|
| **#1 Submit** | Fiori → ABAP | ✅ ใช้งานได้ (2026-09-22) |
| ~~#2 Clearing request~~ | ABAP → BOT | 🗑️ **ตัดทิ้ง 2026-09-23** — BOT เปลี่ยนไปดึงงานเองด้วย API #4 |
| **#4 Pending clearing** | BOT → ABAP (query) | ✅ ใช้งานได้ (2026-09-23) |
| **#3 Clearing result** | BOT → ABAP (ส่งผล) | ✅ ใช้งานได้ (2026-09-24) |

**flow รวม**: ผู้ใช้กด Submit กลางวัน -> API #1 post JE -> ใบค้างคิว ·
BOT ตั้ง job ตี 2 ดึงคิวจาก API #4 -> clear ผ่าน App Clear Incoming Payments -> ส่งเลข clearing กลับทาง API #3

---

## API #1 — Submit payments

### Endpoint

```
POST /sap/bc/http/sap/ZARE002_SUBMIT
```

- เรียกแบบ **relative URL** จากหน้า app ได้เลย ใช้ session ของผู้ใช้ที่ login อยู่
- สิทธิ์: ผู้ใช้ที่เข้า app **Automatic Incoming Payments** ได้ (business catalog `ZBC_ZARE002`)
  จะเรียก API นี้ได้อัตโนมัติ ไม่ต้องขอสิทธิ์เพิ่ม
- **ไม่ต้องใช้ CSRF token** — tenant นี้ไม่บังคับ (`GET x-csrf-token: fetch` คืน `null` และ POST ผ่าน)
  จะส่ง header มาด้วยก็ไม่มีผลเสีย
- `Content-Type: application/json`

### GET = เอกสารในตัว

```
GET /sap/bc/http/sap/ZARE002_SUBMIT
```

ตอบตัวอย่าง request / response / ความหมายของ Outcome / ข้อจำกัด กลับมาเป็น JSON
เปิดใน browser ที่ login launchpad อยู่ได้เลย ใช้เช็คว่า service ทำงานอยู่ด้วย

### Request

```json
{
  "Payments": [
    "FA163E19-5F2E-1FE1-AAE6-A0E51561A3EF",
    "FA163E195F2E1FE1AAE6A0E51561A3F0"
  ]
}
```

| Field | ชนิด | รายละเอียด |
|---|---|---|
| `Payments` | array of string | `PaymentUuid` ของใบที่ผู้ใช้เลือก รับทั้งแบบ 36 ตัวมีขีดและ 32 ตัวไม่มีขีด ตัวพิมพ์เล็ก/ใหญ่ก็ได้ |

- สูงสุด **300 ใบ** ต่อ 1 request (เกินได้ 400) — เดิม 60 ใบ ขยายใน Phase 8P (OQ-50)
- `PaymentUuid` ซ้ำในคำขอเดียว ระบบตัดให้เหลือครั้งเดียว
- ค่าที่ส่งมาคือ `PaymentUuid` ของ entity ไม่ใช่ `PaymentDocumentNo`

### Response 200

```json
{
  "Status": "S",
  "Message": "Payments posted successfully: Success 1 / Error 1",
  "Success": 1,
  "Error": 1,
  "Results": [
    {
      "PaymentUuid": "FA163E19-5F2E-1FE1-AAE6-A0E51561A3EF",
      "PaymentDocumentNo": "1000000002",
      "Outcome": "P",
      "AccountingDocument": "3200000010",
      "Message": "Payment 1000000002 posted: document 3200000010"
    },
    {
      "PaymentUuid": "FA163E19-5F2E-1FE1-AAE6-A0E51561A3F0",
      "PaymentDocumentNo": "1000000003",
      "Outcome": "E",
      "AccountingDocument": "",
      "Message": "Payment 1000000003: cheque must be posted manually"
    }
  ]
}
```

| Field | ชนิด | รายละเอียด |
|---|---|---|
| `Status` | string(1) | `S` = สำเร็จอย่างน้อย 1 ใบ · `E` = ไม่สำเร็จเลย |
| `Message` | string | ข้อความสรุปพร้อมแสดงผู้ใช้ทันที ไม่ต้องประกอบเอง |
| `Success` | int | จำนวนใบที่ `Outcome` เป็น `P` หรือ `A` |
| `Error` | int | จำนวนใบที่ `Outcome` เป็น `E` |
| `Results` | array | 1 แถวต่อ 1 ใบ เรียงตามลำดับที่ประมวลผล |
| `Results[].PaymentUuid` | string | 36 ตัวมีขีด ใช้ map กลับไปหาแถวบนตาราง |
| `Results[].PaymentDocumentNo` | string | เลขใบจาก SBPA ใช้แสดงใน message ให้ผู้ใช้อ่าน |
| `Results[].Outcome` | string(1) | `P` / `A` / `E` — ดูตารางล่าง |
| `Results[].AccountingDocument` | string | เลขเอกสารบัญชีที่ post ได้ ว่างเมื่อ `E` |
| `Results[].Message` | string | ข้อความของใบนั้น ภาษาอังกฤษ ไม่เกิน 200 ตัว |

| Outcome | หมายถึง | นับเป็น |
|---|---|---|
| `P` | post เอกสารบัญชีสำเร็จในรอบนี้ | Success |
| `A` | ใบนี้เคย post ไว้แล้ว ยังไม่ได้ clearing ระบบไม่ post ซ้ำ | Success |
| `E` | ไม่ผ่าน ดูเหตุผลที่ `Message` | Error |

ข้อความใน `Message` ระดับบนสุดมี 3 แบบ

| เคส | Status | Message |
|---|---|---|
| สำเร็จทั้งหมด | `S` | `Payments posted successfully: Success 3` |
| สำเร็จบางส่วน | `S` | `Payments posted successfully: Success 2 / Error 1` |
| ไม่สำเร็จเลย | `E` | `Payments posted failed: Error 3` |

### Response 400

โครงเดียวกับ 200 เพื่อให้อ่าน `Status` กับ `Message` ที่เดียวทุกเคส

```json
{ "Status": "E", "Message": "Payments is empty", "Success": 0, "Error": 0, "Results": [] }
```

เกิดเมื่อ body ไม่ใช่ JSON ที่อ่านได้ · `Payments` ว่าง · `PaymentUuid` ผิดรูปแบบ · เกิน 300 ใบ
ในกรณีนี้ **ไม่มีใบไหนถูกประมวลผลเลย**

### Response 405

method อื่นนอกจาก `GET` / `POST`

---

## สิ่งที่ฝั่ง Fiori ต้องรู้

1. **ต่อใบ 1 transaction** — ใบที่ไม่ผ่านไม่กระทบใบอื่น ถ้า body ถูกต้องจะได้ `200` เสมอ
   แม้ทุกใบจะเป็น `E` (ไม่ใช่ error ของ HTTP)
2. **เวลา** — post ต่อใบประมาณ 1 วินาที 300 ใบ ≈ 5 นาที
   ถ้า request ถูกตัดกลางทาง ใบที่ commit แล้วยังอยู่ และ Submit ซ้ำจะได้ `A`
   ตั้ง timeout ฝั่ง client ให้พอ และแสดง busy indicator ระหว่างรอ
3. **หลังได้ response** — refresh ตาราง คอลัมน์ **Payment Doc** ของใบที่สำเร็จจะมีค่า
   แล้วแสดง popup จาก `Status` กับ `Message` ระดับบนสุด พร้อมรายการ `Results[].Message`
4. **ปุ่ม Submit กดซ้ำได้** — ใบที่มี Payment Doc แล้วแต่ยังไม่มี Clearing Doc จะได้ `A`
   ใบที่มีครบทั้งสองจะได้ `E` พร้อมข้อความว่าทำครบแล้ว
5. **ยังไม่มี clearing** — ตอนนี้ใบที่สำเร็จจะได้ Payment Doc อย่างเดียว
   Clearing Doc ยังว่างและ status ยังไม่เป็น Completed จนกว่า API #2/#3 กับ BOT จะเสร็จ (8B.5 / 8B.6)

### ตัวอย่างเรียกจาก UI5

```javascript
const response = await fetch("/sap/bc/http/sap/ZARE002_SUBMIT", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ Payments: selectedPaymentUuids })
});

if (!response.ok) {
  const { Message } = await response.json();
  // body ผิดรูปแบบ ไม่มีใบไหนถูกประมวลผล โครง response เหมือนเคส 200
  return;
}

const { Status, Message, Success, Error: errorCount, Results } = await response.json();
// Status และ Message ใช้ขึ้น popup ได้ทันที
// Results ใช้แสดงรายบรรทัด แล้ว refresh ตาราง
```

---

## ข้อความที่ผู้ใช้จะเห็น (message class `ZARE002`)

| No | ข้อความ | เกิดเมื่อ |
|---|---|---|
| 101 | `Payment &1 not found` | `PaymentUuid` ไม่มีในระบบ |
| 102 | `Payment &1 has already been rejected` | ใบถูก reject แล้ว |
| 103 | `Payment &1 already posted (document &2), clearing pending` | `Outcome = A` |
| 104 | `Payment &1: cheque must be posted manually` | `payment_method = Cheque` |
| 105 | `Payment &1: missing &2` | ไม่มี item / ไม่มี G/L account / ไม่มี currency / ไม่มี customer code |
| 106 | `Payment &1 does not balance (difference &2)` | ยอดเดบิตไม่เท่าเครดิต ข้อมูลจาก SBPA ไม่ครบหรือไม่ตรงกันเอง |
| 107 | `Special G/L open item balance is not enough` | ใช้เงินรับล่วงหน้าแต่ยอดค้างไม่ตรงกับที่ขอใช้ |
| 108 | `Payment &1: &2&3&4` | FI ปฏิเสธการ post ข้อความที่ตามมาเป็นของ FI เอง |
| 109 | `Payment &1 posted: document &2` | `Outcome = P` |
| 113 | `Payment &1 is incomplete: &2 is missing` | ใบไม่มี Salesforce ID หรือมี item ที่ไม่มี Salesforce item ID |
| 114 | `Payment &1 has already been completed` | ใบปิดงานแล้ว มีครบทั้ง Submit Document และ Clearing Document |
| 110 | `Payments posted successfully: Success &1` | `Message` ระดับบนสุด สำเร็จทั้งหมด |
| 111 | `Payments posted successfully: Success &1 / Error &2` | `Message` ระดับบนสุด สำเร็จบางส่วน |
| 112 | `Payments posted failed: Error &1` | `Message` ระดับบนสุด ไม่สำเร็จเลย |

---

## API #4 — Pending clearing (OData V4 Web API)

BOT ดึงรายการที่ post JE แล้วแต่ยังไม่ได้ clear ไปทำเอง

### Endpoint

```
GET https://my442178-api.s4hana.cloud.sap/sap/opu/odata4/sap/zapi_zare002_o4/srvd_a2x/sap/zapi_zare002/0001/ClearingItems
```

- Communication Arrangement **`ZCA_CLEARING_ITEM`** (scenario `ZCS_CLEARING_ITEM`) × Communication System `SBPA_DEV`
- Authentication: **Basic** ด้วย communication user ของ BOT
  — ทดสอบด้วย communication user ตัวจริงของ BOT แล้ว (2026-09-27) อ่านได้ครบทุก field รวม `InvoiceAccountingDocYear` ที่ต้อง join `I_JournalEntry`
- อ่านอย่างเดียว ไม่มี POST / PATCH / DELETE

### Response

```json
{
  "@odata.context": "$metadata#ClearingItems",
  "value": [
    {
      "ItemUuid": "fa163e19-5f2e-1fe1-adfe-fadf1490c4b9",
      "PaymentDocumentNo": "1000002301",
      "CompanyCode": "2000",
      "CustomerCode": "1000000014",
      "JournalEntryDate": "2026-09-22",
      "PostingDate": "2026-09-22",
      "JournalEntryType": "DS",
      "InvoiceAccountingDocument": "6000000021",
      "InvoiceAccountingDocYear": "2026",
      "InvoiceRefKey3": "60000000210090000021",
      "PaymentAccountingDocument": "3500000006",
      "PaymentAccountingDocYear": "2026",
      "PaymentRefKey3": "35000000060090000021",
      "PaymentCurrency": "THB",
      "AdvancePayment": "X"
    }
  ]
}
```

| Field | ชนิด | BOT เอาไปใช้ |
|---|---|---|
| `ItemUuid` | Guid | key ของแถว ไม่ต้องใช้ทำอะไร |
| `PaymentDocumentNo` | string(10) | เลขใบฝั่งต้นทาง ไว้ไล่เรื่องย้อนกลับ ไม่ต้องกรอกที่ไหน |
| `CompanyCode` | string(4) | ช่อง **Company Code** ใน popup Clear Open Items |
| `CustomerCode` | string(10) | ช่อง **Customer** ใน popup |
| `JournalEntryDate` | Edm.Date | ช่อง **Journal Entry Date** |
| `PostingDate` | Edm.Date | ช่อง **Posting Date** |
| `JournalEntryType` | string(2) | ช่อง **Journal Entry Type** (คงที่ `DS`) |
| `InvoiceAccountingDocument` | string(10) | เลขเอกสาร invoice ที่ต้องเลือก clear ในคอลัมน์ **Journal Entry** |
| `InvoiceAccountingDocYear` | string(4) | ปีบัญชีของ invoice · ใช้คู่กับเลขเอกสารตอนเลือกในจอ · อ่านจากเอกสาร FI จริง ไม่ได้คำนวณจากวันที่ |
| `InvoiceRefKey3` | string(20) | Reference Key 3 ของ invoice = `InvoiceAccountingDocument` + billing document · ว่างถ้า item ไม่มี billing document (เพิ่ม 2026-11-17 `5f41076`) |
| `PaymentAccountingDocument` | string(10) | เลขเอกสาร JE ที่ SAP post ไว้ · เลือกบรรทัดนี้ในจอ และ **ส่งกลับมาใน API #3** |
| `PaymentAccountingDocYear` | string(4) | ปีบัญชีของเอกสาร JE · ใช้คู่กับเลขเอกสารเสมอ และ **ส่งกลับมาใน API #3** |
| `PaymentRefKey3` | string(20) | Reference Key 3 ของบรรทัดลูกหนี้ของ item นี้ในเอกสาร JE = `PaymentAccountingDocument` + billing document · ว่างถ้า item ไม่มี billing document (เพิ่ม 2026-11-17 `5f41076`) |
| `PaymentCurrency` | string(5) | สกุลเงินของใบ (เพิ่ม 2026-10-12 `99272be`) · คงไว้แม้ `AdvancePayment` ไม่ใช่จำนวนเงินแล้ว |
| `AdvancePayment` | string(1) | **flag `X` / ว่าง** ว่า BOT ต้องจัดการเงินรับล่วงหน้าด้วยหรือไม่ · ดูกติกาด้านล่าง · **⚠️ เปลี่ยนจาก Edm.Decimal (จำนวนเงิน) 2026-11-17 `5f41076` — breaking change ทีม BOT ยืนยันว่าไม่ใช้ยอดเงินแล้ว** |

### กติกาของ view

- **1 แถว = 1 item** ของ payment · payment ที่มีหลาย invoice จะมีหลายแถว **กลุ่มเดียวกันคือ `PaymentAccountingDocument` เดียวกัน**
- แสดงเฉพาะใบที่ **post JE แล้ว** และ **ยังไม่มีเลข clearing** และ **ไม่ได้ถูก reject** (status ≠ `R`)
  — ปกติใบที่ post แล้ว Reject ไม่ได้อยู่แล้ว ข้อนี้กันเผื่อข้อมูลถูกแก้จากภายนอก (เจอจริงตอนทดสอบ 2026-09-25 · แก้ใน `ed4cd9d`)
- **item ที่ `PartialAmount = X` (รับชำระบางส่วน) ไม่อยู่ในคิว** — รอใบสุดท้ายของ invoice เดียวกัน แล้วเอกสารของใบเหล่านี้มากับใบสุดท้ายผ่าน `_PartialPayments` (เพิ่ม 2026-10-22 `3b7ee6c`)
- **`AdvancePayment = X`** (2026-11-17 `5f41076` · ปรับ 2026-11-25 `ba87471`) เมื่อ**ยอดรวม `AmountInTransactionCurrency` ของบรรทัด Special G/L Z ที่ยังไม่ clear** (D · Z · `ClearingJournalEntry` ว่าง) ของลูกค้า + company code เดียวกัน **= 0** (`ZI_ZARE002_SPECIAL_GL_OPEN-OpenAmount`) **และ**เข้าข้อใดข้อหนึ่ง:
  1. ใบนี้มี advance payment **ติดลบ** (ดึงเงินล่วงหน้าเก่ามาหัก) — บวกหรือศูนย์ไม่นับ
  2. item นี้ partial ว่าง **และ** ลูกค้าเดียวกัน (company code เดียวกัน) มี payment อื่นอย่างน้อย 1 ใบที่ post JE แล้ว ไม่ใช่ Reject มี advance ติดลบ และมี item partial = X (`ZI_ZARE002_ADVANCE_USED`)
  - ยอดรวม ≠ 0 → ว่าง ค้างไว้จนยอดลงตัวในการรับชำระครั้งถัดไป · ไม่มีบรรทัด Z ค้างเลย → ว่าง
  - ยอดรวมบวกทุกบรรทัดโดยไม่แยกสกุลเงิน (ผู้ใช้ยืนยัน: ลูกค้า 1 รายใช้สกุลเดียว)
  - เดิม (ก่อน `ba87471`) ข้อ 1 ได้ X ทันที และข้อ 2 แค่ "มีบรรทัด Z ค้าง" ไม่ดูยอด
- **Ref Key 3** ทั้ง 3 field (`InvoiceRefKey3` `PaymentRefKey3` `PartialRefKey3`) CDS ต่อค่าเอง ไม่ได้อ่านจากเอกสาร — ได้ค่าแม้การเขียน Ref3 ลงเอกสารตอน Submit จะไม่ผ่าน
- ใบที่ clear เสร็จและส่งผลกลับทาง API #3 แล้ว จะหายจาก view นี้เอง ไม่ต้องมีใครมาลบคิว
- ใบที่ BOT clear ไม่สำเร็จจะยังอยู่ในคิว คืนถัดไปจะถูกดึงไปทำใหม่โดยอัตโนมัติ
- **เลขเอกสารบัญชีต้องใช้คู่กับปีบัญชีเสมอ** เลขเดียวกันเกิดซ้ำได้ในคนละปี

### Query ที่ใช้ได้ (OData V4 มาตรฐาน)

```
?$filter=PostingDate ge 2026-09-01
?$filter=PostingDate ge 2026-09-01 and PostingDate le 2026-09-30
?$filter=CompanyCode eq '2000'
?$orderby=PaymentAccountingDocument&$top=100
?$count=true
```

ไม่ส่ง query parameter เลย = ได้ทุกแถวที่ยังค้าง (ภายใต้ข้อจำกัดเรื่อง paging ข้างล่าง)

### 3 เรื่องที่ต้องระวังตอนเขียนฝั่ง BOT

**1. แถวที่ได้คือ item ไม่ใช่ใบ**
payment ที่มี 3 invoice จะได้ 3 แถวที่มี `PaymentAccountingDocument` เดียวกัน
BOT ต้อง group ตาม `PaymentAccountingDocument` แล้วทำ clearing ทีละกลุ่ม
ค่า `CompanyCode` `CustomerCode` `JournalEntryDate` `PostingDate` `JournalEntryType` ของแถวในกลุ่มเดียวกันจะเท่ากันเสมอ

**2. มี server-side paging**
ถ้าผลลัพธ์ยาวเกิน page size ของ server จะได้มาแค่หน้าแรก พร้อม `"@odata.nextLink"` ต่อท้าย response
**ถ้าอ่านแค่ `value` แล้วจบ จะได้ข้อมูลไม่ครบโดยไม่มีอะไรฟ้อง** ต้องวนตาม `nextLink` จนกว่าจะไม่มี
ทดสอบให้เห็นได้ด้วย `?$top=1` แล้วดูว่ามี `nextLink` โผล่หรือไม่

**3. ลำดับไม่การันตีถ้าไม่สั่ง**
ไม่ใส่ `$orderby` จะได้ลำดับตามที่ฐานข้อมูลคืนมา ไม่ใช่ลำดับที่คาดเดาได้

### รูปแบบที่แนะนำให้ BOT ใช้

```
GET .../ClearingItems?$count=true&$orderby=PaymentAccountingDocument
```

`$count=true` จะได้ `"@odata.count"` กลับมาด้วย เอาไว้เทียบว่าดึงครบหรือยัง
แล้ววนตาม `@odata.nextLink` จนหมด

### เอกสารรับชำระบางส่วนก่อนหน้า — `_PartialPayments` / `PartialPayments` (เพิ่ม 2026-10-22 `3b7ee6c` · OQ-49)

invoice ที่ลูกค้าแบ่งจ่ายหลายครั้ง: ใบ partial (X) ไม่เข้าคิว · ใบสุดท้ายเข้าคิวพร้อมรายการเอกสารรับชำระบางส่วนก่อนหน้า
**BOT ต้องเลือกเอกสารเหล่านี้ clear เพิ่มในเอกสาร clearing เดียวกับใบสุดท้าย** แล้วส่งผลกลับทาง API #3 ด้วยเลข JE ของใบสุดท้ายตามเดิม
SAP จะปิดใบ partial ทุกใบให้เอง (status C · เลข clearing เดียวกัน · SFDC Completed) — BOT ไม่ต้องส่งผลของใบ partial

```
GET .../ClearingItems?$expand=_PartialPayments&$orderby=PaymentAccountingDocument
GET .../PartialPayments?$filter=PaymentAccountingDocument eq '3500000120'
```

```json
{
  "ItemUuid": "…",
  "PaymentAccountingDocument": "3500000120",
  "InvoiceAccountingDocument": "6000000040",
  "…": "…",
  "_PartialPayments": [
    {
      "ItemUuid": "…",
      "PartialAccountingDocument": "3500000097",
      "PartialAccountingDocYear": "2026",
      "PartialAccountingDocItem": "002",
      "PaymentDocumentNo": "1000001300",
      "PartialRefKey3": "3500000097O600000134",
      "CompanyCode": "2000",
      "PaymentAccountingDocument": "3500000120",
      "PaymentAccountingDocYear": "2026",
      "BillingDocument": "O600000134",
      "CustomerCode": "1000000003",
      "PartialPaymentCurrency": "THB",
      "PartialPaymentAmount": -100.00
    }
  ]
}
```

| Field | BOT เอาไปใช้ |
|---|---|
| `PartialAccountingDocument` + `PartialAccountingDocYear` | เอกสารรับชำระบางส่วนที่ต้อง**เลือก clear เพิ่ม**ในคอลัมน์ Journal Entry · ใช้คู่กับปีเสมอ |
| `PartialAccountingDocItem` | บรรทัดลูกหนี้ในเอกสารนั้น |
| `PartialRefKey3` | Reference Key 3 = `PartialAccountingDocument` + billing document (เพิ่ม 2026-11-17 `5f41076`) |
| `PaymentAccountingDocument` / `Year` | JE ของใบสุดท้าย — กลุ่มเดียวกับ `ClearingItems` |
| `BillingDocument` | billing document ที่ใช้จับคู่ (10 ตัวท้ายของ Reference Key 3 ของเอกสาร partial) |
| `CustomerCode` | ลูกค้าของเอกสาร partial (ควรเท่ากับของใบสุดท้าย) |
| `PartialPaymentAmount` + `Currency` | ยอดลูกหนี้ของเอกสาร partial **ติดลบ** (เครดิต) ไว้เทียบยอด |

กติกา:
- มีเฉพาะ item ของใบสุดท้าย คือ partial ว่าง และ `InvoiceAmount ≠ AmountPaid` · item ปกติได้ `_PartialPayments` ว่าง
- เฉพาะบรรทัดลูกหนี้ (D) ใน company code เดียวกัน ที่ **10 ตัวท้ายของ Reference Key 3** = billing document (เดิมใช้ Reference1 เลิกแล้ว 2026-11-19) · **ยังไม่ถูก clear** · ไม่ใช่เอกสารกลับรายการหรือถูกกลับรายการ
- เอกสาร partial ที่ไม่มี Reference Key 3 (post ก่อน 8M หรือเขียน Ref3 ไม่ผ่านแล้วยังไม่ได้แก้มือ) จะไม่โผล่ — ต้อง clear เอง หรือแก้ Ref3 ในระบบก่อน (ผู้ใช้ยอมรับ)

---

## API #3 — Clearing result (BOT → ABAP)

BOT ส่งผลการ clear กลับมา **ทีละใบ** ผ่าน `POST /sap/bc/http/sap/ZARI003_CLEARING`

> **ย้ายไป package `ZARI003` แล้ว (2026-09-28)** — URL เดิม `ZARE002_CLEARING` ถูกลบแล้ว BOT ต้องเปลี่ยนมาใช้ URL นี้
> class `ZCL_ZARI003_CLEARING_HTTP` / `ZCL_ZARI003_CLEARING_RESULT` · message `ZARI003` 005–009 (เดิม `ZARE002` 120–124) · logic และ request/response เหมือนเดิมทุกอย่าง

### Endpoint

```
POST https://my442178-api.s4hana.cloud.sap/sap/bc/http/sap/ZARI003_CLEARING
Content-Type: application/json
```

- Communication Arrangement **`ZCA_CLEARING_RESULT`** (scenario `ZCS_CLEARING_RESULT`) × `SBPA_DEV` — แยกจาก API #4 แต่ใช้ communication user ตัวเดียวกัน
- Authentication: **Basic** ด้วย communication user ของ BOT
- ไม่ต้องใช้ CSRF token
- `GET` ที่ URL เดียวกันคืนตัวอย่าง request/response ให้ดูโครงสร้าง

### Request

```json
{
  "RequestId": "20260924_143000",
  "CompanyCode": "2000",
  "PaymentDocumentNo": "1000002301",
  "PaymentAccountingDocument": "3500000006",
  "PaymentAccountingDocYear": "2026",
  "ClearingDocument": "3000000012",
  "ClearingDocumentYear": "2026",
  "ClearingStatus": "S",
  "ClearingMessage": ""
}
```

| Field | บังคับ | รายละเอียด |
|---|---|---|
| `RequestId` | | รูปแบบ `YYYYMMDD_hhmmss` · ยังไม่ได้ใช้ทำอะไร เก็บไว้รอ log table ที่จะบันทึกทุกครั้งที่ BOT ยิงเข้ามา |
| `CompanyCode` | ✔ | ค่าที่ได้จาก API #4 |
| `PaymentDocumentNo` | | ค่าที่ได้จาก API #4 · ใช้ไล่เรื่องเท่านั้น ไม่ได้ใช้ค้นหา |
| `PaymentAccountingDocument` | ✔ | ค่าที่ได้จาก API #4 · **SAP ใช้ค้นหาใบจากตัวนี้คู่กับ CompanyCode และปี** |
| `PaymentAccountingDocYear` | ✔ | ค่าที่ได้จาก API #4 |
| `ClearingDocument` | ✔ เมื่อ `S` | เลขเอกสาร clearing ที่ BOT เพิ่งสร้าง |
| `ClearingDocumentYear` | ✔ เมื่อ `S` | ปีบัญชีของเอกสาร clearing |
| `ClearingStatus` | ✔ | `S` = clear สำเร็จ · `E` = ไม่สำเร็จ · ค่าอื่นได้ 400 |
| `ClearingMessage` | | เหตุผลเมื่อ `ClearingStatus = E` |

**ทุกค่าเป็น string** รวมถึงปี — ส่ง `"2026"` ไม่ใช่ `2026`

### Response 200

```json
{
  "SapStatus": "C",
  "SapMessage": "Payment 1000002301 cleared by document 3000000012",
  "SalesforceStatus": "E",
  "SalesforceMessage": "Salesforce rejected the update: NOT_FOUND ..."
}
```

| Field | ความหมาย |
|---|---|
| `SapStatus` | `C` = SAP บันทึกผล clearing เรียบร้อย · `E` = ไม่ผ่าน ดูเหตุผลที่ `SapMessage` |
| `SapMessage` | ข้อความพร้อมแสดง |
| `SalesforceStatus` | ผลของขั้นถัดไปที่ **ZARI003** ทำ · `S` สำเร็จ · `E` ไม่สำเร็จ · ว่าง = ไม่ได้ยิง |
| `SalesforceMessage` | ข้อความจาก Salesforce เมื่อ `SalesforceStatus = E` |

**`SalesforceStatus = E` ไม่ใช่ปัญหาของ BOT** — งานบัญชีเสร็จแล้วจริง ฝั่ง SAP จัดการส่งซ้ำเอง
ไม่ต้องยิง API #3 ใหม่

### Response 400

โครงเดียวกัน `SapStatus` เป็น `E` และ `SapMessage` บอกว่าอะไรขาด

```json
{ "SapStatus": "E",
  "SapMessage": "Clearing result rejected: PaymentAccountingDocYear is required",
  "SalesforceStatus": "", "SalesforceMessage": "" }
```

ในกรณีนี้ **ไม่มีอะไรถูกบันทึกในฝั่ง SAP**

### กติกาที่ระบบบังคับ

1. **ส่งทีละใบ** ไม่รับเป็น array
2. **ใบที่ clear ไม่สำเร็จให้ส่ง `ClearingStatus = E` มาเสมอ** พร้อมเหตุผลใน `ClearingMessage` —
   SAP เก็บข้อความไว้และ **ใบยังอยู่ในคิวของ API #4 ให้ดึงไปทำใหม่คืนถัดไป** ถ้าไม่ส่งมาเลยจะไม่มีใครรู้ว่าเกิดอะไรขึ้น
3. **ส่งซ้ำเลขเดิมได้** ถ้าไม่แน่ใจว่าครั้งก่อนถึงไหม — ได้ `SapStatus C` และไม่ทำอะไรซ้ำ
4. **ส่งเลข clearing ใหม่ทับใบที่มีเลขอยู่แล้วไม่ได้** จะได้ `SapStatus E` และของเดิมไม่ถูกแตะ
5. ใบที่หาไม่เจอจาก 3 field ที่ใช้ค้นหา ได้ `SapStatus E`
6. ใบที่ส่งผลสำเร็จแล้วจะ **หายจาก API #4** ทันที
7. **API #3 ไม่เช็ค status `R`** — ตัดสินใจแล้ว 2026-09-27 ว่าไม่ต้องมี message `125`
   เพราะ API #4 กรองใบ R ออกตั้งแต่ต้น BOT จึงไม่ได้ใบ R ไปทำ clearing

### ตัวอย่างเคส clear ไม่สำเร็จ

```json
{
  "RequestId": "20260924_143500",
  "CompanyCode": "2000",
  "PaymentDocumentNo": "1000002301",
  "PaymentAccountingDocument": "3500000006",
  "PaymentAccountingDocYear": "2026",
  "ClearingDocument": "",
  "ClearingDocumentYear": "",
  "ClearingStatus": "E",
  "ClearingMessage": "Open item not found for customer 1000000014"
}
```

---

## Rejected items — SBPA query ใบที่ถูก Reject (OData V4 Web API · ZARI003)

SBPA ได้ `reject_batch_id` จาก `ZCL_ZARI003_REJECT_BATCH` แล้วยิงเข้ามาดึงรายการของรอบนั้นไปสรุปส่ง email ให้ user (Phase 8F · 2026-09-30)

### Endpoint

```
GET https://my442178-api.s4hana.cloud.sap/sap/opu/odata4/sap/zapi_zari003_o4/srvd_a2x/sap/zapi_zari003/0001/RejectedItems?$filter=RejectBatchId eq '20260930_143000'
```

- Communication Arrangement **`ZCA_REJECT_ITEM`** (scenario `ZCS_REJECT_ITEM`) × `SBPA_DEV` — inbound user ตัวเดียวกับ BOT
- Authentication: **Basic** · อ่านอย่างเดียว
- object: `ZI_ZARI003_REJECT_ITEM` → `ZAPI_ZARI003` (entity set `RejectedItems`) → `ZAPI_ZARI003_O4`

### กติกา

- **1 แถว = 1 item** · field ของ header ซ้ำทุก item ของใบเดียวกัน · group ตาม `PaymentDocumentNo`
- มีเฉพาะใบ `Status = R` ที่มี `RejectBatchId` (ใบที่ Reject ก่อนมีฟีเจอร์นี้ไม่มีเลข จึงไม่โผล่)
- **ต้องใส่ `$filter=RejectBatchId eq '…'` เสมอ** — ไม่บังคับที่ระบบ ถ้าไม่ใส่จะได้ใบ Reject ทุกรอบ (ผู้ใช้เลือก 2026-09-30)
- ผู้ใช้ 2 คนกด Reject ในวินาทีเดียวกันได้ batch id เดียวกัน → query เดียวได้ใบของทั้งคู่ (OQ-43)
- มี server-side paging เหมือน `ClearingItems` — ต้องวนตาม `@odata.nextLink`

### Field

| ส่วน | Element |
|---|---|
| key | `ItemUuid` |
| filter | `RejectBatchId` |
| header | `SalesforceId` `PaymentDocumentNo` `NumberOfItemsInPayment` `CompanyCode` `PostingDate` `GlAccount` `PaymentMethod` `ChequeNo` `IssueDate` `DueOn` `ChequeBankBranch` `PaymentCurrency` `RoundingDiff` `AdvancePayment` `Fees` `PaymentAmount` `Status` |
| item | `SalesforceItemId` `CustomerCode` `BillingNoteNo` `AccountingDocument` `BillingDocument` `InvoicePostingDate` `Currency` `InvoiceAmount` `AmountPaid` `PartialAmount` `SaleSubmitDate` `RejectReason` |

`PaymentCurrency` / `Currency` ไม่อยู่ใน list ที่ขอ แต่ CDS บังคับเพราะ field จำนวนเงินต้องอ้างสกุลเงิน · ไม่ส่ง `RejectMessage` / `StatusText` (ผู้ใช้ตัดสิน)

