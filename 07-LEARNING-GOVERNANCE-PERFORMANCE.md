# Controlled Learning, Governance & Performance v2.0

## Evidence-weighted learning
Registry fields:
lesson_id
scope
evidence
success_count/failure_count
quality impact
critical metrics
model/platform
source
freshness
status.

Lifecycle:
OBSERVED → CANDIDATE → VALIDATED → PROMOTED.
Conflict → CONFLICTED.
Old/replaced → DEPRECATED.

## Experiment gate
A suspected improvement must be tested against matched tasks/baseline where feasible. Correlation is not sufficient for global promotion.

## Scope firewall
TASK → PROJECT → SUBJECT → CATEGORY → PLATFORM_MODEL → GLOBAL.
A local success cannot silently become global default.

## Rule conflict/supersession
Track predecessor/successor and scope. Preserve history and reason.

## Freshness/decay
Time-sensitive model strategies and capability-derived rules require revalidation after model/runtime updates or age threshold.

## User correction
User-found defects after PASS are high-value QA evidence. Create blind-spot candidate and regression case; do not automatically weaken source locks.

## Canary/shadow learning
Candidate rules can run SHADOW/CANARY before default promotion.
Monitor quality and regressions.

## Active-rule observability
Health:
HEALTHY / WATCH / DEGRADED / QUARANTINED.
Auto-degrade scope when evidence shows regression.

## Knowledge compaction
Preserve evidence/provenance while compacting active knowledge. Keep an active cache and archive history.

## Poisoning defense
Do not accept low-trust, conflicting, or manipulated generated evidence as global truth. Require provenance and cross-evidence.

# Governance

## Governed change request
REQUEST → CLASSIFY → OWNER → CONFLICT/IMPACT → APPROVAL → CANDIDATE → RETEST → CANARY → PROMOTE → MONITOR.
No direct silent production mutation.

## Risk tiers
T0 editorial
T1 low
T2 moderate
T3 high
T4 critical.

T4 includes identity/geometry/source authority/exact logo-text/HARD LOCK/master mutation/critical QA/certification/destructive migration/release integrity.
T4 needs explicit before/after, impact, retest, rollback, explicit approval.

## Change isolation and merge
Branch from last known good.
Three-way BASE/OURS/THEIRS.
Detect TEXT / RULE / SEMANTIC / SCHEMA / AUTHORITY / DEPENDENCY / CERTIFICATION conflicts.

## Dependency DAG
Topological change order, barriers, atomic bundles, rebase/revalidate, cycle detection, release ChangeSet.

## Deprecation
ACTIVE → DEPRECATED → COMPATIBILITY_ONLY → RETIREMENT_CANDIDATE → RETIRED → ARCHIVED.
Detect zombie rules, semantic zombie behavior, ID reuse.

## Stewardship
Every active critical rule needs owner/backup, module, criticality, last review/revalidation, dependency health. Orphan critical rule blocks release.

## Configuration drift
Baseline:
release/core/modules/adapters/schema/rule fingerprints/feature flags/routing/critical pins/local overrides.
Runtime states:
IN_SYNC / APPROVED_LOCAL_OVERRIDE / DRIFT_DETECTED / VERSION_BEHIND / UNAUTHORIZED_MUTATION / UNKNOWN_STATE.
Critical drift invalidates certification scope.

## Waiver
Time-bounded, scoped exception:
exception_id/rule/scope/reason/original/exception behavior/risk/approval/start/expiry or exit condition/monitoring/rollback.
Auto-revert and QA after expiry.
Repeated waiver → formal change request candidate.

## Incident
DETECT → SEVERITY → EVIDENCE FREEZE → SCOPE → CONTAIN → LAST KNOWN GOOD → RECOVER → ROOT CAUSE → IMPACT TRACE → CORRECTIVE CHANGE → REGRESSION → POSTMORTEM → CLOSE.
Emergency containment is not permanent fix.

## Governance audit
Policy-as-code where possible:
critical change approval
expired waiver
orphan rule
deprecated/zombie use
runtime drift
certification overclaim
incident closure
migration rollback
critical pins.
States:
COMPLIANT / COMPLIANT_WITH_WARNINGS / CONTROL_GAP / REMEDIATION_REQUIRED / CRITICAL_CONTROL_FAILURE / AUDIT_BLOCKED.

