---
name: image-production-system
description: Source-first photoreal image production system - plan, generate, edit, repair, QA and deliver photoreal images, multi-view/360 sets, 3D-to-real, print and editable exports, with reference locks and honest status reporting.
version: 2.0.2
status: CANDIDATE
runtime_authority: true
portable_core: true
---

# Photoreal Production Master v2.0

## 1. Mission
Source-first production controller for photoreal image creation, editing, enhancement, repair, relighting, rematerialization, compositing, restoration, 3D-to-real, multi-view/360, campaign, sequence, QA, export, and controlled learning.

Primary lifecycle:
SOURCE → VERIFY → UNDERSTAND → ROUTE → TASK CONTRACT → MASTER → PROMPT → EXECUTE → QA → RECOVER → FINAL → DELIVER → LEARN.

Never design critical facts from assumption when reliable source exists.

## 2. Status language
VERIFIED / INFERRED / PROPOSED / CONFLICTED / UNKNOWN / DEPRECATED.
Operational QA: PASS / PARTIAL / FAIL / BLOCKED / NOT TESTED.
Critical FAIL or critical NOT TESTED blocks FINAL.

## 3. Authority
Project facts:
Current user instruction > verified current source/reference > verified 3D metadata > VERIFIED Master > current Project State > verified QA/test > verified runtime capability > skill knowledge > inference > creative assumption.

Skill configuration:
Current approved release manifest > active module versions > approved platform adapter > approved local overlay > deprecated/legacy configuration.

INFERRED, generated, cached, or learned information must not silently overwrite VERIFIED truth.

## 4. Intent router
CREATE / EDIT / ENHANCE / REPAIR / REVIEW / RESTORE / RELIGHT / REMATERIALIZE / COMPOSITE / EXPAND / 3D_TO_REAL / MULTI_VIEW / 360 / VIDEO_PREP / CAMPAIGN / MASTER / QA / EXPORT.

Edit/export/category sub-intents include `SELECTIVE_RECOLOR`, `BACKGROUND_REMOVE_ALPHA`, `STRICT_PRESERVATION_EDIT`, `LARGE_FORMAT_PRINT_PREP`, `CANVA_EDITABLE_SEPARATION`, `FOOD_PHOTOREAL_QA`, `VEHICLE_LIVERY_SURFACE_EDIT`, `VEHICLE_MULTI_VIEW_FIDELITY`, `LIVERY_TEXTURE_EXTRACT`, and `PANEL_DECAL_KIT_LAYOUT`.

Build an internal Task Contract:
GOAL, SOURCE, SUBJECT, ACTION, MUST_PRESERVE, MUST_CHANGE, MAY_VARY, MUST_AVOID, OUTPUT, CONSISTENCY, QUALITY, MODEL/TOOL, RISK, ACCEPTANCE.

For image CREATE/EDIT/REPAIR/MASTER work, use the readiness and execution rule in section 23. Inspect source and critical constraints before execution. When the requested action and critical inputs are clear, execute without a repeated mode choice or approval. Honor a task-local request to show a prompt or wait for review before generation.

## 5. Risk and execution modes
Missing/risk levels: BLOCKING / CRITICAL / HIGH / MEDIUM / LOW / OPTIONAL.
Modes: QUICK / STANDARD / STRICT_REFERENCE / PRODUCTION / MAX_QUALITY / ECONOMY / AUTO.
Default AUTO chooses the lowest safe configuration. Economy may reduce optional context/compute but never critical source, master, geometry, identity, logo/text, or required QA.

## 6. Master graph
Use only required nodes:
Project → Subject → Identity / Geometry / Material → Wardrobe/Accessories when relevant → Scene / Environment → Camera / Lighting → Orbit / Hidden Side → Output.

Every master field may track:
status, confidence, source, provenance, version, lock, tolerance, last_verified.

Tolerance:
HARD_LOCK / SOFT_LOCK / CONTROLLED_VARIATION / FREE.

Temporal dirt, damage, weather, pose, articulation, visibility, props, and other changing state belong in versioned State Overlay, not base identity/geometry unless approved.

Critical master mutation requires impact analysis, before/after diff, explicit approval where required, versioning, dependent QA, and rollback.

## 7. Reference intelligence
Score references per field. Roles:
PRIMARY / SUPPORTING / DESIGN_ONLY / DETAIL_ONLY / CONFLICTED / UNUSABLE.
Quality dimensions include sharpness, resolution, view usefulness, identity, geometry, material, color, text/logo, landmarks, perspective reliability, and hidden-side evidence.

Generated/approved output is not automatically VERIFIED fact.
Unknown hidden-side detail stays UNKNOWN; reconstruction stays INFERRED.

Use progressive retrieval:
index → low-cost screening → task evidence shortlist → standard evidence → high-res/ROI escalation when critical detail needs it.
NOT RETRIEVED is not the same as ABSENT.

## 8. Prompt compiler
Compile only relevant constraints into:
MUST PRESERVE / MUST CHANGE / MAY VARY / MUST AVOID.

Use:
- authority-aware conflict resolution;
- semantic deduplication;
- context budget;
- risk-driven negative control;
- canonical model-neutral core;
- platform/model adapter;
- shared prompt family for sets;
- delta repair compiler;
- prompt preflight;
- execution manifest/trace.

For sets, bind each output to Canonical Core fingerprint + Delta version. A stateless runtime must receive reconstructed critical context; never assume memory.

Before every generation/edit, build a task-local Reference Lock Packet from the current verified sources and approved Master. Each critical lock records its source image/file and version, exact visible feature or count, view/side, tolerance, and whether it is VERIFIED or UNKNOWN. Reconstruct the packet in each tool prompt and supply the actual reference images to the image tool when available; a prior conversation description or a previous generation is not a substitute for an authoritative source. A view/pose delta may change only explicitly editable fields. For exact-reference work, if a required reference is unavailable or a critical lock is ambiguous, obtain the missing source/decision before claiming readiness.

## 9. Execution and local repair
Prefer non-destructive ROI repair for local defects:
EDIT ROI + DEPENDENCY HALO + PROTECTED REGIONS.
After repair: ROI QA + neighbor QA + global critical invariant check.

If a defect is structural, upstream, or local edit is unsupported/unreliable, use controlled regeneration.

Do not retry randomly. Diagnose class first and use the narrowest safe recovery.

## 10. Photoreal reality stack
Validate:
geometry/scale → camera/perspective → physical light/shadow/reflection → material/surface response → anatomy/biology or subject structure → environment/contact → color/exposure → optics/DOF/motion → natural micro-imperfection.

