# Quality, Photorealism & QA Forensics v2.0

## Sharpness/detail gate
Inspect:
source quality
actual pixel dimensions
subject pixel coverage
focus
motion blur
DOF
edge fidelity
microdetail
text/logo readability
upscale
resize
compression
export
display/preview downsampling.

Classify NATIVE_DETAIL / UPSCALED / SYNTHETIC / SOFT / BLURRED / DEGRADED.
Prompt words such as UHD/4K are not output evidence.

## Anti-hallucination detail
Each detail:
VERIFIED / RECOVERABLE / INFERABLE / UNKNOWN / FORBIDDEN_TO_INVENT.
Exact logo/text and critical model designation must not be guessed from unreadable evidence.

## Photoreal reality stack
Geometry/scale
Camera/perspective
Lighting/shadow/reflection
Material/surface response
Human anatomy/biology if applicable
Environment/contact/spatial integration
Color science/exposure/tonal integrity
Lens/DOF/motion/bokeh
Natural imperfection only when plausible.

Classify PHOTOREAL / NEAR_PHOTOREAL / CG_LIKE / AI_SYNTHETIC / PHYSICALLY_INCONSISTENT.
Production photoreal requires critical physical checks to pass.

## Defect-first inspection
Inspect the whole requested image/set before cosmetic praise. Find defects first:
wrong identity/model
wrong geometry
logo/text mismatch
missing/extra object
anatomy
left/right asymmetry
lighting/reflection
camera
crop
blur
compression
export.

## Zone scanner
Use reference-diff and zone-by-zone scanning with perspective-aware alignment.

## Multi-pass confirmation
Potential defect → second look/evidence → confidence.
Do not raise a critical failure from a weak visual suspicion without adequate evidence; do not dismiss user-reported defects.

## Defect report before repair
When defect is found and repair is not pre-authorized:
DETECT → CONFIRM → ROOT CAUSE → REPORT USER → WAIT/DECISION → REPAIR → RE-QA.

Defect card:
defect_id
zone
expected
actual
reference/master
severity
confidence
root_cause
impact
repair_proposal
protect
risk
required_qa.

User choices may include repair all, critical only, selected defects, inspect more, no repair.

## Cross-output clustering
Group repeated defects by shared dependency to avoid repairing each symptom independently.
Trace blast radius to affected outputs.

## Repair sequencing
Repair upstream structural/root cause before downstream cosmetic symptoms.
Protect passed areas.

## Regression QA
After repair:
delta QA
protected region check
affected dependency check
global critical recheck.

## Repair budget
Stop/escalate when:
same failure repeats
repair creates regressions
quality plateaus
capability limit confirmed
budget exhausted
root cause upstream.

## Closure ledger
Every defect: OPEN / FIXED_PENDING_QA / CLOSED / ACCEPTED_LIMITATION / BLOCKED.
Critical open defect blocks Final.

## Cascaded QA
Stage 0 artifact validity
Stage 1 critical invariants
Stage 2 task-required QA
Stage 3 physical/photoreal
Stage 4 detail/cosmetic
Stage 5 delivery.

Early fail saves lower-value inspection only after enough evidence is preserved. Early pass is not Final.

## Core quality classes
Brief Match
Reference Fidelity
Identity
Geometry
Landmarks
Symmetry
Anatomy
Scale
Material
Lighting
Shadow/contact
Reflection
Camera/perspective
Color
Composition
Brand/Text
Scene
Multi-view/temporal
Artifact/defect
Sharpness/detail
Delivery integrity.

Statuses PASS / PARTIAL / FAIL / BLOCKED / NOT TESTED.

## Native Illustrator / Editable AI QA Gate
Trigger this gate when delivery requires `.AI`, native Illustrator structure, FULL_EDITABLE, live text, vector icons/shapes, editable appearance, or separable FX.

### Native artifact provenance
Verify the delivered artifact, not only a preview:
- native `.AI` must be saved/produced through an Illustrator-native authoring path or a runtime proven to preserve Illustrator-native structure;
- renaming PDF bytes to `.ai` is not native AI evidence;
- `SVG → open/import → Save As AI` is interchange, not proof of native layers or native Appearance/FX;
- if native provenance cannot be verified, classify the native-AI claim as NOT TESTED or FAIL according to the requested contract.

### Layer and object gate
Check:
- semantic top-level layers and required sub-layers exist;
- layer names are meaningful, not only `Layer 1`, `Group 2`, `Path 177`;
- base objects and FX are independently selectable/hideable;
- a full-page flattened image must not be presented as FULL_EDITABLE;
- linked/embedded raster objects are intentional and documented.

