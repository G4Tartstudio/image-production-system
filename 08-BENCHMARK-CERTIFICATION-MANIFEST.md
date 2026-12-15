# Benchmark, Certification & Release Manifest v2.0

## Release
skill: photoreal-master
release: 2.0.2
status: CANDIDATE
spec_status: SPEC LOCK
implementation_status: IMPLEMENTED SOURCE PACKAGE
benchmark_status: NOT TESTED
certification: NOT TESTED
source_date: 2026-09-22

## Baseline provenance
Built as an upgrade from verified Photoreal Production Master v1 source architecture:
SOURCE → VERIFY → TASK CONTRACT → MASTER → PROMPT → EXECUTE → QA → RECOVER → FINAL → LEARN.
The v2 package incorporates the approved upgrade specification across 14 design areas and 141 cumulative upgrade decisions from the project design session.

Important: source implementation is not equivalent to runtime installation or certification. Promotion requires benchmark/runtime evidence.

## Benchmark architecture
Families:
BASELINE
EDGE
ADVERSARIAL
REGRESSION
GOLDEN.

Stratify by:
intent
subject/domain
reference quality
risk
single/multi-view
edit vs generation
logo/text
human anatomy
3D
delivery
platform/model.

Adversarial examples:
reference contamination
conflicting exact text
wrong model/lookalike geometry
low-res logo
hidden-side ambiguity
local repair causing global drift
stale cache/master
adapter capability mismatch
multi-view cumulative drift
export degradation.

## Critical rubric
Hard fail first:
wrong identity/model
wrong locked geometry
wrong authoritative logo/text
critical source hierarchy breach
unauthorized master mutation
critical missing subject/element
severe anatomy
critical delivery corruption.

Only after hard gates pass compute noncritical quality score.

## Multi-evaluator
Independent evaluation when certification risk warrants it.
States:
AGREE_PASS
AGREE_FAIL
DISAGREE
INSUFFICIENT_EVIDENCE.
Critical disagreement requires adjudication/human review.

## Repeated-run statistics
Risk-adaptive repeats.
Track:
first-pass success
repaired success
critical fail
typical/best/worst
variance
latency
cost
confidence.

Any observed zero-tolerance critical defect blocks certification of that tested scope until resolved/retested.

## Paired baseline/candidate
Freeze task/reference/master/acceptance and compare v1 vs v2 or current vs candidate.
Critical regression vetoes promotion even if average aesthetic score improves.

## Holdout
Separate development/regression/validation/holdout.
Prevent special-case prompt hardcoding and semantic duplicate contamination.
Production incidents become regression tests after confirmation.

## Platform-scoped certification
Certification binds:
core release
adapter
platform
model/version
workflow
input/reference profile
output profile.

ChatGPT/OpenAI certification does not transfer to Gemini/Nano Banana and vice versa.

## Freshness
States:
CURRENT / WATCH / STALE / INVALIDATED.
Revalidate after model/adapter/runtime change, critical incident, or age/risk trigger.
Maintain a sentinel critical set.

## Certification levels
NOT TESTED
EXPERIMENTAL
VALIDATED
LIMITED CERTIFICATION
CERTIFIED FOR SCOPE
PRODUCTION CERTIFIED
STALE
INVALIDATED.

Claim enforcement must block documentation/routing from saying FULLY VERIFIED above evidence.

## Evidence dossier
For each certification:
cert_id
scope
release/fingerprint
benchmark cases
results/statistics
critical failures
holdout status
evaluator evidence
limitations
waivers
runtime config
date/freshness
sign-off
ledger history.

## Production smoke suite
Minimum recommended v2 smoke:
1 simple photoreal create
2 strict-reference product identity
3 exact text/logo
4 human face/hand/anatomy
5 local ROI repair with protected region
6 3D-to-real geometry preservation
7 8+ view consistency
8 360 loop closure
9 ratio derivatives 4:5/16:9/5:4/9:16
10 export integrity and requested editable format handoff
11 ChatGPT/OpenAI adapter
12 Gemini/Nano Banana adapter when runtime is available
13 stale cache/master invalidation
14 defect report → user decision → repair → regression QA
15 performance comparison against baseline.

## Promotion gate
CANDIDATE → static validation → conflict check → benchmark → canary/runtime → governance audit → certification for scope → ACTIVE.

Rollback target must remain available until the new release is proven in intended runtime.

## Native Illustrator Editable Delivery Benchmark
Scope is separate from flat-image export. Current certification remains NOT TESTED for full native Illustrator production until the actual detailed test artifact is returned/reinspected and all critical checks pass.

