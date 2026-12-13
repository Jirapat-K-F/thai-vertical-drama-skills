# thai-vertical-drama-skills

Claude skills สำหรับทำละครสั้นแนวตั้งไทยด้วย AI (Claude เขียนเรื่องและพรอมต์ → Google Flow สร้างภาพและคลิป → CapCut ตัดต่อ → Facebook Reels)

## Skills

| Skill | ใช้ทำอะไร |
| --- | --- |
| [thai-vertical-drama-director](skills/thai-vertical-drama-director/SKILL.md) | ตั้งค่าซีรีส์ เขียนบท ทำพรอมต์ทีละช็อต แบ่งชุดตามเครดิต ซ่อมคลิป ตัดต่อ และชุดโพสต์ |

## วิธีใช้
1. ติดตั้ง skill ใน Claude (บันทึก `SKILL.md`) หรืออัปโหลดโฟลเดอร์ skill เข้า Project
2. พิมพ์ "เริ่มเรื่องใหม่" พร้อมไอเดีย หรือกรอก [แบบฟอร์ม](skills/thai-vertical-drama-director/templates/intake.md)
3. ทำตาม: สร้างตัวละครใน Flow → พิมพ์ "ต่อ" เพื่อได้ตอนถัดไป → "ต่อชุดถัดไป" หลังทดสอบแต่ละชุด
4. หลังโพสต์ แปะยอดวิว คอมเมนต์ แชร์ กลับมาให้วิเคราะห์

## โครงสร้าง
```
skills/thai-vertical-drama-director/
  SKILL.md                      กฎหลักและ 5 โหมด (ใช้งานได้ครบในไฟล์เดียว)
  templates/intake.md           แบบฟอร์มเริ่มเรื่อง
  references/flow-production.md โมเดล เครดิต ขั้นตอนในหน้า Flow อาการเสีย
  references/genre-courtroom-th.md กติกาศาลไทยและข้อกฎหมาย
  references/publish-pack.md    จังหวะการลง ป้าย AI การหารายได้ safe zone
  references/sources.md         ที่มาและสิ่งที่ปรับ
```