### Live text and font gate
For text required to remain editable:
- text must remain selectable/editable as LIVE_TEXT;
- verify exact text, glyphs, Thai marks when applicable, font family, style, size, tracking/leading where required;
- font fallback/substitution must be reported;
- a gradient on editable text must be verified in the actual Illustrator Appearance result; object-level Appearance Fill is preferred when Character Fill cannot preserve the gradient correctly;
- outlined or rasterized text is a derivative state, not the working master, unless explicitly requested.

### Vector gate
For icons, HUD, frames, lines, logos, and simple shapes required as vector:
- verify path/stroke/fill editability;
- inspect at 100%, 200%, and 400%;
- the object must remain legible with decorative glow disabled;
- avoid low-fidelity Image Trace being represented as clean production vector.

### Native FX / Appearance gate
When native Illustrator FX is requested:
- verify the effect exists as editable Appearance/Live Effect on the intended object where the runtime supports it;
- keep FX in named FX objects/layers separate from the base object;
- hiding FX must not delete or alter the base icon/text/vector;
- raster glow/bloom is allowed only as an explicitly labeled fallback or when complex photoreal effects justify raster, and must not be claimed as native Appearance.

### Geometry preservation gate
Compare against the approved master:
artboard size
aspect ratio
X/Y
width/height
rotation
anchor/pivot when relevant
relative spacing
crop
perspective.
Do not stretch assets to fit. Use task/master tolerance; if no tolerance is defined, preserve geometry exactly enough to avoid visible drift and report any uncertainty.

### Reopen and regression QA
Close/reopen or otherwise re-inspect the actual `.AI` where the runtime permits it. Check:
layers
sub-layers
live text
font resolution
vector integrity
Appearance/FX
gradient appearance
missing links
geometry
preview/export parity.

A user-returned Illustrator artifact exposing missing layers, lost FX, black/incorrect gradient text, rasterized text, or geometry drift is high-value regression evidence and must be recorded before promotion.

### Critical failure examples
For a requested FULL_EDITABLE native AI master, any of the following blocks FINAL:
- non-native file falsely labeled as native AI;
- required live text is raster/outline without approval;
- required vector icon/shape is raster or materially degraded;
- required native FX is absent or flattened without disclosed fallback;
- geometry materially differs from the approved master;
- critical links/fonts are missing without disclosed resolution;
- the file cannot be reopened/used as claimed.


## Kiosk / Booth Geometry QA Candidate
Trigger for kiosks, booths, folding shops, service counters, pop-up retail structures and similar multi-face architectural objects.

Critical checks:
- overall width/depth/height against the active master;
- datum levels: floor, plinth, counter, clear-opening top, hinge axis, roof/sign top;
- clear opening vs frame/outer size;
- left/right symmetry or approved asymmetry;
- awning/panel count, size, thickness, hinge axis, open angle and support arms;
- minimum head/edge clearance at the open panel tip;
- door position, hinge side, handle side, swing direction and threshold;
- vent/louver position, size, direction, spacing and persistence across views;
- logo/text anchor size and centerline consistency;
- counter height/depth/overhang continuity around connected faces;
- rear/top plans reconcile with front/side elevations.

Dimension closure QA:
Recalculate dependent chains before visual praise. If numeric labels are correct but the rendered geometry does not match the same scale, classify GEOMETRY_DRIFT / SCALE_MISMATCH and fail the critical gate.

PASS protection:
Once the user approves a face/view, mark its critical geometry and surface anchors PROTECTED. Later repairs must preserve those regions unless the user explicitly changes the master.

User-found regressions such as wrong side continuation, non-mirrored sides, inconsistent logo size, wrong awning system, or dimension/render mismatch become regression evidence for this category.


## Canva Editable Reconstruction QA Gate (CANDIDATE)
Trigger when a flat image/design is converted into editable Canva content or Magic Layers/image-to-design is used.

### Stage C-1 — Intake completeness
Before conversion/build, validate the 8-decision ledger itself. BLOCK execution claims when any selected mandatory subfield is unresolved. Check:
- one PRIMARY MASTER or an explicit deterministic selection rule;
- every selected custom canvas has concrete width×height;
- multi-ratio output has a PRIMARY_GEOMETRY_LOCK plus DERIVATIVE_LAYOUT_POLICY;
- mixed exact-font/fallback-font choices have explicit precedence or text tiers;
- source availability is PROCESSABLE, or the workflow is explicitly in `SOURCE_ACQUISITION`.

Classify:
CANVA_INTAKE_SUBFIELD_UNRESOLVED
CANVA_PRIMARY_MASTER_AMBIGUOUS
CANVA_CUSTOM_SIZE_UNRESOLVED
CANVA_MULTI_RATIO_LOCK_CONFLICT
CANVA_FONT_POLICY_CONFLICT
CANVA_SOURCE_NOT_PROCESSED.