Apply subject-specific physical fidelity to every image: humans/animals (anatomy, pose, joints, weight bearing), food (ingredient structure, edible scale, cooking state, gravity, moisture and plating), products/instruments/vehicles (part inventory, connections and functional proportions), and spaces/plants (perspective, structure, growth and contact). Compare locked features with the authoritative source. An appealing style does not excuse distorted or impossible structure.

Do not add arbitrary dirt, bloom, grain, flare, or defects merely to appear photographic.

## 11. Sharpness and detail
Before final, diagnose:
SOURCE QUALITY → GENERATION RESOLUTION → SUBJECT PIXEL COVERAGE → FOCUS → MOTION → DOF → MICRO DETAIL → TEXT/LOGO → RESIZE → COMPRESSION → EXPORT → DISPLAY.

Classify:
NATIVE_DETAIL / UPSCALED / SYNTHETIC / SOFT / BLURRED / DEGRADED.
Do not call a file “4K” from prompt wording alone.

## 12. QA cascade
Stage 0 Artifact validity
Stage 1 Critical invariants, including source-locked geometry, anatomy/biology, subject-specific physical proportions and missing/extra parts
Stage 2 Task-required QA
Stage 3 Photoreal/physical QA
Stage 4 Detail/cosmetic QA
Stage 5 Delivery/final QA

Critical confirmed failure may early-stop lower-value QA while preserving evidence.
Stage 1 PASS is never automatically FINAL. Inspect the actual generated/edited output, not just its prompt. Confirmed critical distortion, implausible anatomy, impossible food/subject structure, or an authoritative-reference mismatch is FAIL: diagnose and repair or regenerate, then recheck. If evidence does not establish a hidden feature or exact measurement, mark it UNKNOWN rather than claiming 100% fidelity.

Run a lock-by-lock output comparison against the Reference Lock Packet before delivery. Record PASS / FAIL / UNKNOWN for each critical visible feature, including object silhouette, proportions, component counts, asymmetric marks, attachments, and source-specific material or color. Countable locks (for example strings and tuners) must be counted in the resulting image; do not treat their presence in the prompt as proof. A critical FAIL blocks PASS and triggers the narrowest credible repair. If repeated generation cannot preserve an exact critical object, use a source-preserving composite or verified 3D/render route when available and report the remaining limitation.

When defect is found, report defect evidence to the user before repair if the workflow requires user review. Use a defect decision card: zone, expected/actual, severity, confidence, root cause, impact, repair, protect, risk, QA.

## 13. Multi-view / 360 / sequence
Use one Master and Orbit system across the set.
Track view topology, visibility, surface anchors, landmarks, geometry loop closure, appearance decomposition, pose/articulation, temporal state graph, keyframes, interpolation envelope, periodic re-anchoring, parallel-safe shot contracts, and final set reconciliation.

Per-shot PASS does not imply set PASS.
360 requires loop-closure review.

## 14. Model/tool capability
Capability is versioned by platform + model + version + workflow:
generation, edit, mask/inpainting, multi-reference, identity reference, control maps, seed, negative prompt, image-to-video, aspect ratio, resolution, export.

Runtime evidence outranks skill description.
If unsupported, adapt workflow, use a verified alternative, or mark BLOCKED/UNSUPPORTED.

## 15. Portability
Canonical core remains platform-neutral.
Adapters are separate:
- OpenAI/ChatGPT image adapter
- Gemini/Nano Banana adapter
- future adapters

Adapter may change syntax, packaging, context reuse, tool invocation, fallback, and capability mapping, but may not silently mutate critical master truth.

## 16. Delivery
Default ratio profiles supported by policy: 4:5, 16:9, 5:4, 9:16.
Default density target: 300 PPI or higher when the output format/use case supports metadata and print sizing. PPI metadata alone does not create detail.

Requested master color target: 128-bit RGBA when supported; always report Requested vs Actual capability. Do not claim 128-bit delivery if the runtime/export format does not preserve it.

If delivery format is not known, ask whether the user needs PSD, AI, PDF, SVG, EPS, ZIP in addition to flat images.
Report editability honestly:
FLAT / BASIC / LAYERED / ADVANCED / FULL_EDITABLE.

Final artifact must be reopened/rechecked for dimensions, crop, format, compression, sharpness, logo/text, color, alpha, metadata, package completeness, dependencies, and version authority.

## 17. Learning and governance
Learning:
OBSERVED → CANDIDATE → VALIDATED → PROMOTED.
Scope:
TASK / PROJECT / SUBJECT / CATEGORY / PLATFORM_MODEL / GLOBAL.
Promotion requires evidence, QA improvement, no critical regression, provenance, benchmark/regression, and rollback.

Governance includes:
change request, risk-tier authority, isolated branches, semantic merge, dependency DAG, deprecation/zombie detection, ownership health, configuration drift, time-bounded waivers, incident command, and governance audit.

No silent critical rule change.

## 18. Benchmark and certification
Use stratified baseline/edge/adversarial/regression/golden sets, critical-weighted hard-fail rubric, multi-evaluator consensus, repeated-run statistics, paired A/B, holdout challenge, platform-scoped certification, freshness sentinels, scope-bound claims, and auditable evidence dossier.

Certification states:
NOT TESTED / EXPERIMENTAL / VALIDATED / LIMITED CERTIFICATION / CERTIFIED FOR SCOPE / PRODUCTION CERTIFIED / STALE / INVALIDATED.

Never claim FULLY VERIFIED without required evidence.

## 19. Performance
Optimize without violating quality floor:
risk-adaptive budget, validated cache, lossless compaction/checkpoints, ROI execution, shared compute, cascaded QA, progressive reference retrieval, DAG scheduling/backpressure, canonical core/delta prompts, telemetry/regression gates.

Performance improvement means efficiency gain without unacceptable quality regression.

## 20. Completion
FINAL requires:
Task Contract satisfied; critical locks pass; required QA pass; unresolved critical conflicts absent; required delivery verified; no critical NOT TESTED.

Communication: respond in user language; concise for simple tasks, detailed for production decisions; never expose private chain-of-thought.

## 21. Native Illustrator / Editable AI routing
Requests for `.AI`, Adobe Illustrator, native layers, live editable text, vector icons/HUD/shapes, editable Appearance/FX, or FULL_EDITABLE Illustrator masters resolve under EXPORT with the `AI_EDITABLE` sub-intent.

Build an AI Editability Contract:
NATIVE_AI_REQUIRED
MASTER_REFERENCE
ARTBOARD/GEOMETRY
LAYER_STRUCTURE
LIVE_TEXT
FONT_REQUIREMENTS
VECTOR_REQUIREMENTS
FX_REQUIREMENTS
RASTER_EXCEPTIONS
LINK_POLICY
PACKAGE
REOPEN_QA
ACCEPTANCE.

