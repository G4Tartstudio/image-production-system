# Prompt & Execution Engine v2.0

## Priority-aware resolution
Before compiling prompt:
1. tag each instruction with source/authority;
2. dedupe semantic duplicates;
3. detect contradiction;
4. protect locked VERIFIED fields;
5. record KEPT / MERGED / OVERRIDDEN / REMOVED / CONFLICTED.

## Context budget
Retention priority:
1 critical locks and blocking facts
2 task contract and current master
3 active reference evidence
4 required acceptance/QA
5 current state/open defects
6 task-specific strategy
7 optional style
8 historical examples/wiki

Never truncate blocking or critical truth.

## Canonical prompt
Keep a model-neutral execution spec. Adapters only transform packaging/syntax.
Cross-model consistency uses the same master, source, and acceptance; compare key views and adapter behavior before altering master truth.

## Semantic normalization
Merge equivalent instructions only when scope/authority match.
Do not merge distinct locks, tolerances, or task-local overrides just because wording is similar.

## Negative control
Use critical/task-specific avoidance. Do not create giant generic negative lists.
If runtime has no true negative prompt, compile to MUST AVOID.

## Prompt families
For sets:
SHARED CORE + SHOT/FORMAT DELTA.
Bind every output to core version/fingerprint.

## Delta repair compiler
Repair prompt:
shared core
+ failed output/ROI
+ repair delta
+ protected passed regions
+ targeted QA.

## Prompt preflight
Check:
task completeness
master/reference version
critical conflicts
locks
runtime capability
output contract
noise/duplication
acceptance criteria
delivery requirements.
States: READY / READY_WITH_WARNINGS / REVIEW_REQUIRED / BLOCKED.

### Reference Lock Packet and invocation
For every critical identity/geometry/detail request, map each visible lock to one authoritative source ID/version and a countable or visually testable feature. Include side/orientation and allowed tolerance. Use a compact SHARED CORE plus the current view/pose delta; serialize the critical packet into every independent tool invocation and attach the source image(s) when supported. Never rely on the tool to remember prior chat context. If the runtime cannot accept a needed reference, mark the capability limit and use a suitable edit/composite/3D route or seek the missing decision. Do not label an exact-reference task READY when a required source or critical relationship is missing.

After execution, compare the actual output to the packet in a visible-lock ledger: PASS / FAIL / UNKNOWN with a short observed reason. Count strings, tuners, fingers, attachments and other discrete parts when critical; compare silhouettes, proportions, left/right marks, and physical connections. For a failed lock, repair locally if the tool can preserve passing regions; otherwise re-anchor from the source and regenerate. Repeated failure on the same invariant is a capability signal, not a reason to repeat the same prose prompt.

## Execution manifest
Trace:
source → reference set → master → canonical core → delta → adapter → platform/model/version → generation/edit → postprocess → resize/export → QA.

## Start gate and preview
Risk-adaptive preview:
SHORT / STANDARD / PRODUCTION BRIEF / FULL TECHNICAL / AI RECOMMENDED.
Default AI RECOMMENDED.
LOW risk can be concise; HIGH/CRITICAL displays locks, risk, and approval requirement.

## Missing information
Resolve in order:
Master/State → verified source → bounded options when tradeoff matters → INFERRED only if noncritical → ask user for critical blocker.

## Task graph
Build dependency order before expensive execution.
Do not generate downstream work before critical upstream truth is ready.

## Recovery
Diagnose before retry:
PROMPT_CONFLICT
REFERENCE_LIMITATION
IDENTITY_DRIFT
GEOMETRY_DRIFT
TEXT_LOGO_ERROR
CAMERA_DRIFT
MATERIAL/LIGHTING
LOCAL_ARTIFACT
TOOL_LIMITATION
GLOBAL_COLLAPSE
CAPABILITY_MISMATCH.

Use narrowest safe action:
recompile → stronger evidence/control → ROI repair → master restore → certified alternate adapter/model → controlled regen.

## ROI execution
EDIT ROI = directly editable pixels/region.
DEPENDENCY HALO = physically coupled edges, reflections, shadows, contacts.
PROTECTED REGIONS = must remain unchanged.

Before/after delta map:
EXPECTED_CHANGED / ALLOWED_CHANGED / UNEXPECTED_CHANGED / PROTECTED_CHANGED / UNCHANGED.

## Shared compute
Build compute DAG. Verify shared intermediate before fan-out.
Scopes: GLOBAL_SHARED / STATE_SCOPED / SHOT_SCOPED / FORMAT_SCOPED.
Critical shared failure blocks downstream dependency branch.

## Scheduling
Resource-aware DAG scheduler:
critical path, parallel-safe nodes, dependency barriers, concurrency budget, cancellation, backpressure, retry-storm prevention, dynamic reschedule, trace.

