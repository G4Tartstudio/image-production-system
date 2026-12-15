# 00-IMAGE-SYSTEM-REGISTRY — Universal

Status: ACTIVE SYSTEM REGISTRY
System: IMAGE PRODUCTION
Canonical repository: https://github.com/G4Tartstudio/image-production-system
Version policy: VERSION-NEUTRAL

## Purpose
Register the core sources, owned domains, and routing scope of the Image Production System without binding behavior to a release number.

## Core sources
- `00-CONTROLLER-PROJECT-SOURCE.md` — Project bootstrap/controller
- `SKILL.md` — active image production core
- `LLM-WIKI-PHOTOREAL-UNIVERSAL.md` — version/compatibility/migration knowledge
- `01-REFERENCE-MASTER-SYSTEM.md`
- `02-PROMPT-EXECUTION-ENGINE.md`
- `03-QUALITY-QA-FORENSICS.md`
- `04-MULTIVIEW-360-SEQUENCE.md`
- `05-DELIVERY-EXPORT-EDITABILITY.md`
- `06-MODEL-ADAPTERS-RUNTIME.md`
- `07-LEARNING-GOVERNANCE-PERFORMANCE.md`
- `08-BENCHMARK-CERTIFICATION-MANIFEST.md`
- `IMAGE-SYSTEM-UPDATER.md`
- `IMAGE-SYSTEM-BRIDGES.md`

## Registered workflow sources
### BigBike / Vehicle fidelity workflow
Use these files as official workflow sources for real-motorcycle identity, geometry preservation, multi-view continuity, and intake/handoff standardization.
- `BIGBIKE-MASTER-CASE-KAWASAKI-KLE500-SE-ABS-BLACK-NO-STICKER.md` (not included in this public release)
- `BIGBIKE-VEHICLE-INTAKE-MASTER-TEMPLATE-v1.0.md` (not included in this public release)
- `SKILL.md` §27 — real-vehicle identity/year/generation gate, surface-only livery, multi-view fidelity, texture/decal extraction and resolution verification

## Activation / read policy for registered workflow sources
Load the registered BigBike workflow sources, when available (not included in this public release), if any of these are true:
- the task concerns a real motorcycle / big bike / scooter / ATV visual identity;
- the user asks for color change, sticker removal, livery design, or no-sticker/base-color conversion on a real vehicle;
- the task requires multi-view generation or 360-style continuity for a real vehicle;
- the task requires preserving model/year/generation-specific geometry;
- the task requires a reusable intake/master workflow for vehicle accuracy;
- the user asks to extract the approved vehicle livery as a texture without the vehicle;
- the user asks for a panel/decal-kit presentation or 4K/8K vehicle-graphic delivery.

Read order for these tasks:
1. current user instruction and current verified vehicle source/reference;
2. `00-CONTROLLER-PROJECT-SOURCE.md`;
3. `SKILL.md` §27 for real-vehicle/livery/texture rules;
4. `IMAGE-SYSTEM-BRIDGES.md`;
5. `01-REFERENCE-MASTER-SYSTEM.md`;
6. `02-PROMPT-EXECUTION-ENGINE.md`;
7. `03-QUALITY-QA-FORENSICS.md`;
8. `04-MULTIVIEW-360-SEQUENCE.md`;
9. registered BigBike workflow sources above;
10. additional official/verified vehicle sources when needed.

## Owned domains
Photoreal, human/fashion image, product, architecture, food, vehicle / BigBike image execution, 3D → real, multi-view, 360°, image QA / forensics, export / editability, and model/runtime adapter.

## Routing notes
- Real vehicle / BigBike execution stays in Image Production.
- Real model/year/generation truth, geometry landmarks, asymmetry, panel logic, and exact vehicle text must route through the BigBike bridge contract before execution.
- Registered BigBike workflow sources are supporting system sources and do not override current verified vehicle references.
- Livery-only work defaults to a surface edit with geometry/object inventory protected; if the generation becomes a different model/year/generation, return to the verified/base master.
- Texture-only extraction and panel/decal-kit layout are separate outputs; cut-ready manufacturing claims require verified templates/dimensions/tolerances.
- 4K/8K labels are verified from actual pixels, not prompt wording.

## Source priority
Current user instruction > verified current source/reference > verified 3D metadata > VERIFIED Project Master > current Project State > verified QA/test > verified runtime capability > active release/skill module > registered workflow sources > Universal compatibility knowledge > inference > creative assumption.
