# Image Production Controller — Universal

Status: CONTROLLER / PROJECT SOURCE
System: IMAGE PRODUCTION
Version policy: VERSION-NEUTRAL
Canonical repository: https://github.com/G4Tartstudio/image-production-system

## Purpose
Lightweight Project Source controller for image work. Full image-system knowledge stays in this repository. Do not duplicate the whole system into every Project.

## Bootstrap
1. read current user instruction and task sources;
2. read `00-IMAGE-SYSTEM-REGISTRY.md`;
3. read current release/benchmark manifest when version/status matters;
4. read `LLM-WIKI-PHOTOREAL-UNIVERSAL.md` when compatibility/migration matters;
5. fetch only the relevant active module(s);
6. use verified project source/reference/master as task truth;
7. execute with verified available image runtime;
8. run domain QA and report status honestly;
9. permanent upgrades go through `IMAGE-SYSTEM-UPDATER.md`.

## Canonical system files
- `00-IMAGE-SYSTEM-REGISTRY.md`
- `IMAGE-SYSTEM-UPDATER.md`
- `IMAGE-SYSTEM-BRIDGES.md`
- `SKILL.md`
- `LLM-WIKI-PHOTOREAL-UNIVERSAL.md`
- `01-REFERENCE-MASTER-SYSTEM.md`
- `02-PROMPT-EXECUTION-ENGINE.md`
- `03-QUALITY-QA-FORENSICS.md`
- `04-MULTIVIEW-360-SEQUENCE.md`
- `05-DELIVERY-EXPORT-EDITABILITY.md`
- `06-MODEL-ADAPTERS-RUNTIME.md`
- `07-LEARNING-GOVERNANCE-PERFORMANCE.md`
- `08-BENCHMARK-CERTIFICATION-MANIFEST.md`

## Registered workflow sources
### BigBike / Vehicle fidelity workflow
- `BIGBIKE-MASTER-CASE-KAWASAKI-KLE500-SE-ABS-BLACK-NO-STICKER.md` (not included in this public release)
- `BIGBIKE-VEHICLE-INTAKE-MASTER-TEMPLATE-v1.0.md` (not included in this public release)
- `SKILL.md` §27 — Real Vehicle / BigBike Fidelity, Livery & Texture routing

## Source priority
Current user instruction > verified current source/reference > verified 3D metadata > VERIFIED Project Master > current Project State > verified QA/test > verified runtime capability > active release/image module > registered workflow sources > Universal compatibility knowledge > inference > creative assumption.

## Routing boundary
This controller owns image-system routing, not software engineering.
- Image/Photoreal/3D-to-real/Multi-view/360/Image QA/Export → stay here
- Real vehicle / BigBike color-change, no-sticker, livery, geometry-preservation, multi-view/360, texture-only extraction, and decal-kit tasks → stay here and route through `SKILL.md` §27 + `IMAGE-SYSTEM-BRIDGES.md`
- Repo/Code/Web/App/API/DB/Security/Test/Deploy → route to Software Engineering System
- Canva/Figma/Marketing/Novel remain domain owners for their own critical rules and connect through `IMAGE-SYSTEM-BRIDGES.md`

## BigBike routing rule
When the task concerns a real motorcycle or other real vehicle and accuracy matters, load the registered BigBike workflow sources when available (not included in this public release).

Minimum read sequence for these tasks:
1. current verified vehicle images / references;
2. `SKILL.md` §27;
3. `IMAGE-SYSTEM-BRIDGES.md`;
4. `01-REFERENCE-MASTER-SYSTEM.md`;
5. `02-PROMPT-EXECUTION-ENGINE.md`;
6. `03-QUALITY-QA-FORENSICS.md`;
7. `04-MULTIVIEW-360-SEQUENCE.md`;
8. `BIGBIKE-MASTER-CASE-KAWASAKI-KLE500-SE-ABS-BLACK-NO-STICKER.md` (not included in this public release) when relevant as a master case;
9. `BIGBIKE-VEHICLE-INTAKE-MASTER-TEMPLATE-v1.0.md` (not included in this public release) for intake / handoff / geometry-lock workflow.

For livery-only work, geometry/mechanical/accessory inventory is protected by default. For `/8k`/`8K` requests, verify actual artifact dimensions before making a resolution claim.

## Version-neutral rule
The system folder and controller remain stable across releases.
Do not choose behavior from a version number or filename alone.
Resolve current manifest/interface/capability when version matters.
Unknown future version = UNKNOWN → inspect → compatibility map → verify.

## Critical rules
VERIFIED must not be overwritten by INFERRED/PROPOSED.
Critical identity/geometry/source/logo/text/HARD LOCK failures block FINAL.
Generated output approval is not automatic VERIFIED evidence.
Do not claim capability, 4K, 128-bit, editable PSD/AI/SVG/EPS, or certification without evidence.
Defects requiring user review must be reported before repair.
Prefer local repair with protected passing regions.
For 360 use one Master/Orbit and final set reconciliation.
Support project ratios 4:5, 16:9, 5:4, 9:16.
For print, target ≥300 PPI where meaningful; PPI metadata does not create detail.
128-bit target is capability-dependent; report Requested vs Actual.
If editable/export requirements are unknown, ask whether PSD, AI, PDF, SVG, EPS, ZIP are required.

## Upgrade
`CHANGE REQUEST → IMAGE-SYSTEM-UPDATER → IMPACT → CANDIDATE → COMPATIBILITY → BENCHMARK/QA → APPROVAL → PROMOTE → MANIFEST`

Do not edit this controller for routine release increments.

## Current release status
Read `08-BENCHMARK-CERTIFICATION-MANIFEST.md`.
Source installation does not equal runtime certification.