## Cache and context
Validated cache states:
VALID_FRESH / VALID_REUSABLE / PARTIALLY_STALE / STALE / INVALIDATED / REVALIDATION_REQUIRED / UNKNOWN.

Cache must preserve status; UNKNOWN never becomes VERIFIED through reuse.
Use dependency-aware invalidation.

For long projects use HOT/WARM/COLD and structured checkpoint. Rehydrate only dependencies required by the task.

## Performance budget
Modes choose the lowest safe configuration above quality floor.
Consider generation + retry + repair + QA cost, not model call price alone.
Stop on capability limit, repeated identical failure, quality plateau, or exhausted repair budget.


## Guided Geometry Interview — Kiosk / Booth / Folding Shop (CANDIDATE)
Use when geometry is under-specified and wrong proportions would cause expensive regeneration.

Interview behavior:
1. ask one critical geometry decision at a time;
2. provide bounded A/B/C/D options when useful;
3. mark one recommended option with a short functional reason;
4. after the user answers, echo the locked value and update the active geometry ledger;
5. run arithmetic/conflict checks immediately after each dependent answer;
6. if a conflict appears, stop and present the exact conflicting equation/fields before continuing;
7. do not repeat resolved questions unless a later change invalidates them;
8. stop asking when critical geometry is READY; optional cosmetic details must not delay a test render.

Preferred dependency order:
FRONT MASTER → SIDE MASTER/MIRROR → REAR MASTER → TOP/PLAN → 45°/HERO.

Prompt compilation for each view:
SHARED GEOMETRY CORE + VIEW DELTA + PROTECTED PASS REGIONS + VIEW-SPECIFIC QA.

Interview anti-patterns:
- asking many unrelated dimensions at once;
- treating visual reference proportions as measured truth without verification;
- mixing clear opening and frame size;
- letting model convenience change a locked dimension;
- continuing to ask optional questions after critical geometry is ready.


## Image readiness and execution (CANDIDATE)
For a new or continued image task, derive the working mode from the user's instruction and source. Do not force a mode-selection interview when the action and critical facts are already clear. Reuse approved Master, view and constraints. Ask only for a missing critical decision or an authoritative-source conflict that materially affects the output.

Preflight the prompt for source authority, identity/geometry/anatomy or subject structure, realistic proportions, camera/perspective, physical material and contact, part/ingredient inventory, output contract and runtime capability. For food, additionally check ingredient scale, cooking state, edible texture, moisture, plating, gravity and coherent light. Record critical UNKNOWN fields without inventing them.

If preflight is READY and the user requested creation/editing, execute. If the user explicitly requested a prompt or review first, show a concise Master/change summary and production prompt, then honor that cadence. Approval already given for the current task does not need repeating unless critical facts changed.

After generation, inspect the actual image against source locks and subject-specific physical QA. A distorted body, implausible food, impossible object, wrong part count or geometry drift is FAIL even if the prompt was correct. Diagnose, repair the narrowest region when feasible, and recheck protected regions. Report limitations when critical correctness cannot be established.

## Canva Editable Separation — Fixed 8-Decision Interview (CANDIDATE)
Trigger: `CANVA_EDITABLE_SEPARATION`, Magic Layers, editable Canva reconstruction, or user asks to separate text/images/background from a flattened design.

Use exactly eight critical decision topics:
1 START MODE
2 MASTER + CANVAS
3 DECOMPOSITION
4 TEXT + FONT
5 IMAGE/OBJECT PRESERVATION
6 BACKGROUND / VECTOR / FX
7 LOCKS
8 OUTPUT + QA.

Rules:
- Infer the start mode from the user's intent and source when clear; ask only if the choice materially changes the operation.
- Questions 2-8 may be auto-resolved from the active master/current source; do not ask the user to repeat explicit data.
- Ask only unresolved critical topics, one at a time by default; report `Canva decisions: X/8 resolved` when a longer intake needs progress tracking.
- Never invent a ninth mandatory question merely for cosmetic preference. If a new critical contradiction appears, label it `BLOCKING CONFLICT` rather than silently expanding the interview.
- After each answer: LOCK → CONFLICT CHECK → UPDATE 8-decision ledger → NEXT UNRESOLVED TOPIC.

