# Room — Changelog

ประวัติงานที่ทำเสร็จ

---

## 2026-12-18

- [x] **หมุดตรงหลังบ้าน** - ถอด `pinned` / `pinOrder` ที่ฝังใน `src\data\ea.ts` `tools.ts` + schema · หลังบ้านปักว่าง = ไม่ปัก (a2a5a7c)

## 2026-12-17

- [x] **ลิงก์ XM วิ่งผ่าน /go** - ลิงก์ affiliate XM ชี้ route `/go/` นับคลิก · ถอด noreferrer (1d8bd97)
- [x] **ปุ่ม VPS หน้า gdBasket** - ผ่าน `trder.click/room-vps` นับคลิก (4f4e5ba)

## 2026-12-14

- [x] **หน้า gdBasket v4.13** - เวอร์ชันการ์ด + จุดรุ่นล่าสุด + แถว releases + changelog v4.13 (v4.11 ไป `/d/gdbasket-v411`) (9f9cf15)

## 2026-11-24

- [x] **หน้า gdBasket v4.11 + Rolling Capital** - ท่อน Rolling Capital + ผลลัพธ์ + แถว KPI + การ์ดความเสี่ยง + ขั้นติดตั้ง · changelog v4.11 (d18235b)

## 2026-11-19 (gdBasket)

- [x] **ปุ่มโหลด MT5** - hero + แถวไฟล์ + ขั้นติดตั้งข้อ 2 ผ่าน `/d/gdbasket-mt5` (1fe4f9d)
- [x] **หน้า Rolling Simulator** - สร้างใหม่ตามกฎ sim.js ปัจจุบัน (3120717)

## 2026-11-19

- [x] **ถอดหมวด Signal** - หน้าแรกเหลือ 3 หมวด บทเรียน / EA / เครื่องมือ (งาน signal พับไว้)

## 2026-10-27

- [x] **กล่อง Trading Journal หน้า gdBasket ไม่รวมพอร์ตที่หยุดดำเนินงาน** - ตัดทุกรอบของบัญชีที่ `accounts.retired = true` (LX) ก่อนคำนวณ ไม่มีปุ่ม LX · ดึงรอบทีละ 1000 แถวจนครบ (เดิมค้างที่ 1000 เพราะเพดาน Supabase)
- [x] **ถอด Copy trade** - การ์ด Copy ทั้งโซนบนและโซนติดตั้ง + Risk Warning ของ Copytrade ทั้ง 2 ที่ · การ์ด VPS เต็มแถว · การ์ดเล็กเหลือ XM + VPS
- [x] **V-Lane → Market Temp** - จุดเด่น / เครื่องยนต์ AGILE / ขั้นเช็กตลาด · ตัดตัวเลขความร้อน (0.60 / 1.10–1.20 / 1.20) ออกจากหน้า
- [x] **การ์ด Myfxbook: เครื่องหมาย Gain** - ค่าติดลบไม่ขึ้น "+-" แล้ว · บวกเขียว ลบแดง


## 2026-10-25

- [x] **Myfxbook เหลือพอร์ต XS ใบเดียว** - ถอดการ์ด gdBasket LX ออกจากหน้า gdBasket ทั้ง fallback ตอน build และตอน client ดึง API (กรองเฉพาะ XS) · API ฝั่ง mainweb ไม่แตะ

## 2026-07-31

- [x] **การ์ดโบรก / VPS / Copytrade หน้า gdBasket** - ยกการ์ด affiliate XM เป็นชุด 3 ใบ IB/VPS/Copy โซนบน (IB แดง เต็มกว้าง + VPS ทอง/Copy เขียว คู่ล่าง สูงเท่ากัน + แถบคำเตือน copytrade เต็มกว้างใต้คู่), และชุด minimal 3 การ์ดเดียวกันซ้ำโซนล่างท้าย install + คำเตือน copytrade — สีต่อการ์ดผูก hue variable, ปุ่ม CTA แยกสี (IB "เปิดบัญชี XM ได้ที่นี่"), มือถือ stack, build ผ่าน

## 2026-07-28

- [x] **เขียนหน้า gdBasket ใหม่ตามผลิตภัณฑ์ปัจจุบัน** - เหลือ VELOCE เครื่องยนต์เดียว, อธิบาย Adaptive Grid Behavior / Market Temperature / PPTS, เครื่องยนต์ 2 บ้าน, Capital/Rolling Capital, ผลทดสอบ และความเสี่ยงก่อนใช้ครบ
- [x] **ปรับจุดสมัคร XM และสถิติเต็ม** - เพิ่มแถบรหัสผู้แนะนำ `KWASATI` แบบเต็มแนวกว้างพร้อมปุ่มคัดลอกที่ตรวจผลสำเร็จจริง, คงปุ่มและ popup สถิติเต็ม 7 กลุ่มเดิม
- [x] **รักษาระบบสดเดิม** - Trading Journal, Myfxbook, ดาวน์โหลด, affiliate links, sidebar และ modal เดิมยังทำงาน พร้อมตรวจ desktop/mobile และ build ผ่าน