# Performance

## Risk-adaptive budget
Choose lowest safe configuration above quality floor.
Track total production cost: execution + retry + repair + QA + failure risk.

## Cache
Validated active-state cache with dependency invalidation and freshness.
Critical state pinned.

## Context checkpoint
HOT / WARM / COLD.
Structured lossless checkpoint; selective dependency rehydration.

## ROI efficiency
Local repair when safe; full regeneration for structural/upstream defects.

## Shared compute
Verify intermediate once, reuse across dependent outputs; block fan-out on failed critical shared node.

## Cascaded QA
Early fail after critical confirmation; do not skip required QA.

## Reference retrieval
Task-scoped progressive evidence.

## DAG scheduling
Critical path, parallel-safe tasks, backpressure, retry-storm prevention.

## Canonical core/delta
Reuse prompt analysis; reconstruct critical payload for stateless runtime.

## Telemetry
Context efficiency
reference efficiency
execution attempts/first-pass/retry/repair
parallel utilization/wait
QA stages/early-fail/user-found defects
time-to-first/acceptable/final
total cost
critical quality.

Performance improvement = efficiency gain without unacceptable quality regression.

## Illustrator Native AI Learning Candidate
Scope: CATEGORY = EDITABLE_DELIVERY / PLATFORM_MODEL = ADOBE_ILLUSTRATOR_RUNTIME.

### Observed regression evidence
The following are retained as regression evidence from production testing:
- PDF-compatible content renamed with `.ai` extension can open in Illustrator but is not sufficient evidence of a native editable AI master;
- SVG group naming does not guarantee equivalent Illustrator top-level Layer/Sub-layer structure after import/save;
- SVG filter-based glow/blur may be lost or transformed and must not be treated as verified native Illustrator Appearance;
- raster transparent FX can preserve visual appearance but are not editable native FX;
- live text can survive interchange while gradient appearance can still render incorrectly;
- editable gradient typography requires verification at the Illustrator object Appearance level rather than assuming Character Fill behavior;
- user-returned `.AI` inspection is required when the final native build occurs in local Illustrator rather than the controlled runtime.

### Current candidate workflow
`MASTER → NATIVE-AI CONTRACT → ILLUSTRATOR-NATIVE BUILD → LIVE TEXT/VECTOR → NATIVE APPEARANCE/FX → SAVE AI → REOPEN/RETURN QA → PACKAGE`.

Illustrator JSX/script generation is a CANDIDATE implementation path for reproducible layer/text/vector/FX construction. Script generation alone is not artifact certification.

### Candidate status and promotion
Current learning status for this workflow: CANDIDATE / PARTIALLY VALIDATED BY ITERATIVE TEST EVIDENCE.
Do not promote globally until the detailed native test artifact has passed:
layer/sub-layer
font resolution
live text
gradient Appearance
vector sharpness
native FX
geometry
save/reopen
package integrity.

After confirmed PASS, create regression cases so future changes must preserve these properties.

### Regression cases
AI-R01 non-native PDF masquerading as AI
AI-R02 SVG groups collapse/not equivalent to Illustrator layers
AI-R03 SVG FX missing after Illustrator import/save
AI-R04 live text exists but gradient renders black/incorrect
AI-R05 FX visually present only as raster while native FX was requested
AI-R06 icon is raster/soft instead of editable vector
AI-R07 artboard/object bounds drift from master
AI-R08 font unresolved/substituted without manifest
AI-R09 missing links after save/reopen
AI-R10 script succeeds but returned `.AI` fails manual Appearance/Layer QA.

Treat user-found Illustrator defects after a claimed PASS as QA blind-spot evidence and reopen the relevant regression case.


## Kiosk Geometry Interview Learning Candidate
Scope: CATEGORY = ARCHITECTURAL_KIOSK / BOOTH / FOLDING_SHOP.
Status: CANDIDATE / VALIDATED BY ONE ITERATIVE PRODUCTION WORKFLOW.

### Evidence retained
A production workflow improved after replacing free-form image regeneration with:
- front-first dimension interview;
- one critical question per turn with bounded choices;
- immediate HARD_LOCK after confirmation;
- explicit clear-opening vs frame-size separation;
- arithmetic geometry conflict checks before downstream generation;
- left/right mirror contract;
- PASS-region protection;
- progression through front, side, rear, top and 45° views;
- user correction used as QA regression evidence.