### Benchmark profile AI-NATIVE-01
Input:
approved visual/layout master
editable delivery request
required live text
required vector icon/HUD/shape
required editable FX
defined artboard/geometry.

Required output evidence:
native Illustrator-produced `.AI`
preview export
layer manifest or inspected Layer panel
font resolution evidence
Appearance evidence
QA report
reopen/returned-artifact verification when feasible.

Critical checks:
1 native AI provenance — no renamed PDF masquerading as native;
2 semantic top-level Layers/Sub-layers;
3 required text remains LIVE_TEXT;
4 font family/style resolution is visible/recorded;
5 editable gradient typography renders correctly after save;
6 required icons/HUD/shapes remain vector and sharp at 400%;
7 required FX exists as native Appearance/Live Effect when requested;
8 FX can be hidden independently without destroying base objects;
9 geometry/artboard/bounds remain aligned to master;
10 no missing critical links/fonts;
11 save/reopen/return does not flatten or corrupt editable structure;
12 package contains only current required master/assets/manifests/previews.

### Hard failures for AI-NATIVE-01
non-native artifact falsely claimed as native AI
single flattened page presented as FULL_EDITABLE
required live text rasterized/outlined without approval
required vector elements rasterized/materially degraded
required native FX missing/flattened without disclosed fallback
gradient text materially wrong after save
geometry drift beyond task tolerance
critical missing link/font
artifact cannot be reopened/edited as claimed.

### Development regression set
Add:
AI-R01 PDF rename/native provenance
AI-R02 SVG layer equivalence failure
AI-R03 SVG effect loss
AI-R04 live text gradient appearance mismatch
AI-R05 raster FX substituted for native FX
AI-R06 vector sharpness/editability
AI-R07 geometry import/save drift
AI-R08 font substitution
AI-R09 missing links
AI-R10 script-success/artifact-failure discrepancy.

### Promotion requirement for this scope
AI-NATIVE-01 must pass static source validation, runtime/local Illustrator test, returned artifact inspection, and regression QA before this scope may claim VALIDATED or higher.
Until then:
source_status = CANDIDATE
native_ai_benchmark = PARTIAL / NOT FULLY TESTED
native_ai_certification = NOT TESTED.


## Candidate Update Ledger — 2026-09-08
Change scope: preservation-first editing, selective recolor, transparent alpha extraction, strict portrait enhancement, large-format print preparation, and Canva color-editable asset handoff.
Source implementation status: IMPLEMENTED IN CANDIDATE SOURCE MODULES.
Benchmark status for this scope: NOT FULLY TESTED.
Certification for this scope: NOT TESTED.
Global release status remains CANDIDATE; this update does not promote certification.

### Benchmark profile EDIT-PRESERVE-01
Inputs:
- authoritative source image;
- one bounded requested change;
- explicit protected regions/colors;
- before/after artifact.

Critical checks:
1 requested target changed;
2 protected geometry/crop/object inventory unchanged within tolerance;
3 non-target colors preserved;
4 highlights/shadows/material cues preserved for recolor;
5 no old-color fringe or new contamination;
6 no unrequested redesign/regeneration presented as exact edit.

### Benchmark profile ALPHA-CLEAN-01
Critical checks:
actual transparent alpha
foreground completeness
clean fine/hard/soft edges
no color matte/fringe
no baked checkerboard/black/white background
ALPHA_POLICY respected for glow/shadow
reopen/export integrity.

### Benchmark profile PORTRAIT-STRICT-01
Critical checks:
identity landmarks
head/face proportions
expression/hairline/ears
uniform geometry
sash/epaulettes
medals/ribbons/badges/insignia inventory
no synthetic authoritative-detail claim
source-vs-output comparison.

### Benchmark profile PRINT-WIDE-01
Required evidence:
source pixel dimensions
intended physical dimensions
target aspect ratio
effective PPI calculation
chosen density rationale/printer requirement when available
scaling/rebuild policy
vector/live text-logo plan when required
actual exported artifact inspection.

Hard failures:
PPI metadata substituted for real pixel/detail evidence
protected content stretched to target ratio
synthetic/upscaled detail mislabeled native
wrong physical/aspect contract
PRINT_READY claimed without artifact preflight.

### Development regression additions
EDIT-R01..R05
ALPHA-R01..R05
PORTRAIT-R01..R03
PRINT-R01..R05
CANVA-R22.

### Promotion requirement
This scope may move above NOT TESTED only after static source validation, matched before/after edit tests, real alpha export inspection, portrait source-fidelity tests, large-format pixel/PPI preflight tests, Canva handoff QA, and regression reruns. Any critical preservation drift vetoes promotion.

