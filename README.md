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

## 1. คำสั่งที่มี / Commands

คำสั่งเหล่านี้เป็น "คำสั่งภาษาพูด" ที่ AI เข้าใจเมื่อโหลดระบบนี้แล้ว ไม่ใช่ slash command ที่ลงทะเบียนในแอป พิมพ์พร้อมแนบรูปได้เลย

| คำสั่ง | ใช้ทำอะไร | ตัวอย่าง |
|---|---|---|
| `/edit-photo <คำสั่ง>` | แก้รูปที่แนบโดยคงฉากเดิม: ลบคน, เก็บคนที่ระบุ, ปรับรูปร่าง, แก้เฉพาะจุด | `/edit-photo ลบคนด้านหลังออก เก็บผู้หญิงถือดอกไม้ไว้` |
| `/render` | แปลงภาพอ้างอิงสถาปัตยกรรม (สเก็ตช์/โมเดล) เป็นภาพสมจริง โดยล็อกรูปทรงอาคารและมุมกล้อง | `/render บ้านไม้ แสงเย็น สวนรอบบ้าน` |
| `/resize` | ขยายรูปสำหรับงานพิมพ์ คงหน้าตา/รายละเอียด ปรับความคมอย่างระวัง ส่งออก PNG/TIFF | `/resize 20x16 นิ้ว 300 PPI TIFF` |
| `/8k`, `4K`, `8K` | ขอความละเอียดเป้าหมาย (ระบบจะตรวจขนาดพิกเซลจริงก่อนอ้างว่าได้ 4K/8K) | `ขอไฟล์ 8K` |

คำสั่งโต้ตอบระหว่างทำงาน (ภาษาไทย):

| คำสั่ง | ความหมาย |
|---|---|
| `แก้ไข` | ขอแก้ภาพ ระบบจะถาม "ต้องการแก้จุดไหน" พร้อมตัวเลือก |
| `พร้อม` / `ยังไม่พร้อม` | ตอบคำถาม "พร้อมสร้างภาพหรือยัง" — `พร้อม` = สร้างได้, `ยังไม่พร้อม` = กลับไปถามต่อ |
| `ยืนยัน` | ยอมรับผลลัพธ์ของรอบแก้ไขนั้น |
| `ผ่าน` | ยอมรับผลลัพธ์ / อนุมัติข้อเสนออัปเกรดระบบที่เสนอมา |

พิมพ์ภาษาธรรมดาก็ได้ ระบบจะจัดเส้นทางงานให้เอง เช่น สร้างภาพ, แก้ภาพ, ลบพื้นหลัง/ทำ PNG โปร่งใส, เปลี่ยนสีเฉพาะจุด, ภาพหลายมุม/360°, 3D → ภาพจริง, ภาพอาหาร/เมนู, ยานพาหนะจริง/ลายรถ, แยกองค์ประกอบสำหรับ Canva, ส่งออก AI/PSD/PDF/SVG

## 2. ติดตั้งและใช้งาน / Install & use

ทุกแพลตฟอร์มใช้ไฟล์ชุดเดียวกัน จุดเริ่มคือ `SKILL.md`

### Claude Code

macOS / Linux:

```bash
git clone https://github.com/G4Tartstudio/image-production-system ~/.claude/skills/image-production-system
```

Windows (PowerShell):

```powershell
git clone https://github.com/G4Tartstudio/image-production-system "$env:USERPROFILE\.claude\skills\image-production-system"
```

ใช้งาน: เปิด Claude Code ใหม่ แล้วพิมพ์งานภาพตามปกติ หรือเรียกตรง ๆ ว่า "ใช้ skill image-production-system"

### Claude.ai (เว็บ/แอป)

- **Projects:** สร้าง Project → อัปโหลดไฟล์ `.md` ทั้งหมดเป็น Project knowledge → ใส่ Project instructions: `อ่าน SKILL.md ก่อนเริ่มงานภาพทุกครั้ง`
- **Skills (ถ้าบัญชีเปิดใช้):** ดาวน์โหลด ZIP จาก GitHub (Code → Download ZIP) → Settings → Capabilities → Skills → อัปโหลด

### OpenAI Codex (CLI / IDE)

macOS / Linux:

```bash
git clone https://github.com/G4Tartstudio/image-production-system ~/.codex/skills/image-production-system
```

Windows (PowerShell):

```powershell
git clone https://github.com/G4Tartstudio/image-production-system "$env:USERPROFILE\.codex\skills\image-production-system"
```

ใช้งาน: รีสตาร์ท Codex → พิมพ์ `/skills` เพื่อดูว่าโหลดแล้ว → เรียกด้วย `$image-production-system` ตามด้วยงาน

### ChatGPT (GPT)

- **Projects:** สร้าง Project → Add files → อัปโหลดไฟล์ `.md` ทั้งหมด → ใส่ Instructions: `อ่าน SKILL.md ก่อนเริ่มงานภาพทุกครั้ง`
- **Custom GPT:** Explore GPTs → Create → Configure → Knowledge → อัปโหลดไฟล์ `.md` ทั้งหมด → Instructions ใส่ข้อความเดียวกัน → เปิด Image Generation

### Gemini

Gemini CLI:

```bash
gemini skills install https://github.com/G4Tartstudio/image-production-system
```

หรือติดตั้งเอง:

```bash
git clone https://github.com/G4Tartstudio/image-production-system ~/.gemini/skills/image-production-system
```

ตรวจว่าโหลดแล้ว: พิมพ์ `/skills list` ในเซสชัน (หรือ `gemini skills list`) ถ้ายังไม่เห็นให้รีสตาร์ท Gemini CLI

Gemini (เว็บ/แอป): สร้าง Gem → อัปโหลดไฟล์ `.md` เป็น Knowledge → Instructions: `อ่าน SKILL.md ก่อนเริ่มงานภาพทุกครั้ง`

### อัปเดตเป็นเวอร์ชันล่าสุด

ติดตั้งด้วย `git clone` → เข้าโฟลเดอร์ที่ติดตั้งแล้วรัน:

```bash
git pull
```

ติดตั้งแบบอัปโหลดไฟล์ → อัปโหลดไฟล์ชุดใหม่แทนชุดเดิม

> หมายเหตุ: รายละเอียดเมนูและ path ของแต่ละแพลตฟอร์มอาจเปลี่ยนตามเวอร์ชันแอป ถ้าไม่ตรงให้ดูเอกสารทางการของแพลตฟอร์มนั้น

## หมายเหตุ / Notes

- กฎที่มีสถานะ `CANDIDATE` หรือ `NOT TESTED` ยังไม่ผ่านการรับรอง ใช้ด้วยวิจารณญาณ
- ไฟล์เคสเฉพาะ (BigBike) ที่บางไฟล์อ้างถึงไม่ได้รวมอยู่ในฉบับสาธารณะนี้

## License

[MIT](LICENSE)