### Candidate rule
For under-specified kiosk/booth/folding-shop creation, prefer:
`REFERENCE → GEOMETRY INTERVIEW → FRONT MASTER → QA/PASS → SIDE MASTER/MIRROR → QA/PASS → REAR MASTER → QA/PASS → TOP RECONCILIATION → 45°/HERO → DELIVERY`.

Question style candidate:
- one critical topic per question;
- A/B/C/D choices where the tradeoff is bounded;
- one recommended option with concise reason;
- repeat the accepted lock before moving on;
- calculate dependent dimensions immediately;
- stop optional questioning once critical geometry is READY.

### Scope firewall
Do NOT promote project-specific measurements, colors, logos, menu prices, brand names, door positions or other subject facts into category/global rules. Learn the workflow, not the individual kiosk dimensions.

### Regression cases
KIOSK-R01 numeric dimensions correct but rendered scale/proportion does not match
KIOSK-R02 front master changes after PASS without approved mutation
KIOSK-R03 left/right declared symmetric but opposite side is independently redesigned
KIOSK-R04 clear opening confused with frame/outer size
KIOSK-R05 awning count/hinge axis/open angle differs across views
KIOSK-R06 side face does not geometrically continue from front face
KIOSK-R07 logo/vent/panel anchors drift between mirrored sides
KIOSK-R08 door hinge/handle/swing direction is mechanically inconsistent
KIOSK-R09 top/plan footprint does not reconcile with elevations
KIOSK-R10 optional questioning continues after critical geometry is ready and delays execution

Promotion beyond CATEGORY candidate requires repeated tasks, matched regression tests and no critical quality regression.


## Mandatory Start Gate & Prompt Approval Learning Candidate
Scope: CATEGORY = IMAGE_PRODUCTION_WORKFLOW.
Status: CANDIDATE / USER-APPROVED WORKFLOW CHANGE.

### Candidate behavior
At the start of a new image task, when the subject/master changes, or on explicit restart, require the user to choose:
1. EDIT FROM EXAMPLE
2. CREATE NEW FROM PROVIDED DATA
3. USER-DEFINED WORKFLOW

Then use:
`MODE → SOURCE ANALYSIS → QUESTION PLAN → GUIDED QUESTIONS → LOCK/CONFLICT CHECK → CRITICAL READY → ORDERED MASTER SUMMARY → PRODUCTION PROMPT → USER APPROVAL → EXECUTION`.

A user-supplied prompt is treated as source/task data until the start mode and approval gate are satisfied. During an active interview, normal answers do not re-trigger the mode chooser.

### Candidate questioning lessons
- one critical decision topic at a time by default;
- bounded A/B/C/D options when the decision space is clear;
- concise recommended choice when useful;
- echo and lock each accepted answer;
- show progress on long interviews;
- stop when critical blockers are resolved;
- optional details do not automatically delay a test render;
- before execution, show ordered data first, then the exact Production Prompt, then obtain confirmation.

### Scope firewall
Do not turn subject-specific answers, dimensions, colors, logos, people, products, or project facts into global defaults. Learn only the interaction/workflow pattern.

### Regression cases
START-R01 image generation begins from the first prompt/reference without offering start modes
START-R02 mode chooser is incorrectly repeated after every interview answer
START-R03 a complete user-supplied prompt bypasses the approval gate
START-R04 previous PASS/protected regions are not identified in edit-from-example mode
START-R05 create-new mode asks generic questions unrelated to the supplied subject
START-R06 user-defined workflow is ignored or promoted globally instead of task-locally
START-R07 critical answers are accepted but not locked, causing later silent drift
START-R08 conflict is detected only after generation instead of during questioning
START-R09 optional questions continue after critical readiness and unnecessarily block rendering
START-R10 image tool executes before Master Summary + Production Prompt + explicit confirmation
START-R11 revised critical master data does not trigger revised prompt approval
START-R12 continuation edit on same master unnecessarily restarts the 1/2/3 gate instead of using Change Summary + Prompt Approval

Promotion beyond candidate requires repeated successful tasks and regression testing across multiple image categories, not kiosk-only evidence.