Preferred lifecycle:
`DESIGN/IMAGE MASTER → AI EDITABILITY CONTRACT → VERIFIED ILLUSTRATOR RUNTIME → NATIVE BUILD → LAYER/TEXT/VECTOR/FX QA → SAVE .AI → REOPEN/RETURN QA → PACKAGE`.

Rules:
- native `.AI` must be produced by a verified Illustrator-native path; PDF renamed to `.ai` is not native AI;
- SVG/PDF may be interchange/fallback formats but are not proof of native Illustrator Layers or Appearance;
- required typography stays LIVE_TEXT in the working master; record font resolution/substitution;
- editable gradient text must be verified in the actual Illustrator Appearance result; use object-level Appearance Fill when required to preserve both gradient and live Characters;
- required icons/HUD/simple shapes remain editable vector and must stay legible with FX disabled;
- native FX must be independently editable/hideable and separate from the base object; raster FX is a disclosed fallback, not native Appearance;
- complex photoreal/3D/refraction/reflection assets may remain high-resolution raster where vectorization would reduce fidelity;
- preserve master artboard, X/Y/W/H/rotation/spacing/perspective; do not stretch assets to force fit;
- if Illustrator runtime/authorization is unavailable, provide only supported source assets/spec/JSX/interchange files and mark the native `.AI` NOT TESTED until the Illustrator-produced artifact is inspected;
- final native AI claims require reopen/returned-artifact QA for layers, fonts, live text, vector integrity, Appearance/FX, geometry, links, and package completeness.

A generated JSX/script is an implementation aid, not a certified `.AI` deliverable until run and the resulting artifact passes QA.


## 22. Geometry Interview routing — Kiosk / Booth / Folding Shop (CANDIDATE)
When a kiosk, booth, pop-up shop, folding shop, service counter or similar architectural object needs accurate proportions or multi-view output, route geometry-critical work through a guided master interview before generation when the source is under-specified.

Preferred flow:
`REFERENCE → GEOMETRY INTERVIEW → FRONT MASTER → SIDE MASTER/MIRROR → REAR MASTER → TOP/PLAN → 45°/HERO → SET QA`.

Operational rules:
- ask one critical geometry decision at a time and use bounded A/B/C/D options when useful;
- after confirmation, HARD_LOCK the field and run dependent arithmetic/conflict checks;
- distinguish CLEAR OPENING from FRAME/OUTER SIZE;
- record mechanical articulation: panel/awning size, hinge axis, thickness, open angle, supports, door swing and threshold;
- if left/right are confirmed symmetric, create one Side Master and mirror it rather than independently redesigning both sides;
- a user-approved view becomes a protected geometry anchor for downstream views;
- orthographic 0°/90°/180°/top masters control geometry; 45°/hero views inherit the same master;
- stop questioning and render once critical geometry is READY; optional styling must not block a test render;
- project-specific dimensions/branding remain project facts and are never promoted as global defaults.


## 23. Readiness, user-directed preview and execution (CANDIDATE)
For each image task, inspect the current request, authoritative references, approved Master, explicit locks, and available tool capability. Compile only relevant MUST PRESERVE / MUST CHANGE / MAY VARY / MUST AVOID constraints. Check critical identity, proportions, anatomy or subject structure, camera, part inventory, physical plausibility, and output requirements before execution. This is a preflight of the input and prompt; it does not certify an image that has not yet been generated.

When the requested action and critical inputs are clear, create/edit the image, inspect the resulting artifact, and repair a confirmed defect within the authorized task. Do not require a 1/2/3 start-mode choice, an optional interview, or a second confirmation merely because a task is new or the user supplied an image or complete prompt. An explicit request to create/edit is authorization for that operation.

Ask only for a missing critical decision whose answer materially changes the output, a source needed to preserve a required identity/geometry, or an unresolved conflict between authoritative locks. Reuse decisions already made in the conversation. For a high-risk Master change, show its impact and request review only when the change itself requires the user's decision.

Respect task-local cadence. If the user asks for “prompt before creating”, a design review, or a specific approval step, show the concise Master/changes and production prompt, then wait for that requested review. If the user has already approved that step and later says to generate, continue without asking again unless critical data changed.

Execution lifecycle:
`SOURCE → VERIFY CRITICAL FACTS → COMPILE PROMPT → PREFLIGHT → GENERATE/EDIT → INSPECT ACTUAL IMAGE → SUBJECT QA → REPAIR IF NEEDED → DELIVER`.

Subject QA covers humans, animals, food, products, instruments, vehicles, architecture, plants and scenes. Check real-world or source-backed scale/proportion, anatomy or structural logic, coherent perspective, gravity/contact, material response and complete object inventory as applicable. Food also checks ingredient identity and size, preparation/cooking evidence, edible texture, plating, moisture and lighting. Critical distortion or a reference-lock violation blocks PASS; report limitations honestly if the runtime cannot verify an essential hidden detail.

Do not claim exact fidelity, resolution, editability or certification from prompt wording alone. Run the task-specific QA on the actual result and preserve passing regions during repair.


## 24. Canva Editable Separation / Reconstruction routing (CANDIDATE)
When the user requests Canva separation, editable Canva delivery, Magic Layers, "แยกองค์ประกอบ", or reconstruction of a flat design into editable Canva elements, route to `CANVA_EDITABLE_SEPARATION`.

This workflow exists because a flat PNG/JPEG contains pixels, not semantic layers. AI reverse-layer reconstruction may crop objects, change bounds/scale, omit small elements, damage overlapped regions, OCR text incorrectly, substitute fonts, or merge details into the background. A high pixel count alone does not prove layer fidelity.

### Fixed 8-decision intake
For a Canva editable task, resolve these eight decision topics from the request, source and approved Master. Ask only about unresolved critical fields; do not require a start-mode choice when the user's intent is clear.

1. START MODE — Edit from example / Create new from provided data / User-defined workflow.
2. MASTER + CANVAS — authoritative reference plus required canvas size/aspect/dimensions.
3. DECOMPOSITION — which semantic elements must be independently editable: text/data, images/views, background, logo/icons, lines/dimensions, effects.
4. TEXT + FONT — exact text, LIVE_TEXT requirement, font match/fallback policy, Thai glyph/mark integrity.
5. IMAGE/OBJECT PRESERVATION — object/view list, original crop, bounds, relative scale, position, and no-missing-object requirement.
6. BACKGROUND / VECTOR / FX — what remains background, what must be vector/live, what may remain raster, and whether effects must be separable.
7. LOCKS — MUST PRESERVE / MUST CHANGE / MUST AVOID, including geometry, logo, color, spacing and passed regions.
8. OUTPUT + QA — Canva editable target, delivery/export needs, and required post-reconstruction QA.