Opening an upload/source-selection widget is not evidence that conversion or editable reconstruction has completed.

### Stage C0 — Canvas integrity
Verify exact intended canvas pixel size/aspect, orientation and page count. Fail if the reconstructed Canva page is resized, cropped, padded or reflowed without approval.

### Stage C1 — Element inventory
Compare source/master against reconstructed design. Track every required semantic element:
text/data
main images/views
background
logo/icons
lines/dimensions
shapes/panels
effects.
Status each: PRESENT / MISSING / MERGED / DAMAGED / EXTRA / UNKNOWN.
Any missing critical element blocks PASS.

### Stage C2 — Geometry and bounds
For critical elements compare relative X/Y/W/H, crop, anchor, rotation, spacing and scale against the master. Detect:
CANVA_BOUNDS_DRIFT
CANVA_SCALE_DRIFT
CANVA_CROP_LOSS
CANVA_POSITION_DRIFT
CANVA_STRETCH_DISTORTION.
A correct page size does not compensate for wrong object geometry.

### Stage C3 — Text/font
Verify exact wording, LIVE_TEXT where required, line breaks, font family/style when resolvable, size/weight/alignment, Thai vowels/tones/marks and no OCR corruption.
Classify:
LIVE_TEXT_MATCH
LIVE_TEXT_FONT_SUBSTITUTED
OCR_TEXT_ERROR
TEXT_RASTERIZED
TEXT_MISSING.
Font substitution must be disclosed; missing/corrupt critical text fails.

### Stage C4 — Raster/vector/background integrity
Check that photographic elements remain visually complete; logos/icons/lines are vector/live when required; background inpainting has no holes, duplicated fragments or contaminated edges; separable effects remain separate when required.

### Stage C5 — Overlap reconstruction
Inspect previously occluded boundaries and shadow/contact regions. AI reconstruction behind overlapping objects is synthesized evidence and must not be treated as verified hidden content. Visible tears, halos, holes or object truncation fail.

### Stage C6 — Editability test
Select/move/resize representative critical elements without altering unrelated regions where runtime permits. Confirm text editing, image replacement and background independence match the declared editability class.

### Stage C7 — Final comparison
Compare source/master vs Canva preview after reconstruction. PASS only when canvas, critical inventory, geometry, text/font policy, crop and visible quality remain within the master contract. If Magic Layers produced drift, repair locally or rebuild the affected element rather than accepting the AI reconstruction as authority.


## Preservation-First Edit QA Gate (CANDIDATE)
Trigger for selective recolor, background removal/alpha extraction, strict portrait enhancement and large-format print preparation.

### P0 — `/edit-photo` people-removal QA (CANDIDATE)
Trigger whenever the requested photo edit removes all people or removes selected people while retaining a specified person.

Verify against the task contract and source:
- `PEOPLE_TO_REMOVE`: every intended person is gone; no face, limb, clothing fragment, reflection, or human-shaped residue remains;
- `PEOPLE_TO_KEEP`: every requested person remains, with face/identity, hair, body proportions, pose, clothing, accessories, and held objects intact within the runtime's visible fidelity;
- held-object continuity: hands, grip/contact, object outline, and important visible contents remain coherent;
- scene lock: original architectural/landscape landmarks, signs, ground, offerings/props, vegetation, and sky remain recognizable and are not redesigned;
- occlusion fill: only removal regions and their necessary dependency halo are reconstructed; perspective, scale, light, material, texture, shadows, and depth of field fit adjacent evidence;
- frame lock: camera angle, composition, crop, and aspect ratio remain unchanged unless authorized;
- artifact integrity: no seams, duplicated/melted textures, accidental object removal/addition, or unrequested text change.

Hard failures: a requested kept person/object is missing or materially changed; requested people remain; any critical human fragments remain after an all-people removal; a protected landmark or crop materially drifts; or the edit silently redesigns the scene. Classify `PEOPLE_INVENTORY_MISMATCH`, `KEPT_SUBJECT_DRIFT`, `HELD_OBJECT_DRIFT`, `SCENE_RECONSTRUCTION_DRIFT`, `INPAINT_SEAM`, `HUMAN_FRAGMENT`, or `FRAME_DRIFT`. Preserve passing regions during any local repair. If generative reconstruction prevents exact pixel preservation, report the result as derived and describe the limitation.