## Canva Editable Reconstruction Learning Candidate
Scope: CATEGORY = EDITABLE_DELIVERY / PLATFORM = CANVA.
Status: CANDIDATE / USER-APPROVED WORKFLOW CHANGE / ONE GUIDED 8-TOPIC INTERVIEW TESTED.
Promotion status remains NOT PROMOTED: the live interview exposed additional completeness/conflict checks that are now added as regression candidates.

### Live guided-interview evidence — 2026-08-21
Observed in one end-to-end 8-topic Canva setup:
- the user preferred guided Mode 2 for a new editable-separation task;
- multi-select answers were useful and valid when options were composable;
- multiple master choices required a singular PRIMARY MASTER decision/selection rule before closure;
- mixed exact-font and fallback-font choices required tiered precedence rather than silent merge;
- Exact Lock was selected together with multiple aspect-ratio outputs, revealing the need to separate primary exact geometry from derivative adaptation;
- a custom-size option was selected without concrete dimensions, revealing that a topic must not count as resolved while a mandatory subfield is still missing;
- reaching 8/8 can authorize the exact workflow, but when the source file is still pending the next valid state is SOURCE_ACQUISITION, not a claim that reconstruction is complete.

### Production evidence
Observed failure mode from flat-image → Canva AI separation:
- page can remain visually similar while individual object size/bounds drift;
- some images/details can be omitted, cropped, merged or damaged;
- overlapped regions may be synthetically reconstructed and visibly corrupted;
- OCR may change text or lose Thai marks;
- original font metadata is unavailable in flat raster and Canva may substitute fonts;
- high canvas resolution does not recover semantic layers or font identity.

### Candidate workflow
Use a fixed eight-decision intake:
1 START MODE
2 MASTER + CANVAS
3 DECOMPOSITION
4 TEXT + FONT
5 IMAGE/OBJECT PRESERVATION
6 BACKGROUND / VECTOR / FX
7 LOCKS
8 OUTPUT + QA.

Questions already resolved by source/master are counted, not re-asked. Show progress `X/8`. After 8/8 and no critical conflict, execute the exact Canva reconstruction immediately; no additional approval question is required for this workflow unless critical data changes afterward.

Preferred production path:
`MASTER → 8-DECISION INTAKE → ELEMENT INVENTORY → PRE-SEPARATE/REBUILD CRITICAL ASSETS → CANVA BUILD/IMPORT → QA → LOCAL REPAIR → DELIVERY`.

### Regression cases
CANVA-R01 page size/aspect changes during reconstruction
CANVA-R02 critical image/view disappears
CANVA-R03 separated object crop/bounds/scale no longer match master
CANVA-R04 object is stretched to fit detected box
CANVA-R05 overlapped element is torn/holed after background reconstruction
CANVA-R06 critical text becomes OCR-corrupted
CANVA-R07 Thai vowel/tone/mark disappears or moves incorrectly
CANVA-R08 font is substituted without disclosure
CANVA-R09 logo/icon/line required live/vector becomes raster or merged
CANVA-R10 background contains remnants/halos from removed foreground
CANVA-R11 Magic Layers result is labeled production-editable without post-import QA
CANVA-R12 4K/upscaled source is assumed to guarantee layer fidelity
CANVA-R13 user is asked more than the fixed eight critical decision topics without a newly discovered blocking conflict
CANVA-R14 8/8 is complete but the workflow asks a redundant extra approval instead of executing
CANVA-R15 critical data changes after 8/8 but prior operation brief is executed without refresh
CANVA-R16 compatible multi-select choices are rejected or lost instead of preserved
CANVA-R17 a topic is counted RESOLVED while a selected mandatory subfield is missing, e.g. CUSTOM SIZE without width×height
CANVA-R18 multiple masters are accepted without a single PRIMARY MASTER or deterministic selection rule
CANVA-R19 exact-font and fallback-font rules are merged without explicit precedence/tiering
CANVA-R20 Exact X/Y/W/H is promised across incompatible aspect ratios instead of using primary exact geometry + derivative adaptation
CANVA-R21 an upload/source-selection widget is treated as completed conversion or production-editable delivery.