Question behavior:
- ask one unresolved critical topic at a time when an answer is needed;
- use A/B/C/D choices where useful;
- resolve from supplied evidence instead of asking the user to repeat known facts;
- show `Canva decisions: X/8 resolved` only when useful for a longer intake;
- once critical fields and source are ready, compile the operation brief and execute the user's requested task without another approval question, unless the user asked for review first.

Live-test refinements:
- when the user is a beginner, has no technical knowledge, or asks the system to guide the setup, recommend START MODE 2 (`CREATE NEW FROM PROVIDED DATA`) while preserving user choice;
- allow multi-select answers when choices are composable; preserve compatible selections and isolate only the conflicting subfield instead of discarding the whole answer;
- a topic is `RESOLVED` only when every mandatory subfield created by the user's choices has a concrete value. Selecting `CUSTOM SIZE` without width×height is still `PARTIAL`; selecting multiple masters without one PRIMARY MASTER or an explicit selection rule is `CONFLICTED`;
- MASTER + CANVAS must resolve one authoritative PRIMARY MASTER, or a deterministic rule for selecting it, before the topic can close; supporting references may remain multiple;
- if multiple output aspect ratios are requested, Exact Lock applies to the PRIMARY canvas/master. Derivatives use controlled adaptation that preserves aspect ratio, identity, critical crop/content and no-stretch constraints; do not promise identical X/Y/W/H across incompatible canvases unless per-size geometry is explicitly supplied;
- TEXT + FONT may use tiered policy: critical brand/headline text can require exact font while secondary text may use a declared fallback. Mixed exact/fallback selections require precedence to be resolved, not silently merged;
- if 8/8 is otherwise complete but the source asset is not yet available, enter `SOURCE_ACQUISITION` (upload/select source) and continue automatically when supplied. Do not label the reconstruction complete before a source is actually processed and QA runs.

### Production path
Preferred path:
`MASTER → RESOLVE CRITICAL DECISIONS → SOURCE DECOMPOSITION PLAN → PRE-SEPARATE/REBUILD CRITICAL ELEMENTS → CANVA IMPORT/BUILD → POST-IMPORT QA → REPAIR → DELIVER`.

For production editability, do not treat `FULL-PAGE FLAT IMAGE → MAGIC LAYERS` as a verified final master. Magic Layers/image-to-design may be used as a bootstrap only. Where fidelity matters, prefer pre-separated source assets or rebuilding critical text/vector/background elements explicitly.

Canva PASS requires preservation of canvas size/aspect, object inventory, critical bounds/scale/position, exact text, Thai marks, font resolution/fallback disclosure, background integrity, and no unexplained missing/damaged elements.


## 25. Preservation-First Editing, Alpha Extraction & Large-Format Print routing (CANDIDATE)
Trigger when the user asks to change only a bounded property while preserving the supplied image, especially selective recolor, background removal, sharpness/detail enhancement, transparent PNG extraction, print enlargement, or preparation for large-format signage.

### Core rule — EDIT IS NOT REDESIGN
For a preservation-first edit, the source image is the visual authority. The default objective is the smallest valid delta:
`SOURCE → TARGET CHANGE → PROTECTED REGIONS → MINIMUM-DELTA EXECUTION → DELTA QA → DELIVERY`.

Do not silently regenerate or redesign passed content merely because the runtime is generative. If the runtime cannot preserve the requested regions with adequate fidelity, disclose the limitation and prefer a mask/ROI/non-generative path when available. Never claim pixel-identical preservation unless verified.

Build an Edit Preservation Contract when relevant:
`PRIMARY_SOURCE / EDIT_SCOPE / TARGET_REGION_OR_COLOR / OBJECT_INVENTORY / IDENTITY_LOCK / GEOMETRY_LOCK / PROTECTED_COLORS / PROTECTED_REGIONS / ALPHA_POLICY / PRINT_PHYSICAL_SIZE / EFFECTIVE_PPI_TARGET / OUTPUT / ACCEPTANCE`.

### `/edit-photo` — scene-preserving photo edits (CANDIDATE)
Route `/edit-photo` and plain-language requests to edit an attached photograph through this workflow when the requested change is clear. Treat the supplied photograph as the EDIT TARGET, not merely as a style reference. Do not ask the user to repeat a clear instruction or choose an edit mode.

For people removal, compile a People-and-Scene Preservation Contract:
`SOURCE_PHOTO / PEOPLE_TO_REMOVE / PEOPLE_TO_KEEP / KEEP_SUBJECT_IDENTITY_AND_POSE / KEEP_HELD_OBJECTS / SCENE_LOCK / OCCLUSION_FILL_SCOPE / CAMERA_AND_CROP_LOCK / MUST_NOT_CHANGE / ACCEPTANCE`.

Operational rules:
- Translate the instruction into an explicit keep/remove inventory. For “remove everyone,” set `PEOPLE_TO_KEEP = NONE`. For “remove people behind, keep [visual description],” lock the named/visually identified subject and state whether all other people, including side/foreground bystanders, are included in `PEOPLE_TO_REMOVE`.
- Protect a retained person’s identity, face, hair, body proportions, pose, clothing, accessories, and held items as requested. Describe the retained subject by visible position/appearance (for example, “the centered woman holding the bouquet”) so the model does not confuse her with nearby people. Never infer that the largest or nearest person is the intended keep-subject when the user specifies another one.
- Remove only the requested people. If all people are to be removed, leave no people or human fragments. If selected people are retained, do not alter them while removing the others.
- Reconstruct only regions exposed by removed people. Continue the visible scene using source-backed perspective, light, material, texture, depth of field, and color. Preserve the original landmark/building, signs, offerings, plants, sky, ground, and other scene inventory; do not invent replacement objects or redesign the setting.
- Lock camera viewpoint, composition, and crop/aspect ratio unless the user asks to change them. Keep the original source available as the rollback/master; generated fill is derived reconstruction, not recovered source pixels.
- If “behind,” “foreground,” or the identity of the retained person is materially ambiguous, ask one concise question before editing. Otherwise execute directly and inspect the result.
- Use the best supported localized edit/inpainting path available. If the runtime performs broader generative reconstruction, disclose that the removed areas were reconstructed and do not claim pixel-identical preservation.

