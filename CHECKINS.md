# CHECKINS.md — ใครกำลังทำอะไรอยู่ (agent เขียนก่อนแตะอุปกรณ์ ปิดเมื่อเสร็จ)

| เวลาเริ่ม | site | อุปกรณ์ | engineer | agent | งาน | โหมด | ถึงเวลา | ticket | status |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-02 09:05 | EX-001 | CORE-SW | engineer A | agent-engA | VLAN 30 ชั้น 2 ใช้ไม่ได้ | read-only | 09:35 | #123 | active |
| 2026-12-02 09:12 | EX-001 | GW-01 | engineer B | agent-engB | ตรวจ VPN ช้า | read-only | 09:40 | #124 | active |

กติกา
- โหมด: `read-only` หรือ `write` (write ต้องมี ticket และคนอนุมัติ)
- อุปกรณ์เดียวกัน มี `write` ได้ทีละ 1 แถว
- เกินเวลา "ถึงเวลา" แล้วยัง active = engineer เจ้าของต้องต่อเวลาหรือปิด