## Candidate Update Ledger — 2026-09-22 — Real Vehicle / BigBike Fidelity & Livery
Change scope: exact model/year/generation gating, geometry/object-inventory lock, base/no-sticker master, surface-only livery edit, multi-view/360 reconciliation, texture-only extraction, panel/decal concept layout, and actual 4K/8K dimension verification.
Source implementation status: IMPLEMENTED IN CANDIDATE SKILL/ROUTING SOURCES.
Evidence: one user-approved KLE500 workflow with a corrected wrong-generation failure and successful visual continuation through livery, multi-view and texture/decal extraction.
Benchmark status for this scope: NOT FULLY TESTED.
Certification for this scope: NOT TESTED.
Global release status remains CANDIDATE; this update does not promote certification.
Rollback snapshots created before this change:
(Historical snapshot names; backup files are not included in this public repository. Rollback to the pre-change snapshots is not available in this repository; git history covers changes from the initial public release onward.)
- `BACKUP-2026-09-22-SKILL.md`
- `BACKUP-2026-09-22-07-LEARNING-GOVERNANCE-PERFORMANCE.md`
- `BACKUP-2026-09-22-08-BENCHMARK-CERTIFICATION-MANIFEST.md`
- `BACKUP-2026-09-22-00-IMAGE-SYSTEM-REGISTRY.md`
- `BACKUP-2026-09-22-00-CONTROLLER-PROJECT-SOURCE.md`
- `BACKUP-2026-09-22-IMAGE-SYSTEM-BRIDGES.md`
- `BACKUP-2026-09-22-BIGBIKE-MASTER-CASE-KLE500.md`

### Benchmark profile VEHICLE-LIVERY-01
Critical checks:
1 exact intended brand/model/sub-model/year/generation or documented accepted approximation;
2 PRIMARY vehicle reference remains authoritative for visible geometry;
3 silhouette and major panel boundaries preserved;
4 protected frame/mechanical/accessory inventory preserved;
5 no unrequested equipment add/remove;
6 surface-only livery change does not reconstruct vehicle architecture;
7 authoritative exact text/logo and orientation;
8 primary view passes before multi-view fan-out;
9 left/right asymmetry and hardware consistent across set;
10 final set reconciliation/loop closure shows one vehicle and one livery system.

### Benchmark profile VEHICLE-TEXTURE-01
Critical checks:
1 texture-only output contains no unintended motorcycle pixels/silhouette;
2 approved palette/motif/topographic/microtexture language preserved;
3 no unapproved new logo/text/motif introduced;
4 panel/decal layout clearly distinguished from seamless/full-field texture;
5 production cut-ready claim blocked unless exact vector template/dimensions/bleed/tolerance evidence exists;
6 actual pixel dimensions recorded;
7 4K/8K claim matches actual artifact or is explicitly labeled upscaled/derived.

### Confirmed QA blind spot from this sequence
A generated decal presentation contained the text `8K RESOLUTION`, but the actual raster artifact inspected in runtime was 1536×1024. Visual approval does not override artifact-dimension truth. Add `VEHICLE-R11` to the critical delivery regression set.

### Development regression additions
VEHICLE-R01..R13 from `07-LEARNING-GOVERNANCE-PERFORMANCE.md`.

### Promotion requirement
Static source validation + multiple real-vehicle model/year families + wrong-generation adversarial cases + surface-only edit tests + 8+ view/360 consistency + texture extraction + actual-resolution verification. Any critical identity/geometry drift vetoes promotion.



## Candidate Update Ledger — 2026-10-09 — Performer + Instrument Multi-view Prompting
Change scope: reusable prompt guidance for preserving a performer and instrument through a local support-strap repair and a six-view concept turnaround.
Source implementation status: IMPLEMENTED IN CANDIDATE SOURCE MODULES (02-PROMPT-EXECUTION-ENGINE.md, 04-MULTIVIEW-360-SEQUENCE.md).
Evidence: one acoustic-guitar performer sequence. Initial performance image omitted the strap; a repair prompt naming the instrument attachment points and shoulder route produced a visible strap. The user approved the repaired image and the six-view concept board.
Benchmark status for this scope: NOT FULLY TESTED; one user-approved case is insufficient for broad certification.
Certification for this scope: NOT TESTED.
Global release status remains CANDIDATE; this update does not promote certification.
Rollback snapshots created before this change:
(Historical snapshot names; backup files are not included in this public repository. Rollback to the pre-change snapshots is not available in this repository; git history covers changes from the initial public release onward.)
- BACKUP-2026-10-09-02-PROMPT-EXECUTION-ENGINE.md
- BACKUP-2026-10-09-04-MULTIVIEW-360-SEQUENCE.md
- BACKUP-2026-10-09-08-BENCHMARK-CERTIFICATION-MANIFEST.md