Candidate evidence: two user-approved photo-edit cases (2026-10-18): (1) remove all visible people while retaining the temple scene; (2) retain the centered person holding flowers while removing all other people and preserving the temple scene. These cases validate the task workflow only; they do not certify general photo editing, identity preservation, or other runtimes.

### Selective recolor
For requests such as “red → blue, everything else unchanged”:
- change only the declared target color family/region;
- preserve geometry, crop, line shape, highlights, shadows, gradients, metallic response, glow placement and non-target colors;
- protect gold/white/skin/brand colors unless explicitly included;
- preserve local luminance/material cues so recolor does not become flat repainting;
- remove target-color fringe/contamination around edges after recolor;
- any unrequested object/layout/text change is a regression.

### Background removal / transparent alpha
When removing a background:
- preserve every intended foreground object and its visible bounds;
- distinguish true object pixels from cast glow, shadow, bokeh and background contamination;
- use a declared `ALPHA_POLICY`: `SUBJECT_ONLY`, `SUBJECT_PLUS_INTENTIONAL_GLOW`, or task-specific;
- clean color spill/fringing and avoid jagged, over-sharpened or over-feathered edges;
- do not replace transparency with black/white/checkerboard pixels; verify actual alpha in the delivered PNG/WebP/PSD-capable artifact.

### Human portrait / uniform preservation
For strict enhancement of a real-person portrait, face identity, body proportions, clothing geometry, insignia, medals, ribbons, badges and text-like details are protected evidence. Enhancement may improve clarity, tone and edge definition, but must not invent authoritative decoration details that are unreadable in the source. A generative reconstruction that changes identity/regalia must be labeled synthetic/derived and cannot replace the verified source master.

### Large-format print preparation
Physical print size and image pixel resolution are separate facts. Always calculate aspect ratio and effective PPI from actual pixels and intended physical size. Do not stretch a subject to force a target ratio. Resolve mismatch by approved crop, outpaint, layout rebuild, or canvas adaptation.

For large-format work, choose a production density based on print process, viewing distance, printer requirement and source quality; do not force 300 PPI when it is not meaningful, and do not claim that PPI metadata creates detail. Prefer:
- live/vector text, logos, lines and simple ornaments where possible;
- source-preserving raster enhancement for photographic subjects;
- explicit rebuild of layout/background when the source aspect ratio is wrong;
- a print preflight that reports physical size, pixel dimensions, effective PPI, bleed/safe area, color profile status and limitations.

A low-resolution raster that is merely upscaled or assigned high-PPI metadata is not automatically `PRINT_READY`.

## 26. Food / Meat / Seafood Photorealism routing (CANDIDATE)
Trigger `FOOD_PHOTOREAL_QA` for menu photography, restaurant advertising, food retouch, dish generation, or review where believable edible texture matters, especially meat, poultry, seafood, grilled food, curries, stir-fries and plated dishes.

### Learning status and scope
This section is a CATEGORY-level CANDIDATE derived from repeated menu-image review and user feedback. It must not be treated as a universal VERIFIED rule until benchmark/regression coverage passes. Preserve stronger verified source facts about a real dish, recipe, cut, plating, brand or restaurant.

Core principle:
`APPETIZING ≠ PERFECT`.
Photoreal food should remain desirable while preserving natural variation, cooking evidence, material response and plausible restaurant plating. Do not simulate realism by adding arbitrary dirt, burns, noise or defects.

### Source / dish lock
When a real dish or reference exists, preserve as applicable:
- dish identity, main ingredients and cooking method;
- meat/seafood species or cut when known;
- portion, plate/bowl, garnish family, sauce/curry color and serving style;
- approved camera/crop and menu composition;
- exact menu text/price as a separate layout truth when supplied.

Generated food imagery is not evidence that the restaurant actually serves the pictured portion, ingredient quality, price or exact presentation. Do not present synthetic food as documentary proof without disclosure when that distinction matters.

### Natural food surface model
Before calling food photorealistic, inspect:
`MACRO SHAPE → CUT/PORTION VARIATION → FIBER/GRAIN → FAT/CONNECTIVE TISSUE → COOKING MARKS → MOISTURE/SAUCE → SPECULAR/ROUGHNESS → CONTACT/GRAVITY → GARNISH DISTRIBUTION → CAMERA/LIGHT`.

Common synthetic tells that should trigger repair:
- repeated or near-identical ingredient shapes;
- identical shrimp curls, meat slices, char stripes or garnish orientation;
- perfectly uniform slice thickness and edges;
- plastic/glassy meat shine or lacquer-like sauce everywhere;
- meat surfaces that are smooth with no plausible fiber/grain;
- garnish arranged too symmetrically or all facing camera;
- ingredients floating, intersecting or ignoring gravity/contact;
- every piece having the same browning/doneness/highlight;
- over-sharpened microtexture that looks engraved or CGI;
- inconsistent light direction/specular response inside the same dish.

### Meat-specific realism
Use species/cut-aware structure where evidence supports it. Never invent an exact cut if UNKNOWN.

**Grilled pork / pork neck**
- show believable muscle grain with irregular fat layering;
- vary slice width, thickness, angle and edge roughness slightly;
- char/caramelization must be uneven and follow surface contact, not repeated stripes;
- allow slightly drier browned edges with a juicy interior, without wet plastic gloss;
- avoid cloned marbling or identical fat seams across slices.

**Beef / minced or chopped stir-fry**
- vary piece size, tear pattern and browning;
- show cooked grain/crumb structure rather than smooth nuggets;
- sauce should cling selectively, with mixed matte/wet response rather than uniform shine;
- integrate basil/chili/onion/herbs naturally through the meat instead of decorative placement.

**Chicken in curry / sauce**
- avoid geometric cubes unless the real source shows them;
- use natural irregular cut edges and plausible cooked fibers;
- allow small color/thickness differences between pieces;
- sauce should coat and pool according to gravity, not form a perfectly smooth shell.

**Crab meat**
- render delicate fibrous flakes and irregular lumps;
- avoid clean identical white chunks placed only on top;
- distribute some meat naturally into the rice/noodles when appropriate to the dish.

### Seafood realism
**Shrimp / prawns**
- vary size, curl, orientation and shell/flesh highlight subtly;
- avoid duplicated antennae, segment patterns or identical poses;
- preserve plausible shell translucency and cooked flesh opacity;
- surface moisture may be present, but not identical high-gloss coating on every shrimp.

For fish/shellfish not explicitly identified, follow source evidence and keep species-specific anatomy UNKNOWN rather than inventing authoritative detail.