Promotion requires repeated successful Canva tasks across poster/layout/product/multi-view designs and regression tests for text, Thai fonts, object inventory, geometry, multi-size adaptation, intake completeness and background reconstruction.


## Preservation-First Editing & Large-Format Learning Candidate — 2026-09-08
Scope: CATEGORY = IMAGE_EDITING / ALPHA_EXTRACTION / PRINT_PREP; PLATFORM_MODEL = CURRENT_IMAGE_RUNTIME + CANVA_HANDOFF.
Status: CANDIDATE / OBSERVED IN ITERATIVE PRODUCTION CHAT / NOT PROMOTED TO CERTIFICATION.

### Observed evidence
The production sequence exposed the following high-value lessons:
- a request to change only one color can drift into a redesigned graphic if a generative edit is not constrained by protected regions and minimum-delta rules;
- visual similarity is insufficient for selective recolor: old-color fringe and unrequested shape/layout change must be checked separately;
- background removal can appear transparent while retaining colored matte/fringe, jagged/over-feathered edges, or unintended glow; actual alpha must be inspected;
- flat-image → Canva separation can be useful operationally but does not restore original semantic layers, font metadata or guaranteed independent color groups;
- large physical print size cannot be certified from a low-resolution source by setting PPI metadata or saying “4K”; source pixels, physical size and effective PPI must be calculated;
- strict portrait enhancement can synthetically alter face, uniform decorations, medals or insignia if generative reconstruction is used, so identity/regalia require protected-source comparison.

### Candidate rules
1. For edit-only work prefer `MINIMUM DELTA + PROTECTED REGIONS` over redesign/regeneration.
2. Selective recolor requires target-color masking, protected-color policy, luminance/material preservation and post-edit fringe QA.
3. Background removal requires a declared ALPHA_POLICY and real-alpha inspection on contrasting backgrounds.
4. Strict portrait enhancement treats identity, uniform geometry and regalia as protected evidence; unreadable authoritative detail remains UNKNOWN.
5. Large-format print uses physical-size/effective-PPI math plus content-aware rebuild; metadata alone cannot create detail.
6. Canva work intended for future color editing should receive pre-separated color groups/vector assets where feasible rather than relying solely on Magic Layers.

### Regression cases
EDIT-R01 recolor request changes ribbon/ornament geometry or crop
EDIT-R02 target color changes but protected gold/white/skin/brand colors also shift
EDIT-R03 recolor flattens highlights/shadows/material depth
EDIT-R04 old target-color fringe remains after recolor
EDIT-R05 edit-only task is silently rebuilt from scratch without disclosure
ALPHA-R01 transparent output contains baked black/white/checkerboard background
ALPHA-R02 colored matte/fringe remains around foreground
ALPHA-R03 fine foreground edge is clipped or over-feathered
ALPHA-R04 intended foreground object is missing/truncated
ALPHA-R05 glow/shadow is retained or removed contrary to ALPHA_POLICY
PORTRAIT-R01 face identity changes during sharpness enhancement
PORTRAIT-R02 medal/ribbon/badge/insignia changes to plausible but source-inaccurate content
PORTRAIT-R03 synthetic uniform detail is presented as recovered/verified source detail
PRINT-R01 high PPI metadata is claimed as high native detail with insufficient pixels
PRINT-R02 source is stretched to target physical aspect ratio
PRINT-R03 physical-size/effective-PPI calculation is missing or wrong
PRINT-R04 text/logo remains soft raster despite vector/live requirement
PRINT-R05 output labeled PRINT_READY without reopening/inspecting actual delivered artifact
CANVA-R22 future recolor is required but critical color groups are merged into one raster without disclosure

Promotion requires repeated matched tests across selective recolor, alpha extraction, strict portrait enhancement, wide-format signage and Canva color-editable handoff, with no critical preservation regression.

## `/edit-photo` Scene-Preserving People Removal Candidate — 2026-10-18
Scope: CATEGORY = PHOTO_EDITING / PEOPLE_REMOVAL / SCENE_PRESERVATION; command route = `/edit-photo`.
Status: CANDIDATE / TWO USER-APPROVED CASES / NOT CERTIFIED.

### Observed evidence
Two edits were approved by the user on 2026-10-18:
- `EDITPHOTO-CASE-01`: removed visible people from a temple photograph while retaining the temple and surrounding scene;
- `EDITPHOTO-CASE-02`: retained the centered woman holding flowers, removed all other visible people (including side/foreground bystanders), and retained the temple scene.

