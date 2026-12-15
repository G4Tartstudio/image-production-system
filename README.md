# Image Production System — Universal

ระบบ skill สำหรับ AI (Claude / Codex / LLM อื่น) ใช้วางแผน สร้าง ตรวจ และส่งมอบงานภาพ photoreal
ครอบคลุม reference/master, prompt engineering, QA/forensics, multi-view/360°, image-to-video, export และการเรียนรู้จากงานที่ผ่าน

A skill system that guides an AI assistant through planning, generating, checking and delivering photoreal image work.

## โครงสร้าง / Structure

| ไฟล์ | หน้าที่ |
|---|---|
| `SKILL.md` | จุดเริ่ม: กฎหลักและ routing ทั้งระบบ (โหลดไฟล์นี้ก่อน) |
| `00-CONTROLLER-PROJECT-SOURCE.md` | ตัวควบคุมลำดับการโหลดไฟล์ |
| `00-IMAGE-SYSTEM-REGISTRY.md` | ทะเบียนโมดูลและขอบเขตงาน |
| `01-REFERENCE-MASTER-SYSTEM.md` | ระบบภาพอ้างอิงและ master |
| `02-PROMPT-EXECUTION-ENGINE.md` | การเขียน prompt และการสั่งงาน |
| `03-QUALITY-QA-FORENSICS.md` | ตรวจคุณภาพและหาจุดผิด |
| `04-MULTIVIEW-360-SEQUENCE.md` | หลายมุมมอง / 360° / ภาพต่อเนื่อง |
| `05-DELIVERY-EXPORT-EDITABILITY.md` | ส่งมอบ export และไฟล์แก้ไขได้ |
| `06-MODEL-ADAPTERS-RUNTIME.md` | ปรับให้เข้ากับแต่ละโมเดล/runtime |
| `07-LEARNING-GOVERNANCE-PERFORMANCE.md` | การเรียนรู้และกำกับการอัปเดต |
| `08-BENCHMARK-CERTIFICATION-MANIFEST.md` | benchmark และสถานะการรับรอง |
| `IMAGE-SYSTEM-BRIDGES.md` | สะพานเชื่อมกับระบบอื่น |
| `IMAGE-SYSTEM-UPDATER.md` | ขั้นตอนอัปเดตระบบอย่างปลอดภัย |
| `LLM-WIKI-PHOTOREAL-UNIVERSAL.md` | คลังความรู้ photoreal |
| `แหล่งข้อมูล/` | ตัวควบคุมฉบับ v2.0 universal (อ้างอิง) |

## วิธีใช้ / How to use

**Claude Code** — คัดลอกทั้งโฟลเดอร์ไปไว้เป็น skill:

```bash
git clone https://github.com/G4Tartstudio/image-production-system ~/.claude/skills/image-production-system
```

**Claude.ai Projects / ChatGPT / LLM อื่น** — อัปโหลดไฟล์ `.md` ทั้งหมดเป็น project knowledge แล้วสั่งให้อ่าน `SKILL.md` ก่อนเริ่มงาน

## หมายเหตุ / Notes

- กฎที่มีสถานะ `CANDIDATE` หรือ `NOT TESTED` ยังไม่ผ่านการรับรอง ใช้ด้วยวิจารณญาณ
- ไฟล์เคสเฉพาะ (BigBike) ที่บางไฟล์อ้างถึงไม่ได้รวมอยู่ในฉบับสาธารณะนี้

## License

[MIT](LICENSE)