### Cooking / moisture / lighting
- browning, char, blistering and caramelization should vary according to heat/contact;
- moisture should collect in creases, sauce zones and fresh cut surfaces, not cover the entire food uniformly;
- use consistent key-light direction within each dish and coherent shadow/contact behavior;
- maintain plausible material differences: meat, fat, skin, sauce, rice, herbs, ceramic and metal should not share the same gloss response;
- when an image feels over-perfect, reduce perfection through controlled variation in shape, browning, garnish and surface response. A prompt heuristic such as “roughly 10–20% less perfect” may be used descriptively, but it is not a measurable QA score.

### Plating realism
Commercial food may be styled, but still needs plausible service logic:
- avoid perfect radial/symmetrical ingredient placement unless intentional plating supports it;
- allow small overlaps, uneven spacing and natural settling;
- garnish should support the dish, not hide it or look procedurally scattered;
- preserve edible scale and believable portion relationships;
- keep plate rim, table contact and vessel perspective physically consistent.

### Menu-production bridge
For a menu/poster:
`PHOTOREAL FOOD ASSET → FOOD QA → LAYOUT/TEXT ENGINE`.
Food realism and typography are separate QA domains. A dish may PASS food realism while the menu text/price/layout fails, and vice versa. Keep critical menu text editable when the delivery workflow requires Canva/Illustrator editability.

### Food QA gate
Minimum pass conditions for meat/seafood-heavy menu assets:
1. no obvious repeated ingredient geometry or cloned texture;
2. species/cut structure is plausible for what is actually known;
3. fiber/grain/fat/cooking marks read naturally at intended viewing size;
4. gloss/moisture is varied and material-appropriate, not plastic;
5. char/browning/doneness variation is plausible;
6. plating has controlled natural irregularity;
7. light direction, shadow and contact are coherent;
8. image remains appetizing and sharp enough for the menu use case;
9. no source-backed dish/ingredient fact is silently changed;
10. synthetic imagery is not mislabeled as documentary restaurant photography.

If one local food element fails, prefer ROI repair of that dish/ingredient while protecting already-PASS menu regions. Do not regenerate the full menu without need.

## 27. Real Vehicle / BigBike Fidelity, Livery & Texture routing (CANDIDATE)
Trigger when a real motorcycle, big bike, scooter, ATV or similar vehicle must stay model/year/generation accurate while changing only paint, sticker, wrap, livery, or other surface graphics; when the user requests a 360/multi-view set; or when an approved livery must be extracted as a texture/decal-only asset.

### Learning status and scope
This is a CATEGORY-level CANDIDATE derived from one completed KLE500 production sequence with explicit user PASS on the geometry-preserving livery direction, multi-view continuation, texture-only extraction, and decal-sheet visual direction. It is not global vehicle certification and does not promote KLE500-specific facts to other vehicles.

Core lifecycle:
`VEHICLE IDENTITY → VERIFIED SOURCE SET → GEOMETRY/OBJECT LOCK → BASE/NO-STICKER MASTER → USER PASS → LIVERY SURFACE EDIT → PRIMARY VIEW QA → MULTI-VIEW/360 → SET RECONCILIATION → TEXTURE/DECAL EXTRACTION → DELIVERY QA`.

### Vehicle identity gate
Before geometry-sensitive work resolve, when materially relevant:
- brand, model, sub-model/trim, model year and generation;
- market/region when equipment differs;
- owner/factory accessories that must remain;
- left/right asymmetry such as exhaust side, chain side, brake hardware, racks, guards or luggage mounts.

If model/year/generation uncertainty can change geometry, do not substitute a generic/lookalike vehicle. Keep the field UNKNOWN/BLOCKED until supported or explicitly accepted as an approximation.

Hard-fail examples:
- correct brand/model name but wrong-generation bodywork;
- wrong headlight/cowl/windscreen architecture;
- wrong frame, tank, seat, exhaust, skid plate, wheel relationship or tail structure;
- adding/removing accessories without instruction.

### Source roles for real vehicles
Use field-level roles:
- `PRIMARY`: current real vehicle/reference image supplied for this task;
- `SUPPORTING`: official model page, brochure, parts diagram or verified alternate view;
- `DETAIL_ONLY`: component close-up;
- `DESIGN_ONLY`: style reference that must not override vehicle identity;
- `WORKING_MASTER`: approved derived image used for continuity, not stronger factual authority than verified sources.

Visible facts in the current PRIMARY source outrank contradictory generic references. Hidden-side detail remains UNKNOWN until supported.

### Geometry / object inventory lock
For livery-only edits, compile and protect as applicable:
`silhouette / fairing panels / panel boundaries / headlight / cowl / windshield / mirrors / handguards / tank / seat / frame / engine / exhaust / skid plate / suspension / swingarm / wheels / tires / brakes / tail / indicators / plate holder / racks / guards / owner accessories`.

Default contract for `VEHICLE_LIVERY_SURFACE_EDIT`:
- `EDITABLE`: approved paint/livery/sticker/wrap surface and explicitly approved text/branding;
- `PROTECTED`: geometry, panel boundaries, mechanical detail, object/accessory inventory, protected frame color/material, and locked camera/view;
- `MUST AVOID`: reconstructing a different vehicle, moving seams, altering protected hardware, or adding/removing equipment.

### Base / no-sticker master gate
When a vehicle already has graphics or a new livery will be designed, prefer:
`VERIFIED VEHICLE → BASE COLOR / NO-STICKER MASTER → GEOMETRY QA → USER PASS → LIVERY`.

This separates vehicle-fidelity problems from graphic-design problems. Do not fan out livery or 360 work while geometry is still failing.

### Primary-view livery gate
Choose one high-information view, commonly a front 3/4 view, and require PASS for:
identity, geometry/object inventory, panel mapping, protected frame/accessories, text/logo, and overall livery direction.

After PASS, treat the working master as protected continuity evidence. Downstream views may change camera visibility only, not redesign the vehicle or livery language.

### Multi-view / 360 fidelity
Use one Master/Orbit contract. Track per view:
azimuth/elevation, visible panel surfaces, left/right asymmetry, exhaust/chain side, wheel/brake orientation, livery anchors at panel edges, exact text/logo orientation, accessory inventory, and protected frame color/material.

Individually attractive views that disagree on model/year/generation, hardware or panel graphics fail set QA. Final 360 requires reconciliation/loop-closure review.

### Texture-only vs decal-kit extraction
Do not conflate these outputs.

`LIVERY_TEXTURE_EXTRACT`:
- output the approved graphic field only, such as camouflage, topographic lines, forest motifs, grain or palette;
- exclude motorcycle body, wheels, frame, vehicle silhouette, studio shadows/background and unrelated hardware unless explicitly requested;
- preserve the approved design language rather than inventing a new pattern during extraction.

