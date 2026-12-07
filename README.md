<div align="center">

# 📊 CPF Daily Report · LINE LIFF Share

**หน้าเว็บกลางสำหรับแชร์การ์ดรายงานปริมาณการผลิตประจำวัน (Flex Message) ไปยังแชท/กลุ่ม LINE อื่นๆ**  
รองรับทั้ง **LINE มือถือ (iOS / Android)** และ **LINE PC / Web Browser**

![LINE LIFF](https://img.shields.io/badge/LINE-LIFF%20v2-0E6B47?style=for-the-badge&logo=line&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-1A2420?style=for-the-badge&logo=github&logoColor=white)
![Zero Backend](https://img.shields.io/badge/Architecture-Static%20HTML-C5A059?style=for-the-badge)

</div>

---

## ✨ ความสามารถหลัก

- **แชร์การ์ด Flex Message ทั้งใบ** — ใช้ `liff.shareTargetPicker()` ส่งการ์ดรายงานสวยๆ พร้อมปุ่มเปิดดูใน OneDrive ไปยังแชทหรือกลุ่ม LINE อื่นได้ทันที
- **รองรับทั้งมือถือและคอมพิวเตอร์** — แก้ข้อจำกัดของ `line.me/R/share` ที่ใช้งานไม่ได้บน LINE PC
- **ระบบ Fallback คัดลอกลิงก์** — มีปุ่มคัดลอกลิงก์ OneDrive สำรองในกรณีที่อุปกรณ์ไม่รองรับ Target Picker
- **Stateless & ปลอดภัย** — ไม่มีฐานข้อมูล ไม่เก็บไฟล์หรือ Token ใดๆ ไว้ใน Repository

---

## 🔄 หลักการทำงาน (Architecture)

```mermaid
flowchart LR
    A["CPF Report Dashboard"] -->|"ส่งรายงาน + Flex Card"| B["LINE Group (ต้นทาง)"]
    B -->|"กดปุ่ม แชร์ต่อให้แชทอื่น"| C["GitHub Pages (LIFF Share)"]
    C -->|"liff.shareTargetPicker()"| D["เลือกแชท / กลุ่มปลายทาง"]
    D -->|"ส่งการ์ด Flex + ลิงก์ OneDrive"| E["แชท / กลุ่ม LINE อื่นๆ"]
```

---

## 🚀 การใช้งานผ่าน URL Parameters

หน้าเว็บ `index.html` รับพารามิเตอร์ผ่าน Query String โดยอัตโนมัติ (ไม่ต้องแก้ไขไฟล์ซ้ำเมื่อเปลี่ยน `LIFF ID`):

```text
https://liff.line.me/<LIFF_ID>?liffId=<LIFF_ID>&title=<ชื่อรายงาน>&file=<ชื่อไฟล์.xlsx>&url=<ลิงก์ OneDrive>
```

| Parameter | คำอธิบาย |
|---|---|
| `liffId` | รหัส LIFF ID จาก LINE Developers Console |
| `title` | ชื่อหัวข้อรายงานที่จะแสดงบนการ์ด Flex |
| `file` | ชื่อไฟล์ Excel 7 ชีต (เช่น `ปริมาณผลิต 03.12.2026.xlsx`) |
| `url` | ลิงก์ OneDrive สำหรับปุ่ม **เปิดดูใน OneDrive** |

---

## 🛠️ การตั้งค่า (ทำครั้งเดียว)

1. เปิด **GitHub Pages** ที่ `Settings → Pages → Branch: main / (root)`
2. สร้าง **LIFF App** ใน [LINE Developers Console](https://developers.line.biz/console/) (Channel ประเภท **LINE Login** สถานะ **Published**)
   - **Endpoint URL:** `https://bbrpbbonus.github.io/cpf-report-share/`
   - **Scopes:** `openid`, `profile`
   - **Share target picker:** `On` ✅
3. นำ **`LIFF ID`** ไปใส่ใน Google Apps Script Relay แล้ว Deploy เวอร์ชันใหม่

---

<div align="center">
  <sub>Built with CPF Minimal Design System (<code>#0E6B47</code> · <code>#EAF3EF</code> · <code>#C5A059</code>)</sub>
</div>
