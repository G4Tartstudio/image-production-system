# Reference & Master System v2.0

## Reference role and evidence
Assign every source per field:
PRIMARY / SUPPORTING / DESIGN_ONLY / DETAIL_ONLY / CONFLICTED / UNUSABLE.

Score: sharpness, source resolution, subject coverage, view usefulness, perspective reliability, identity, geometry, material, color, exact text/logo, landmarks, hidden-side evidence.

Use field-level conflict resolution. Never merge contradictory references by averaging if the field is critical.

## Progressive evidence window
REFERENCE INDEX → TASK REQUIRED FIELDS → SHORTLIST → STANDARD EVIDENCE → HIGH-RES/ROI IF NEEDED → CONFLICT EXPANSION.

Critical decisions must not rely on thumbnails if evidence resolution is insufficient.
Distinguish NOT RETRIEVED from RETRIEVED_NOT_OBSERVED.

## Perspective normalization
Estimate which geometry statements are perspective-safe. A view can be high confidence for text but low confidence for proportion. Mark reliability per field and view.

## Generated-reference trust
AI-generated or approved prior output may be continuity evidence, but approval is not verification. Promotion to Master requires a governed evidence decision.

## Versioned reference sets
CURRENT / LEGACY / DEPRECATED / UNKNOWN / CONFLICTED.
Active Set flow:
INGEST → CLUSTER → DEDUP → SCORE → RANK → ACTIVE SET → TASK USE → ARCHIVE.

## Hierarchical Master Graph
Project
└─ Subject
   ├─ Identity
   ├─ Geometry
   ├─ Material
   ├─ Wardrobe/Accessory when relevant
   ├─ Brand/Text/Livery when relevant
   ├─ Scene/Environment
   ├─ Camera/Lighting
   ├─ Orbit/Hidden-Side
   └─ Output

## Field contract
Recommended field structure:
value
status
confidence
source_ids
provenance
version
lock
tolerance
last_verified
notes

Statuses: VERIFIED / INFERRED / PROPOSED / CONFLICTED / UNKNOWN / DEPRECATED.
Locks: HARD_LOCK / SOFT_LOCK / CONTROLLED_VARIATION / FREE.

## State overlay
Do not mutate base master for temporary state:
weather, dirt, damage, pose, articulation, lights on/off, wetness, temporary sticker, prop, wardrobe state, scene occupancy, etc.
Use versioned overlay with cause/event, persistence, reversibility, and dependencies.

## Active master resolution
A project may contain CURRENT / ALTERNATE / LEGACY versions. Resolve by task scope and authority, never by “latest filename” alone.

## Master mutation
Critical change requires:
before/after
reason
source
impact graph
approval if required
new version
dependent QA
rollback point

## Dependency update planner
When a field changes, invalidate only affected:
reference analysis, prompt core, outputs, QA baselines, delivery derivatives, caches.

## Output-to-master promotion
Approved output may become a continuity anchor, not automatically VERIFIED source truth. Store its origin and generation status.

## Output impact trace
Every output binds to master version and affected dependencies:
AFFECTED / UNAFFECTED / NEED_REVIEW / STALE.

## Registry health
Audit:
duplicate masters
orphan fields
stale current state
conflicts
missing provenance
deprecated leakage
active scope conflicts
missing owner/version.

Archive critical history; do not destructively delete evidence required for rollback.


## Geometry Interview Master Pattern — Kiosk / Booth / Folding Shop (CANDIDATE)
Scope: CATEGORY = ARCHITECTURAL_KIOSK / BOOTH / FOLDING_SHOP.

When physical proportions, openings, folding panels, counters, vents, doors, or multi-view consistency are critical, establish geometry before generation. Do not promote project-specific dimensions into global defaults.

Recommended field order:
OVERALL ENVELOPE → DATUM/LEVELS → COUNTER → CLEAR OPENING → FRAME → HINGE/AWNING → SIGN/MENU → FIXED PANELS → VENT/LOUVER → LOGO/BRAND → DOOR/ACCESS → MATERIAL/LIGHT → CAMERA/VIEWS.

Rules:
- every user-confirmed critical field becomes HARD_LOCK unless explicitly marked otherwise;
- distinguish CLEAR OPENING from OUTER/FRAME SIZE and record both;
- store hinge axis, panel size, thickness, opening angle, support hardware, edge clearance, door swing and threshold as geometry/articulation fields;
- when left/right are declared symmetric, create one Side Master plus a MIRROR contract instead of two independently inferred sides;
- approved generated outputs are continuity anchors only; project source/user-confirmed dimensions remain authority;
- a PASS view becomes a protected master dependency for later views; later shots may change camera, not base geometry.

Dimension consistency check:
Every dimension chain that should close must be arithmetically reconciled before generation, e.g. LEFT MODULES + CLEAR OPENING + RIGHT MODULES = OVERALL WIDTH. Any mismatch is CONFLICTED and blocks downstream generation until resolved.


## Start-Mode Master Intake & Ordered Master Summary (CANDIDATE)
At the beginning of a new image task, bind the task to one intake mode before master construction:
- MODE_1_EDIT_FROM_EXAMPLE
- MODE_2_CREATE_NEW_FROM_DATA
- MODE_3_USER_DEFINED_WORKFLOW

A supplied prompt, image, file, or prior render is evidence to classify; it does not bypass source/master resolution.

Mode rules:
- MODE_1: identify PRIMARY working example, PASS/protected regions, MUST PRESERVE, editable deltas, and forbidden changes before editing;
- MODE_2: derive a subject-specific missing-field/question plan from the supplied data, then progressively lock critical master fields;
- MODE_3: store the user's workflow as a TASK-LOCAL overlay; it may change question order/cadence or approval format but must not silently override verified project truth.

During an active interview, each confirmed answer updates the field contract and dependency graph. Re-open the 1/2/3 gate only for a new task, changed subject/master, or explicit restart.

### Pre-generation Master Summary
Before prompt approval, compile an ordered summary from the active master. Include only relevant fields, but preserve this hierarchy where applicable:
GOAL/MODE → SOURCE/MASTER → IDENTITY/SUBJECT → OVERALL DIMENSIONS → DATUM/LEVELS → OPENINGS/FRAME → ARTICULATION/MECHANICS → BRAND/TEXT → MATERIAL/COLOR → CAMERA/VIEW → LIGHT/SCENE → OUTPUT → HARD_LOCKS → OPEN NONCRITICAL ITEMS.

Status:
- MASTER_DATA_READY when all critical blockers are resolved;
- MASTER_DATA_REVIEW_REQUIRED when a nonblocking uncertainty should be disclosed;
- MASTER_DATA_BLOCKED when any critical conflict/unknown remains.

The Production Prompt must be compiled from this summary. Prompt wording may vary by adapter; locked master truth may not.