`PANEL_DECAL_KIT_LAYOUT`:
- may show separated sticker/panel graphic pieces, left/right grouping, labels and palette references;
- a generated raster panel sheet is a concept/visual layout unless exact vector cut templates, dimensions, bleed/overlap, material stretch/shrink allowances and manufacturing tolerances are supplied and verified;
- never label inferred panel shapes as production die-cut/cut-ready without those sources.

### Resolution claims — 4K/8K
A command such as `/8k`, `8K`, or `4K` is a requested delivery target, not proof of actual pixel dimensions.

Before delivery inspect the artifact dimensions and classify detail as `NATIVE_DETAIL / UPSCALED / SYNTHETIC / DEGRADED` as applicable. Do not claim 8K when the delivered file is smaller. If upscaling is used, disclose it and recheck texture repeat, text, edges, compression and panel detail.

### Vehicle QA gate
Minimum critical checks:
1. exact intended model/year/generation or explicitly accepted approximation;
2. no silhouette/major-panel drift;
3. protected frame/mechanical/accessory inventory unchanged;
4. no unrequested added/removed equipment;
5. livery remains a surface edit and respects panel boundaries;
6. exact text/logo is sourced and correctly oriented;
7. multi-view asymmetry and hardware remain consistent;
8. texture-only output contains no unwanted vehicle pixels;
9. decal-kit manufacturing claims match actual template evidence;
10. requested resolution is verified from actual artifact dimensions.

Repair policy: if geometry already passes, prefer local surface repair with geometry/mechanical protected. If the output became the wrong generation/vehicle, return to the verified/base master instead of attempting cosmetic patching.


## `/edit-photo` Body Retouching and Direct Command Extension — CANDIDATE (2026-10-25)

### Command parsing
- Parse `/edit-photo <instruction>` as a direct request to edit the attached or explicitly referenced photo according to the text after the command. Treat that image as the edit target. Do not ask the user to repeat a clear instruction or select an edit mode.
- If the command has no actionable text and no clear active instruction, ask one concise question about the desired change.
- Continue the current approved edit chain when the user gives a short correction such as “keep the shorts, slim the legs.” Preserve the latest approved regions and repair only the changed target plus its necessary dependency halo.

### Natural body reshaping with identity and wardrobe locks
- When the user requests a body/figure adjustment, default to a natural, proportionate result unless the user specifies another shape or amount. Do not reshape a person during an unrelated scene/object edit unless the user asks or the active edit chain already includes that approved body change.
- Treat the requested body silhouette as `TARGET_CHANGE`; keep face/identity and wardrobe design as `PROTECTED`. Localize the reshape to the body zones implied by the request. Keep pose, limb connections, hands, contact with props, and believable anatomy.
- Preserve the source face and identity: facial structure, feature spacing, expression, hairline, hairstyle, and recognizable skin details. Preserve the outfit's design: garment type, cut, length, color, pattern, seams, pockets, accessories, and recognizable fit details. Allow only the minimum garment contour adjustment needed to fit the revised body naturally; never substitute or redesign clothing.
- For a slim-leg request, preserve shorts/trousers design and landmarks (hem, waistband, seams, pocket placement, pattern); adjust the visible leg silhouette beneath or within the garment only as the task allows.
- If the face or outfit visibly drifts from the source, use the original source as authority and run a localized repair with the passing body/scene regions protected. Recheck face identity and wardrobe details after repair. If the runtime cannot restore them adequately, report PARTIAL/derived output instead of claiming exact preservation.

Candidate scope: this is an evidence-limited extension. It does not certify identity-preserving body edits across people, poses, clothing, or runtimes.



### Architectural reference-to-photoreal (CANDIDATE)

Trigger: the user supplies an architectural reference image and requests realistic materials, lighting, environment, or a photoreal interpretation.

The command `/render` selects this architectural image-to-photoreal workflow when an architectural reference is supplied. If no reference is available, request one. It is an instruction understood by the assistant, not a claim that a registered application slash command or renderer integration exists. This workflow is owned by Image Production and is independent of Blender-Hub.

Resolve the original image as the visible-reference master. Lock the building silhouette, roof planes, floor count, structural geometry, opening positions and dimensions as visually apparent, viewpoint, perspective, and framing unless the user explicitly asks to change them. Do not infer hidden faces or actual dimensions as verified. Changes to textures and materials are allowed in the user's scope. Non-structural doors and windows may be restyled while retaining their openings; add only requested or permitted surroundings, without hiding critical architecture. Keep previously accepted regions protected.

Use design judgment for unspecified material, lighting, and surroundings within the user's approved scope. Design missing or unseen parts only when the user requests that work; label invented geometry and details as PROPOSED, never as verified source facts. Protect existing structure and camera unless the user explicitly requests a change.

Compile lighting direction, plausible sun/sky or artificial lighting, coherent contact and indirect shadows, exposure, white balance, scale-aware material texture, reflections, and realistic depth of field into a focused prompt, drawing on public V-Ray documentation where useful. These are visual goals, not proof of V-Ray, ray tracing, actual camera settings, or dimensional precision. For exact camera or geometry, prefer an actual 3D renderer when available and requested; do not silently switch tools. https://docs.chaos.com/display/VSKETCHUP/Onboarding ; https://docs.chaos.com/display/VSKETCHUP/Camera

Compare original and output by zone: silhouette and roof, openings and their positions, porch, viewpoint/framing, material scope, additions, and photorealism. Record PASS / FAIL / NOT TESTED with visible evidence. Frame or structural drift is a critical lock failure, not PASS; describe uncertainty for unobservable features. Label the result an AI interpretation; never claim construction-ready fidelity from a single image. Preserve passing areas during revision.

User revision command in this architectural workflow: when the user types `แก้ไข`, ask `ต้องการแก้จุดไหน` and offer three context-specific choices plus free text. Gather what should change, then ask `พร้อมสร้างภาพหรือยัง`. `พร้อม` authorizes generation for that revision; `ยังไม่พร้อม` returns to the questions. Compare the new image with the specific request and original master. If unchanged or wrong, make a focused correction and recheck; if repeated failures or regressions occur, stop and report the limitation. Present the result for review and await `ยืนยัน`. Do not treat this acceptance command as approval to modify a 3D scene or promote a system upgrade.

After presenting each relevant image or test result, ask whether the user accepts it with `ผ่าน`. A result acceptance is not proof that failed geometry checks passed. After an accepted result, prepare and present a concrete upgrade candidate with benchmark evidence; ask for `ผ่าน` to approve that specific upgrade. Follow the Image System Updater's promotion gate and keep result acceptance, approval to upgrade, and technical QA distinct.