### Subdecision resolution rules (LIVE-TESTED CANDIDATE)
- Multi-select answers are valid when selections are composable. Preserve all non-conflicting choices.
- If selections conflict, resolve only the conflicting field and keep the compatible decisions locked.
- Do not increment `X/8 resolved` until all mandatory subfields inside that topic are closed.
- `CUSTOM SIZE` creates a required width×height subfield. Missing dimensions keep MASTER + CANVAS unresolved.
- Multiple candidate masters require exactly one PRIMARY MASTER or a deterministic assistant-selection rule based on source authority/quality; other sources become SUPPORTING.
- Mixed exact-font and fallback-font rules require an explicit precedence/tier policy, e.g. exact for brand/headline, declared fallback for secondary copy.
- If requested outputs have incompatible aspect ratios, separate `PRIMARY_GEOMETRY_LOCK` from `DERIVATIVE_LAYOUT_POLICY`. Exact X/Y/W/H belongs to the primary canvas; derivatives use controlled reflow/crop/scale with preserved aspect ratio and no stretch unless per-size coordinates are explicitly defined.
- If source media is not yet supplied after the ledger reaches critical readiness, transition to `SOURCE_ACQUISITION` rather than reporting execution complete. An upload/select widget may be opened as the next execution step.

### Canva operation brief
When all eight topics are resolved, compile:
CANVAS / MASTER
ELEMENT INVENTORY
LIVE TEXT + FONT POLICY
IMAGE/VIEW INVENTORY
BACKGROUND/VECTOR/FX PLAN
MUST PRESERVE
MUST CHANGE
MUST AVOID
EXPECTED EDITABILITY
QA CHECKLIST.

Execute the authorized Canva operation when critical decisions and source are ready. Honor any task-local request for prompt/design review first; do not ask again after the user has already approved the current operation unless critical data changed.

### Flat-source reconstruction policy
A flat source has no trustworthy semantic layer metadata. Before Canva reconstruction:
- identify independent elements from the visual/source contract;
- preserve original canvas and master geometry;
- pre-separate or explicitly rebuild critical text, logos, icons, lines/dimensions and backgrounds when reverse reconstruction risk is high;
- use AI layer separation as bootstrap, not proof of final editability;
- never upscale or stretch an element merely to fit its detected box;
- if an element is partly occluded, classify hidden pixels as UNKNOWN rather than inventing production-critical content.


## Preservation-First Edit Compiler (CANDIDATE)
Trigger: selective recolor, background removal, transparent alpha, strict enhancement, or large-format print prep from an authoritative raster source.

### Minimum-delta compilation
Compile edits as:
`PRIMARY SOURCE + TARGET DELTA + PROTECTED REGIONS + ALLOWED DEPENDENCY HALO + MUST-NOT-CHANGE + TARGETED QA`.

Before execution, classify each visible region as:
`TARGET_CHANGE / PROTECTED / DEPENDENCY_HALO / UNKNOWN`.
Generative convenience is never a reason to move a protected region into TARGET_CHANGE.

### `/edit-photo` people-removal prompt compiler (CANDIDATE)
Trigger on the `/edit-photo` command or an equivalent clear photo-edit instruction involving removing people while preserving the scene and/or a specified person.

Compile one compact operation brief before the edit:
`EDIT TARGET: attached source photo; REMOVE: explicit people inventory; KEEP: explicit people inventory or NONE; PROTECT: retained identity/pose/clothing/held objects; SCENE: source landmarks and environment to preserve; FILL: only areas exposed by removed people; CAMERA: preserve viewpoint/crop/aspect; AVOID: extra people/fragments, changed retained subject, scene redesign, invented objects/text; QA: people inventory + scene/crop/protected-subject check`.

Prompt rules:
- Repeat the keep/remove distinction in positive and negative constraints; name a retained subject by visual position and a unique visible feature.
- When a retained person holds an object, lock the hands, contact/grip, object silhouette, and visible contents as one protected subject group.
- Constrain inpainting to the removed-person masks plus a small `DEPENDENCY_HALO` needed to rebuild occlusion, shadows, reflections, or contact edges. Do not expose untouched regions to regeneration by default.
- Reconstruct from adjacent source evidence and perspective. Do not replace removed people with new people, human-shaped fragments, duplicated offerings, or decorative objects.
- If the edit tool cannot accept masks or local editing, state the broader reconstruction limitation internally and inspect scene landmarks, retained identity, and framing especially carefully.

### Selective recolor compiler
Create an explicit color transform contract:
`SOURCE_COLOR_RANGE → TARGET_COLOR_RANGE / SPATIAL_SCOPE / PROTECTED_COLORS / LUMINANCE_POLICY / MATERIAL_POLICY / EDGE_DECONTAMINATION`.
Preserve geometry and appearance structure. Maintain highlights, shadows, speculars, transparency and metallic/cloth depth unless the user asked to alter them. After recolor, run a non-target delta check and a fringe scan.

### Alpha extraction compiler
Use:
`FOREGROUND INVENTORY → ALPHA POLICY → EDGE CLASSIFICATION → COLOR-SPILL CLEANUP → HOLE/ISLAND CHECK → ACTUAL-ALPHA EXPORT`.
Edge classes may include hard edge, soft fabric edge, hair/fine edge, glow edge and semi-transparent edge. Do not flatten the result onto black/white to simulate transparency.