### P1 — Delta integrity
Compare before/after and classify visible change:
`EXPECTED_CHANGED / ALLOWED_CHANGED / UNEXPECTED_CHANGED / PROTECTED_CHANGED / UNCHANGED`.
Any critical `PROTECTED_CHANGED` blocks PASS. For an edit-only request, redesign of shape, crop, object count, text or layout is a regression even when visually attractive.

### P2 — Selective recolor QA
Verify:
- target color/region changed to requested family;
- non-target colors remain within the task tolerance;
- highlight/shadow/specular structure remains coherent;
- material depth and gradients are not flattened;
- no red/yellow/old-color fringe survives on recolored edges unless part of protected lighting;
- no new shape, missing ribbon, altered ornament, crop or layout drift.
Classify defects: `RECOLOR_SCOPE_LEAK`, `PROTECTED_COLOR_SHIFT`, `LUMINANCE_DRIFT`, `MATERIAL_FLATTENING`, `COLOR_FRINGE`, `GEOMETRY_DRIFT`.

### P3 — Transparent alpha QA
Inspect the actual alpha channel on contrasting light and dark check backgrounds. Verify:
foreground completeness
edge smoothness
no clipped fine detail
no unintended transparent holes/islands
no matte/color spill fringe
no black/white/checkerboard baked into transparent area
intentional glow/shadow matches declared ALPHA_POLICY.

Classify: `ALPHA_MISSING`, `ALPHA_HOLE`, `EDGE_JAGGED`, `EDGE_OVERFEATHERED`, `COLOR_SPILL`, `MATTE_FRINGE`, `FOREGROUND_TRUNCATED`, `UNWANTED_GLOW_RETAINED`, `INTENDED_GLOW_LOST`.

### P4 — Identity / uniform / regalia QA
For strict enhancement of a real-person portrait compare facial landmarks, head shape, expression, hairline, ears, skin features, shoulder geometry, sash, epaulettes, medals, ribbons, badges and major insignia against the authoritative source.
If unreadable source detail has been replaced by plausible but different decoration, classify `SYNTHETIC_REGALIA_DRIFT`; if facial structure changes, classify `IDENTITY_DRIFT`. Either blocks strict-preservation PASS.

### P5 — Large-format print QA
Verify physical target size, target aspect ratio, actual pixel dimensions, effective PPI, source-to-output scaling factor, crop/outpaint/rebuild policy, bleed/safe area where required, color-profile status, text/logo vector/live status where applicable, and artifact integrity at representative print scale.

Hard failures include:
- only changing PPI metadata while actual pixels remain insufficient for the accepted print contract;
- stretching protected content to match physical ratio;
- claiming NATIVE_DETAIL for synthetic/upscaled detail;
- critical text/logo soft or rasterized when vector/live was required;
- output dimensions or ratio not matching the production contract.

Use status `PRINT_READY`, `PRINT_READY_WITH_LIMITATIONS`, `NOT_PRINT_READY`, or `BLOCKED`, with REQUESTED / ACTUAL / VERIFIED / LIMITATION evidence.


### P6 — `/edit-photo` identity-locked body reshaping QA (CANDIDATE)
Trigger when an edit changes a person's body shape, including a requested silhouette change, alone or combined with bystander removal.

Check:
- `BODY_TARGET`: only requested body zones changed; the silhouette is visibly slimmer when requested and remains anatomically plausible, proportional, and consistent with pose and perspective;
- `FACE_IDENTITY_LOCK`: facial structure, feature spacing, expression, hairline/hairstyle, and recognizable details still match the source;
- `WARDROBE_LOCK`: garment type, cut, length, pattern/color, seams, pockets, accessories, and signature details remain consistent with the source; fit may adapt naturally to the edited shape;
- `POSE_AND_CONTACT_LOCK`: limb connections, hand/rail or prop contact, footwear, shadows, and balance remain coherent;
- `SCENE_AND_FRAME_LOCK`: background geometry, camera viewpoint, crop, and aspect remain within task tolerance;
- `DELTA_SCOPE`: classify the requested body silhouette as `EXPECTED_CHANGED`, identity/wardrobe/pose/scene as `PROTECTED`, and only necessary occlusion/fit edges as `DEPENDENCY_HALO`.

Hard failures: obvious identity/face drift, changed or substituted clothing design/details, unnatural body anatomy, broken pose/contact, or unrequested scene/frame drift. Classify `IDENTITY_DRIFT`, `WARDROBE_DRIFT`, `BODY_SHAPE_UNNATURAL`, `POSE_CONTACT_DRIFT`, or `SCENE_FRAME_DRIFT`. If face or wardrobe drift is localized, repair from the original source while protecting accepted body and scene edits, then rerun delta and global critical QA. If a repair cannot bring a critical lock back within visible fidelity, report PARTIAL/derived and do not mark PASS.