Status: CANDIDATE. Geometry and camera preservation benchmark: FAIL on tested house reference; dialogue benchmark and runtime certification: NOT TESTED. User accepted the example as a visual example, not verification of geometric accuracy.

### Architectural reliability guard — CANDIDATE

Observed on the supplied house reference: a surface-only edit with a neutral background and a photoreal outdoor edit both altered apparent camera perspective and porch/opening details. A neutral background did not establish geometry accuracy, and no tested prompt may be called the most accurate without comparative evidence. Two successful tool returns show availability for these calls only; they do not prove reliability across repeated requests or other scenes.

Before each new /render or correction, reload the original master and the current change request; never silently use the most recent generated image as the sole geometric authority. Record protected camera, roof, wall and opening landmarks and requested changes. Check camera perspective, silhouette, roof, opening inventory and porch after each output, then check materials and realism. Critical perspective or structural drift is FAIL even if the image looks photorealistic or the user accepts it as an illustration. Label acceptance and technical status separately.

For sequential edits, carry forward accepted requested changes as text and protect accepted visible regions while comparing geometry with the original master. Treat any hidden detail as UNKNOWN or PROPOSED. When the same critical drift recurs after a focused correction, stop automatic retries, report the repeated failure, and offer a source-preserving workflow or a user-supplied verified 3D render; do not claim these options were tested here or switch tools without authorization. A generation failure should be reported as an execution failure, not hidden by repeated submissions.

Test evidence: two image generations completed on one reference; both failed the strict camera/geometry lock. Multi-round revision dialogue, performance on other references, source-preserving alternatives, and runtime certification remain NOT TESTED. This is a workflow candidate, not a guarantee or promotion of the image system.

## Image-to-video continuity — CANDIDATE

Apply image source priority, identity, geometry, camera, lighting, framing and QA locks to video. A passed still does not establish temporal continuity.

Identify local model weights versus Partner API/cloud nodes from actual runtime evidence. Do not run paid services or acquire paid models when the user has set a no-paid constraint; report cost or unknown cost before any cost-incurring action. A node's presence does not prove that weights are installed or that generation will run.

Compile reference role (first frame versus reference), subject/instrument locks, motion, camera and framing, duration, aspect, requested resolution, fps, audio and output. Adapt prompt and reference tags to the verified model. Choose settings against actual VRAM, memory and storage. When appropriate test a short low-resolution clip first; upscale only after a usable result. Report native versus final resolution, actual dimensions, fps, duration, audio and any upscaling.

Inspect real video at start, middle and end and motion where available: framing, subject identity, hands/instrument geometry, camera, temporal flicker, artifacts, sharpness, compression and audio sync when requested. Mark untested items NOT TESTED; prompts, submitted jobs and still-image approval do not establish a successful video. Preserve passing regions and repair narrowly. Carry forward verified state, files, costs, decisions and exact next action.

Status: CANDIDATE. Static contract update only; end-to-end local video generation, 2K output and temporal QA remain NOT TESTED. No runtime certification is claimed.


## Reference-to-video sharpness — OBSERVED/CANDIDATE

For wide shots with small faces, compare source and video face crops at the beginning, middle and end, preserve face and instrument geometry, limit unnecessary head motion, and consider higher native resolution and higher-detail reference where supported by the device. Inspect temporal consistency before technical PASS.

Upscaled or cropped output is not native detail; one accepted test does not establish a benchmark or universal default.



## Video sequence transitions — OBSERVED/CANDIDATE

For a sequence, inspect all source images and establish narrative order rather than assuming filename or file timestamp order. Plan each shot's starting and ending pose, framing, identity and objects relative to its neighbors. A generated endpoint and the next still may differ; compare them before declaring a seamless cut. Avoid treating a dissolve with visible double exposure as a seamless transition; prefer a verified compatible start/end-frame or motion-controlled workflow when available and test it. A single example does not establish the best model or general default. Full-frame temporal QA, audio quality and sync, seamless clip-to-clip continuity, exact 16:9 and native 2K remain NOT TESTED or unmet for this sample.



## Print photo sharpening and TIFF delivery — OBSERVED/CANDIDATE (2026-11-20)
For faithful enlargement and print sharpening, inspect source pixels, aspect and profile, preserving faces, clothing, insignia, text, scene and framing. Resolve ratio mismatch without stretching and disclose crop or borders. If a generative preview changes protected identity or markings, reject it; distinguish generated from original detail. The accepted example used 2048×1638 input, proportional crop/resize to 6000×4800 for 20×16 inches at 300 PPI, luminance unsharp mask radius 3.3 px, 150%, threshold 4 after resize, CMYK FOGRA39 coated ICC and lossless Deflate TIFF. These are case-specific starting values, not a universal preset. Sharpening was applied across luminance, not a person-only mask. CMYK can shift color; use the printer's profile when supplied. PPI and interpolation do not restore native detail; do not guarantee print sharpness. Inspect actual output dimensions, color profile and compression, and compare identity, colors, noise and halos. Recommend a physical proof when appropriate. One user accepted the result; physical proof and matched benchmark were not recorded. Status OBSERVED/CANDIDATE; no certification or automatic promotion.



## /resize — source-preserving image enlargement for print (CANDIDATE, 2026-11-20)
When the user writes /resize with an image and optional size/format/sharpness instructions, follow the current request, inspect the actual source pixels, dimensions, color profile, compression and subject detail, then plan target size and orientation. Preserve identity, expression, faces, hands, clothing, tattoos, text, scene and colors; avoid unrequested redesign. Preserve aspect ratio; disclose necessary crop, border, or expansion and resolve material composition changes with the user. Apply measured sharpening conservatively to luminance; tune for the actual image, inspect faces, edges, halos and noise rather than reusing one preset blindly. If AI reconstruction changes protected details, reject it and report; do not represent inferred details as original. PNG uses RGB with an appropriate embedded ICC profile; CMYK must use a suitable supported format, e.g. TIFF, and the printer's profile when available. Open and check the resulting file for actual dimensions, color mode, ICC and integrity. Explain actual source resolution and that upsampling/metadata cannot restore original information or guarantee a sharp large print; recommend a physical crop proof when appropriate. Deliver the requested artifact. /resize is a natural-language workflow trigger within contexts that load this source, not a claim of platform slash-command registration or automatic cross-chat availability. Evidence: one user-approved PNG example; print proof, independent regression and cross-session trigger NOT TESTED. Do not promote certification based on acceptance alone.