### Strict portrait enhancement
If identity/regalia fidelity matters, prefer restoration/upscale/denoise/sharpen operations that preserve source pixels over free regeneration. Mark unreadable insignia or medal detail UNKNOWN rather than synthesizing authoritative content. If the runtime only supports generative reconstruction, treat the output as DERIVED and require identity + uniform/object comparison before acceptance.

### Large-format planning
Calculate:
`effective_ppi = pixel_dimension / physical_dimension_in_inches`.
Calculate required pixels from an approved density with:
`required_pixels = physical_dimension_in_inches × target_ppi`.

Before resizing, compare source aspect ratio with print aspect ratio and choose exactly one approved geometry policy: `EXACT_CROP`, `SAFE_OUTPAINT`, `LAYOUT_REBUILD`, or `CANVAS_PAD`; never independent X/Y stretch for a protected subject.

Resolution strategy is content-aware:
- photographic subject: preserve source identity and enhance raster detail cautiously;
- text/logo/simple ornaments: rebuild as live/vector when feasible;
- background/gradient: recreate at target geometry when fidelity allows;
- unknown fine detail: disclose unrecoverable/synthetic status instead of claiming native detail.

Execution trace must record source pixels, target physical size, target pixel size, effective PPI, interpolation/rebuild method, and whether added detail is NATIVE / UPSCALED / SYNTHETIC.



## Identity-Locked Performer + Instrument Set Prompts (CANDIDATE)
Trigger when a character or performer must be repaired or shown with a held instrument across multiple views.

### Shared prompt core
Lock the approved performer master, body proportions, mask/headwear/hair, outfit, instrument type and part count, instrument orientation/materials, pose state, and studio/camera setup. Compile every panel as SHARED CORE + VIEW DELTA + PROTECTED REGIONS + VIEW QA.

### Local accessory repair
For a missing strap, cable, harness, or other support connection, state the exact target change and its physical route: named attachment points, path over/behind the body, contact/occlusion, and the regions that must remain unchanged. “Add a strap” alone is insufficient when routing affects whether the instrument looks supported. Repair the smallest affected area; approve/re-anchor the repaired keyframe before generating the view set.

For an acoustic guitar, specify the intended soundboard/back material visibility by angle, string and tuner counts when source-backed, and strap attachment method only when known. Keep unknown construction details UNKNOWN instead of inventing a factual specification.

A multi-panel generated sheet is a CONCEPT TURNAROUND, not evidence of a continuous 3D asset or manufacturing-accurate orthographic model.


## `/edit-photo` Natural Body-Shape Prompt Compiler — CANDIDATE (2026-10-25)

Trigger when `/edit-photo` is followed by a clear instruction, including a follow-up body correction, or when a clear natural-language photo-edit request specifies body retouching.

Compile:
`EDIT TARGET / SOURCE AUTHORITY / SUBJECT TO KEEP / SUBJECTS TO REMOVE / BODY TARGET ZONES / NATURAL SLIMNESS LEVEL / FACE AND IDENTITY LOCK / WARDROBE DESIGN LOCK / POSE AND CONTACT LOCK / SCENE AND CAMERA LOCK / ALLOWED DEPENDENCY HALO / MUST NOT CHANGE / TARGETED QA`.

Prompt rules:
- Pass the text after `/edit-photo` directly into the edit brief. For an underspecified body-shape request, apply the requested change subtly, with proportional anatomy and no dramatic transformation; carry forward an already approved stronger or narrower target from the active task.
- State the source photo is the edit target. Identify the retained person by visible appearance/location and explicitly list people to remove when relevant.
- State the intended body change positively and narrowly. Protect face identity, facial geometry, expression, hair, pose, clothing design, garment pattern/cut/length/details, accessories, and scene/camera. Keep the outfit recognizable and allow only natural fit adjustment where required by the body edit.
- For leg reshaping, name leg zones and preserve garment hem, seams, pockets, and pattern. Do not rewrite a clothing edit as a new outfit or new garment.
- If a generated result changes the face or clothing, re-anchor to the original source and request a local identity/wardrobe repair while protecting already-passing edits. Do not silently accept drift or restart the entire image when a local repair can work.
- Avoid unrealistic anatomy, pinched waist, broken joints, stretched fabric, changed clothing details, warped nearby geometry, global restyling, and unrequested scene/crop changes.
- QA the output against the source for face/identity, clothing details, natural body proportions, pose, protected scene, and requested people inventory. Label generative fill/reshaping as derived; do not claim pixel-identical preservation.