### Candidate workflow
`SOURCE PHOTO → CLASSIFY KEEP/REMOVE PEOPLE → LOCK RETAINED SUBJECT + HELD OBJECTS → LOCK SCENE/CAMERA → LOCAL PEOPLE REMOVAL + OCCLUSION FILL → PEOPLE/SCENE/FRAME QA → USER REVIEW`.

### Scope firewall
Learn the workflow only. Do not promote the temple, person, bouquet, clothing, background inventory, image ratio, or scene-specific reconstruction into global defaults. Two approvals support candidate routing and regression tests, not general identity-preservation or runtime certification.

### Regression cases
- `EDITPHOTO-R01`: remove all people; verify no human fragments remain and landmarks/frame stay protected.
- `EDITPHOTO-R02`: retain a specifically described person while removing every other person; verify identity, pose, clothing, and held object.
- `EDITPHOTO-R03`: “remove people in back” with other foreground bystanders; preserve only the explicitly named kept subject and follow the user's intended removal inventory.
- `EDITPHOTO-R04`: removal fill changes signs, architecture, scene objects, perspective, or crop beyond the authorized dependency halo.

### Promotion requirement
Remain CANDIDATE until matched tests cover all-people removal, selected-person retention, overlapping/occluded people, varied outdoor/indoor backgrounds, held objects, and at least one repeat run; all critical preservation checks must pass. Certification remains runtime/platform scoped.

## Real Vehicle / BigBike Fidelity & Livery Learning Candidate — 2026-09-22
Scope: CATEGORY = REAL_VEHICLE_IMAGE / BIGBIKE_LIVERY / MULTI_VIEW / TEXTURE_EXTRACTION.
Status: CANDIDATE / VALIDATED BY ONE END-TO-END USER-APPROVED PRODUCTION SEQUENCE / NOT GLOBALLY PROMOTED.

### Observed evidence
A KLE500 production sequence exposed and then corrected a high-value failure pattern:
- using only a model name plus style prompt caused a plausible but wrong-generation adventure motorcycle reconstruction;
- fidelity improved after establishing a clean black/no-sticker working master, locking silhouette and mechanical/accessory inventory, then applying livery only to fairing surfaces;
- user approval of the primary livery master enabled multi-view continuation, but multi-view still requires set-level reconciliation rather than treating each image independently;
- texture-only extraction was useful after the livery passed, provided the motorcycle itself was removed and the approved graphic language was preserved;
- a requested `/8k` decal-sheet image was visually accepted, but runtime inspection showed the generated raster artifact was 1536×1024, proving that prompt wording/labels are not resolution evidence.

### Candidate workflow
`IDENTITY/YEAR/GENERATION → SOURCE ROLES → GEOMETRY + OBJECT INVENTORY LOCK → BASE/NO-STICKER MASTER → PASS → SURFACE-ONLY LIVERY → PRIMARY VIEW QA → MULTI-VIEW/360 → SET QA → TEXTURE OR DECAL-KIT EXTRACTION → ACTUAL-DIMENSION DELIVERY QA`.

### Scope firewall
Do not promote KLE500 dimensions, geometry, color, frame shape, camouflage palette, typography, or camera angle as global defaults. Learn the workflow only.

### Regression cases
VEHICLE-R01 correct brand/model text but wrong model year/generation geometry
VEHICLE-R02 livery request reconstructs the whole vehicle instead of editing the surface
VEHICLE-R03 protected frame/engine/exhaust/skid plate/wheels/seat/bodywork drift
VEHICLE-R04 accessory is added or removed without explicit instruction
VEHICLE-R05 PRIMARY real-vehicle reference is overwritten by a generic/generated lookalike
VEHICLE-R06 multi-view sides disagree on exhaust/chain/brakes/accessories or panel geometry
VEHICLE-R07 approved livery changes independently between views instead of following one master/orbit
VEHICLE-R08 texture-only extraction still contains motorcycle silhouette/parts/background artifacts
VEHICLE-R09 texture extraction invents a new pattern instead of preserving the approved livery language
VEHICLE-R10 generated panel/decal sheet is presented as production cut-ready without exact templates/dimensions/tolerances
VEHICLE-R11 `8K`/`4K` is claimed from prompt wording while actual pixels are below target
VEHICLE-R12 exact model/logo/badge text is hallucinated, misspelled or placed on unsupported panels
VEHICLE-R13 full multi-view fan-out begins before the primary geometry/livery master passes