### Benchmark profile PERFORMER-INSTRUMENT-MV-01
Critical checks:
1 performer identity, body proportions, approved mask/hair and outfit stay consistent across views;
2 instrument silhouette, body/neck proportions, materials and source-backed part counts remain stable;
3 support strap is continuous, visibly attached at the specified endpoints, and plausibly routed/supporting the instrument;
4 front/back/profile views show the intended instrument surfaces without material or orientation drift;
5 hands and instrument interaction remain physically plausible;
6 angle sequence, scale, crop, camera height and background reconcile, with no missing/duplicate view;
7 local repair changes only the requested defect and protected regions remain intact;
8 generated view boards are labeled concept turnarounds, not technical 3D/orthographic proof without supporting evidence.

### Development regressions
PERF-MV-R01 missing strap repair must name endpoints and route;
PERF-MV-R02 strap path must not teleport or detach across panels;
PERF-MV-R03 instrument string/tuner count stays source-backed and consistent;
PERF-MV-R04 acoustic front/back material visibility follows view angle;
PERF-MV-R05 face, hair, clothing, body proportions and footwear do not drift;
PERF-MV-R06 profile/rear panels do not reverse instrument handedness or duplicate angles;
PERF-MV-R07 do not claim a generated contact sheet is a continuous 3D model.

### Promotion requirement
Run static conflict review plus repeated and holdout cases across multiple performers, strapped instruments, and supported repair runtimes; reconcile all views and inspect actual artifacts. Any critical identity, instrument-part, attachment, physical-plausibility, or view-coverage failure blocks promotion.

## Candidate Update Ledger — 2026-10-18 — `/edit-photo` Scene-Preserving People Removal
Change scope: explicit `/edit-photo` route for removing all or selected people while protecting a specified foreground subject/held object and preserving the source scene/camera.
Classification: ADD to the existing preservation-first editing workflow; no source-priority, identity, geometry, QA-hard-fail, capability, or certification rule changed.
Source implementation status: IMPLEMENTED IN CANDIDATE SOURCE MODULES (`SKILL.md`, `02-PROMPT-EXECUTION-ENGINE.md`, `03-QUALITY-QA-FORENSICS.md`, `07-LEARNING-GOVERNANCE-PERFORMANCE.md`).
Evidence: two user-approved photo-edit cases on 2026-10-18: all-person removal with scene retained; selective removal retaining a specified woman and bouquet while removing all other bystanders.
Benchmark status: TWO USER-APPROVED CASES; matched test suite not run.
Certification status: NOT TESTED. Global release remains CANDIDATE.
Rollback target: pre-change snapshots of all modified sources retained before canonical replacement.

### Benchmark profile EDIT-PHOTO-PEOPLE-01 (CANDIDATE)
Inputs: authoritative source photograph; one explicit people keep/remove inventory; source/after artifacts; scene and framing acceptance.
Critical checks:
1. all requested people are removed, or only explicitly selected people remain;
2. no human fragments/ghosts remain after all-person removal;
3. retained person's identity, pose, clothing, and requested held objects remain intact;
4. scene landmarks, object inventory, perspective, and camera/crop remain within task tolerance;
5. reconstruction is limited to removal masks plus necessary dependency halo;
6. no seam, duplicated texture, invented object/text, or unrequested redesign appears;
7. generative reconstruction is labeled derived; no pixel-identical claim without evidence.
Hard failures: `PEOPLE_INVENTORY_MISMATCH`, `KEPT_SUBJECT_DRIFT`, `HELD_OBJECT_DRIFT`, `SCENE_RECONSTRUCTION_DRIFT`, `HUMAN_FRAGMENT`, or `FRAME_DRIFT` on a critical locked region.
Development regression cases: `EDITPHOTO-R01` all people removed; `EDITPHOTO-R02` retain specified person/held object; `EDITPHOTO-R03` selected depth removal with side/foreground bystanders; `EDITPHOTO-R04` scene/camera preservation during fill.
Promotion requirement: remain CANDIDATE until matched tests cover all-person and selected-person removal, overlap/occlusion, multiple indoor/outdoor backgrounds, held objects, and at least one repeat run with no critical preservation regression. Any runtime certification remains platform scoped.


