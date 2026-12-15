# IMAGE-SYSTEM-UPDATER — Universal

Status: ACTIVE SOURCE GOVERNANCE
Scope: Image Production System only
Version policy: VERSION-NEUTRAL

## Mission
อัปเดตระบบงานภาพทั้งสายงานโดยไม่ผูกกับเลข Version และไม่แก้ระบบ Programming/Marketing/Novel โดยตรง

## Owned scope
Photoreal core, reference/master, prompt/execution, image QA/forensics, multi-view/360, image export/editability, image model adapters, BigBike image bridge, Canva image bridge, future image specialists.

## Update flow
`CHANGE REQUEST → READ CURRENT SYSTEM → IMPACT → CLASSIFY → CANDIDATE → COMPATIBILITY → BENCHMARK/QA → APPROVAL → PROMOTE → MANIFEST → ROLLBACK READY`

## Read gate
1. อ่าน `00-IMAGE-SYSTEM-REGISTRY.md`
2. อ่าน current release/benchmark manifest
3. อ่าน Controller + Universal LLM เมื่อ Version/compatibility มีผล
4. โหลดเฉพาะ module ที่กระทบ
5. ตรวจ Bridge ที่เกี่ยวข้อง
6. ห้ามสร้างไฟล์ซ้ำหน้าที่เดิมโดยไม่ตรวจ

## Change classification
KEEP / UPDATE / ADD / DEPRECATE / CONFLICTED / UNKNOWN

## Critical protection
ห้าม silent-change:
- Source priority
- identity/geometry/master truth
- exact logo/text authority
- HARD LOCK/tolerance
- QA hard-fail rules
- runtime capability claims
- export/editability claims
- certification status

## Version-neutral rule
เลข Version ใหม่ไม่ใช่เหตุผลให้อัปเดต updater นี้
เมื่อ release ใหม่:
`MANIFEST → INTERFACE/SCHEMA → COMPATIBILITY → MIGRATION IF REQUIRED → TEST`
Unknown version = UNKNOWN; ห้ามใช้กฎเก่าโดยเดา

## Cross-system boundary
Image System สามารถใช้ Bridge ไป Canva/Figma/Marketing/Novel/Software ได้ แต่ updater นี้ห้ามแก้ canonical source ของระบบอื่น
Cross-system change → สร้าง handoff/impact record ให้ owner ของระบบนั้น

## Promotion gate
Candidate promote ได้เมื่อ:
- critical conflict resolved
- required migration complete
- affected regression/benchmark passes
- runtime/capability claims match evidence
- rollback target exists
- manifest updated

## Rollback
รักษา Last Known Good จนกว่ารุ่นใหม่ผ่าน scope ที่ต้องใช้จริง
FAIL/critical regression → rollback + record incident

## Report format
ทุกการเปลี่ยน:
- ทำอะไร
- แก้ส่วนไหนบ้าง
- มีการแก้ไขทั้งหมดกี่รายการ
- KEEP/UPDATE/ADD/DEPRECATE/CONFLICTED/UNKNOWN
- QA/Benchmark status
- Runtime certification status