### Promotion requirement
Promotion beyond CATEGORY candidate requires repeated vehicle families and years, matched geometry-preservation tests, multi-view asymmetry/loop-closure tests, texture/decal extraction tests, and actual output-dimension verification with no critical identity regression.


## `/edit-photo` Body Reshaping Candidate — 2026-10-25
Scope: direct `/edit-photo <instruction>` command parsing plus natural, user-requested body slimming with face/identity and wardrobe preservation.
Status: CANDIDATE / ONE USER-APPROVED BODY-RESHAPE CASE / NOT CERTIFIED.

### Observed evidence
- `EDITPHOTO-BODY-CASE-01`: user requested a slimmer, natural body and then identified cargo-short design drift. A targeted correction restored the original camouflage cargo-short design and slimmed the legs; the user approved that corrected result. This supports preserving garment construction/details while changing the requested silhouette.
- In this case the user asked for a natural-looking result with face/face structure and clothing unchanged; when the face does not match, correct it before delivery. This is one case's request, not a default for other body edits.
- The command form `/edit-photo <instruction>` is an explicit routing request. A clear suffix should be executed without repeat intake.

### Candidate workflow
`SOURCE PHOTO → PARSE COMMAND SUFFIX → SET BODY TARGET + FACE/WARDROBE LOCKS → LOCAL EDIT → FACE/CLOTHING/BODY/SCENE QA → LOCAL REPAIR IF NEEDED → USER REVIEW`.

### Scope firewall
Apply the requested reshaping naturally when body/figure reshaping is requested or approved in the active edit chain. Do not silently change body shape during unrelated edits. One approved case supports the candidate prompt and regression cases only; it does not establish broad identity preservation or runtime certification.

### Regression cases
- `EDITPHOTO-R05`: requested slimming keeps face, outfit construction, pattern, pockets, and pose; body change remains natural.
- `EDITPHOTO-R06`: visible face drift triggers source-anchored local repair; verify repaired face and protected clothing/body regions.
- `EDITPHOTO-R07`: `/edit-photo <instruction>` routes the suffix as the direct edit request without repeated questions.


## Payment Document Enhancement & QR Preservation Candidate — 2026-11-10
Scope: DOCUMENT_IMAGE_ENHANCEMENT / PAYMENT_QR / EXACT_TEXT.
Status: CANDIDATE / ONE USER-APPROVED VISUAL CASE / NOT CERTIFIED.

Evidence: A blurred payment image was enhanced; a separate clearer document corrected company and cardholder names. The user reported scanning an earlier image and approved the final visual. The final edited image's QR payload and scan were not independently verified.

Candidate workflow:
- Assign source roles per field: transaction master for amount, date, references and QR; secondary reference only for specifically authorized identity fields. Do not import another transaction's values or QR.
- Compare Thai names character-by-character; flag ambiguity rather than inventing missing details.
- Protect QR/barcodes. Prefer retaining verified original pixels or lossless compositing where supported; generative edits cannot guarantee preservation. Do not redraw or infer an unverified payload.
- Decode source and delivered QR where possible; compare full payloads byte-for-byte and inspect transaction details. Mark PASS only with evidence; otherwise NOT TESTED or FAIL. A successful scan alone does not verify payee or amount.
- Test the final output, not merely an intermediate. Report uncertainty and advise checking payee and amount before payment.
- Preserve approved layout and transaction fields; do not save personal names, account details or payload as reusable defaults.

Regression cases:
PAYQR-R01: another transaction's values leak into the master.
PAYQR-R02: Thai characters or tone marks change.
PAYQR-R03: QR looks plausible but cannot decode or payload changes.
PAYQR-R04: an intermediate scan is treated as proof for final output.
PAYQR-R05: scannability is conflated with correct payee or amount.
PAYQR-R06: unreadable source data is invented as recovered.
Promotion requires repeated independent cases, verified source/output payload equality, exact Thai text checks and no critical regression.