## 2026-07-10

- [x] **หน้า gdBasket รื้อใหญ่ 3 ก้อน** - copy ทั้งหน้าเป็นภาษาผู้ใช้ตามเด็ค (tagline "Adaptive Buy Grid Behavior EA" / ชื่อฟีเจอร์ทับศัพท์ / ไม่มี logic ภายในหลุด) + Engine Profile กลับมา 3 การ์ด (SPORT+ พร้อมใช้·แนะนำ / STRADA+·CORSA เร็วๆ นี้) + ตารางผลสอบใหม่แยกกำไร-ชนเพดาน 6 แถว + PPTS legacy/pyramid + Myfxbook label ไทย + ตัดบล็อก Languages
- [x] **Releases สไตล์ GitHub** - แถบข้างเป็น widget รุ่นล่าสุด (+2 releases →) + `/gdbasket-changelog.html` เขียนใหม่เป็น github-releases-style 3 รุ่น publish (v2.00/v1.37/v1.18) standalone ไม่พึ่ง data script
- [x] **มือถือ 375px** - ตารางเลื่อนในกรอบ ไม่มีส่วนล้นขอบทั้ง 2 หน้า

## 2026-07-09

- [x] **หน้า gdBasket เหลือโหมด SPORT+ เดียว** - ตามตัวแจก v2.00 rebuild (STRADA+/CORSA ยังจูนไม่ถึงเป้า ถอดออกจากตัวแจก) — การ์ดโหมด/ตารางผล/ขั้นติดตั้งเล่าเฉพาะ SPORT+ + note จุดเดียวว่าอีก 2 โหมดเปิดรุ่นถัดไปเมื่อจูนถึงเป้า + entry ประวัติเวอร์ชันใหม่

## 2026-07-08

- [x] **หน้า gdBasket โฉม v2.00** - ป้ายเวอร์ชันใหม่ + การ์ด 3 โหมด STRADA+/SPORT+/CORSA (คำเตือนความแรง x5) + ตารางผลสอบย้อนหลัง 3 ปีครึ่ง + การ์ด "มีอะไรใหม่ใน v2.00" + note ใต้ปุ่มโหลด (lock XM)
- [x] **หน้าประวัติเวอร์ชัน** - `/gdbasket-changelog.html` timeline ทุกรุ่นถึง v2.00 (ลิงก์จากการ์ด changelog + releases)
- [x] **Myfxbook 2 พอร์ต + Journal แยกพอร์ต** - การ์ดพอร์ต 2 (gdbasket lx) ขึ้นอัตโนมัติเมื่อ myfxbook ปล่อยบัญชี + การ์ด Journal กดสลับดูรวม/ต่อพอร์ตได้

## 2026-07-02

- [x] **หน้า gdBasket อัปเกรด** - ภาพ chart จริงหัวหน้า + เนื้อหาครบ (วิธีติดตั้ง + สถิติ STRADA/SPORT + คำแนะนำหาร 3) + **Trading Journal 3 จุด** (คลิกดูประวัติเทรดจริง) + **การ์ด Myfxbook** โชว์ Gain/Drawdown/Balance สด
- [x] **โลโก้ + favicon** - โลโก้ gdBasket พื้นโปร่งใส + favicon กลม + thumbnail สำหรับแชร์ facebook
- [x] **XM affiliate** - ลิงก์ผู้แนะนำหน้า gdBasket + footer ทุกหน้า (โทนเพื่อนบอกเพื่อน + disclaimer กันข้อหาแนะนำการลงทุน)
- [x] **SEO เปิดเต็ม** - robots + sitemap ให้ google + AI ทุกเจ้าเข้าเก็บข้อมูลได้
- [x] **ลบคอร์สทดสอบ** - เหลือ EA อย่างเดียว (คง structure เผื่อลงคอร์สจริงอนาคต)

---

## 2026-07-01

- [x] **รวมศูนย์ Room** - room เป็นที่เดียวจบ รวมคอร์ส + EA, มี navbar เต็มเหมือนเว็บหลัก (เนียนเป็นเว็บเดียว ไม่ใช่คนละโลก)
- [x] **gdBasket หน้าใหม่** - หน้า EA สไตล์ github repo (สารบัญไฟล์ + README + releases) กดโหลดฟรี
- [x] **ปักหมุด** - โชว์คอร์ส/EA ที่ปักหมุดจากหลังบ้านขึ้นบนสุดอัตโนมัติ
- [x] **เอา xCS ออก** - เลิกใช้แล้ว ลบทิ้ง