## Candidate Update Ledger — 2026-10-25 — `/edit-photo` Natural Body Reshaping
Change scope: parse `/edit-photo <instruction>` directly; add source-anchored, natural body retouching when requested or approved in the active edit chain; preserve face identity and original clothing design; repair face/wardrobe drift before delivery.
Classification: ADD to the existing scene-preserving photo-edit workflow. Source priority, project masters, identity/geometry authority, existing QA hard-fail rules, runtime claims, and certification are unchanged.
Source implementation status: IMPLEMENTED IN CANDIDATE SOURCE MODULES (`SKILL.md`, `02-PROMPT-EXECUTION-ENGINE.md`, `03-QUALITY-QA-FORENSICS.md`, `07-LEARNING-GOVERNANCE-PERFORMANCE.md`).
Evidence: one user-approved correction sequence on 2026-10-25. The user reported cargo-short drift after a body edit; the corrected result preserved the original cargo-short design and slimmed the legs, then received approval. In this case the user also asked for a natural result with source-matched face/clothing; this is one case's request, not a default.
Benchmark status: ONE USER-APPROVED BODY-RESHAPE CASE; matched regression suite not run.
Certification status: NOT TESTED. Global release remains CANDIDATE.
Rollback snapshots created before canonical replacement:
(Historical snapshot names; backup files are not included in this public repository. Rollback to the pre-change snapshots is not available in this repository; git history covers changes from the initial public release onward.)
- `BACKUP-2026-10-25-SKILL.md`
- `BACKUP-2026-10-25-02-PROMPT-EXECUTION-ENGINE.md`
- `BACKUP-2026-10-25-03-QUALITY-QA-FORENSICS.md`
- `BACKUP-2026-10-25-07-LEARNING-GOVERNANCE-PERFORMANCE.md`
- `BACKUP-2026-10-25-08-BENCHMARK-CERTIFICATION-MANIFEST.md`

### Candidate benchmark: EDIT-PHOTO-BODY-01
Critical checks: requested slimming is natural and scoped; face/identity matches source; original wardrobe design and details remain; pose/contact and protected scene/camera remain coherent; detected face/wardrobe drift is locally repaired and rechecked; suffix instructions after `/edit-photo` are followed.
Hard failures: `IDENTITY_DRIFT`, `WARDROBE_DRIFT`, `BODY_SHAPE_UNNATURAL`, `POSE_CONTACT_DRIFT`, or `SCENE_FRAME_DRIFT` in a critical protected region.
Development regressions: `EDITPHOTO-R05` natural slimming with wardrobe locks; `EDITPHOTO-R06` source-anchored face repair; `EDITPHOTO-R07` slash-command suffix routing.
Promotion requirement: remain CANDIDATE until matched cases cover multiple body poses, garment types/patterns, face orientations, overlapping people, and at least one repair iteration with no critical identity/wardrobe regression. Runtime certification remains platform scoped.

## Image-to-video / COMFY continuity candidate (2026-11-12)
Scope: local versus paid runtime identification, image-to-video continuity, temporal QA and handoff. The corresponding candidate is appended to SKILL.md. Static compatibility review only; actual video generation and 2K temporal QA are NOT TESTED. This entry does not promote the release or change existing certification status. Rollback: remove this candidate section and the corresponding SKILL.md candidate; retain prior revisions.


## Candidate update — faithful photo enlargement for print (2026-11-20)
Evidence: one user-approved 20×16-inch TIFF from a 2048×1638 source, resized to 6000×4800, luminance sharpened, converted using FOGRA39 CMYK ICC and lossless Deflate compression. A generative preview visibly altered protected details and was not used for the final TIFF. One acceptance is not proof of print quality or successful physical print. Scope: preservation-first photo enhancement, protected identity/insignia, truthful pixel/PPI reporting and profile-aware print delivery. Added to SKILL.md as OBSERVED/CANDIDATE. Dimensions, mode and ICC were inspected; matched fidelity benchmark, independent visual regression and physical proof NOT TESTED. No change to certification or release promotion. Rollback: revert the added section in SKILL.md and this ledger entry; earlier revisions are not included in this repository.



## Candidate update — /resize photo print workflow (2026-11-20)
User requested incorporating the accepted PNG enlargement workflow into /resize. CANDIDATE: preserve source identity and composition, check actual image/profile/ratio, resize and apply conservative luminance sharpening, deliver requested PNG or supported CMYK format, verify output, and disclose source-resolution limitations. Case evidence: a user-approved output from 1402 × 1122 to 6000 × 4800, RGB PNG, 300 PPI; an AI preview changed shirt and tattoo details and was excluded from the delivered file. Actual PNG dimensions, RGB mode, ICC and metadata checked; physical print proof, systematic identity regression and cross-session trigger NOT TESTED. No change to global certification. Rollback: remove this ledger entry and matching /resize section in SKILL.md; prior revisions retained.

