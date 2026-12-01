# multi-ai-agent-guideline

แนวทางให้ engineer หลายคนกับ AI agent หลายตัวทำงานบน network เดียวกันโดยไม่ชนกัน
A starter set of files so several engineers and AI agents can work on one network without colliding.

ประกอบการบรรยาย "Engineer หลายคน กับ AI Agent หลายตัว" · ไซต์ตัวอย่าง EX-001 เป็นข้อมูลสมมติทั้งหมด

## Agent Work Loop (9 ขั้น)
0 เปิดงาน → 1 โหลดกติกา → 2 อ่านบริบท → 3 check-in → 4 เข้าอุปกรณ์ทางเดียว → 5 อ่านอย่างเดียว + เก็บหลักฐาน → 6 เสนอแผน → คนอนุมัติ → 7 ลงมือ → 8 check-out + handoff

ดูภาพรวม: `workflow.html`

## ไฟล์
| ไฟล์ | หน้าที่ |
|---|---|
| `AGENTS.md` | กติกาที่ agent โหลดทุก session |
| `prompt-start.md` | prompt ที่ engineer วางให้ agent ตอนเปิดงาน |
| `sites/EX-001.md` | site card: ข้อมูลไซต์ที่ agent ต้องอ่านก่อนเริ่ม |
| `CHECKINS.md` | ใครกำลังทำอะไรกับอุปกรณ์ไหน |
| `runs/<date>-<site>.md` | บันทึกแต่ละรอบ แยก "ตรวจแล้ว / สันนิษฐาน" |
| `HANDOFF.md` | ส่งต่องานระหว่างกะ / agent |

## หมายเหตุ
- เป็นข้อเสนอเริ่มต้น ยังไม่ได้ทดสอบกับทุกเครื่องมือ · ตัวเลข 30 วัน / 20 คำสั่ง / 3 ครั้ง ให้ทีมปรับเอง
- ชื่อเครื่องมือ (NetBox, Oxidized, TACACS+/RADIUS, password manager) เป็นตัวอย่าง ไม่ผูกยี่ห้อ
- ไฟล์เป็นภาษาไทย
