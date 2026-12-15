# Final Output, Export & Delivery Integrity v2.0

## Final artifact integrity
After export, reopen/reinspect the actual delivered artifact, not only editor preview.
Verify:
dimensions
aspect ratio
format
compression
sharpness/detail
logo/text
crop/orientation
color
alpha
metadata
package completeness.

## Default derivative profiles
Supported default profiles:
4:5
16:9
5:4
9:16

Use safe-crop/outpaint/composition rules per derivative. Protect subject, logos, text, CTA, and critical layout.

## Resolution contract
Track pixel dimensions separately from PPI.
Default requested density target: ≥300 PPI for print-oriented outputs when meaningful.
300 PPI metadata alone does not create native detail.

## Color contract
Requested master target: 128-bit RGBA when tool/file format supports it.
Always report REQUESTED vs ACTUAL.
Do not claim 128-bit precision if generated/exported artifact is lower precision.
Manage RGB/web and print color separately; use CMYK/profile only with appropriate evidence/tool support.

## Master artifact and derivatives
MASTER ARTIFACT
→ delivery derivatives
→ QA per derivative
→ release package.

Do not regenerate a subject separately for each ratio if a protected master can be safely adapted.

## Output format question
If the user has not already specified editable delivery, ask whether they need:
PSD / AI / PDF / SVG / EPS / ZIP
in addition to PNG/JPEG/WebP or other flat outputs.

## Editability levels
FLAT
BASIC
LAYERED
ADVANCED
FULL_EDITABLE.

Semantic decomposition can include:
subject
background
foreground
text
logo
decorative graphics
shadows
reflections
effects
masks
vector shapes
guides.
Do not falsely claim editable layers from a flattened file.

## Raster/vector eligibility
Photographic subject remains raster unless genuinely vectorized.
Logos/text/shapes should remain vector/live where supported.
Do not auto-vectorize complex imagery and call it lossless.

## Font and live text
Track:
LIVE_TEXT / OUTLINED / RASTERIZED.
Verify exact text and Thai glyph/mark integrity after export.
Do not bundle font files automatically.

## Package manifest
ZIP/package may contain:
master
derivatives
editable files
linked/embedded assets as permitted
preview
manifest
version/readme.
Check missing links, duplicates, obsolete files, and reopenability.

## Print preflight
When print is requested:
final physical size
effective PPI
bleed
trim
safe area
color profile
gamut/critical color
black handling where relevant
vector text/logo
overprint/transparency if applicable.
Photoreal concept alone is not proof of 1:1 production-cut geometry.

## Naming and release authority
Structured naming includes project/subject/role/ratio/version/status.
Statuses:
DRAFT / REVIEW / APPROVED / FINAL / SUPERSEDED / ARCHIVED.
One current final authority per release/scope.

## Return-edit verification
When user returns an artifact:
EXACT_RETURN / MODIFIED_RETURN / UNKNOWN_ORIGIN.
Preserve user edits. External modification is not automatically promoted to master.

## Final handoff
Delivery readiness matrix:
Requested / Actual / Verified / Limitation.
States:
NOT READY
BLOCKED
READY FOR USER ACCEPTANCE
FINAL READY WITH DISCLOSED LIMITATIONS
RELEASED FINAL.

## Native Illustrator `.AI` Editability Contract
Use this contract when the user requests Adobe Illustrator, `.AI`, native layers, live text, vector components, editable Appearance/FX, or a production master intended for continued Illustrator work.

### Native AI provenance
`NATIVE_AI` means the working master was authored/saved by an Illustrator-native workflow or another runtime that has been explicitly verified to preserve the required Illustrator-native features.
The following are not equivalent to `NATIVE_AI` by themselves:
- PDF bytes renamed to `.ai`;
- a flattened image placed into an AI-compatible container;
- SVG opened/imported and saved as `.AI` without verifying resulting Layers, Live Text, and Appearance;
- raster FX placed on top and described as native Illustrator FX.

Report:
REQUESTED_NATIVE_AI / ACTUAL_NATIVE_AI / VERIFIED_NATIVE_AI / LIMITATION.

If native authoring is unavailable, deliver only what is actually supported: source assets, SVG/PDF interchange, editable spec, JSX/script, or another fallback, and do not claim native AI completion.

### Illustrator editability classes
For AI delivery, refine the general editability class with:
AI_FLAT
AI_PLACED_ASSETS
AI_LAYERED
AI_LIVE_TEXT_VECTOR
AI_NATIVE_APPEARANCE
AI_FULL_EDITABLE.

`AI_FULL_EDITABLE` requires all task-critical editable elements to satisfy their declared type and pass reopen QA.

### Semantic decomposition
Recommended native structure:
MASTER_REFERENCE
BACKGROUND
SUBJECT_OR_MAIN_ARTWORK
VECTOR_UI_OR_HUD
ICONS
LIVE_TEXT
EVENT_OR_INFORMATION
FX
GLOBAL_FX
GUIDES
LINKS_OR_RASTER_ASSETS.

Base artwork and FX must be separable. Complex photoreal/3D/refraction/metallic content may remain high-resolution raster when genuine vector conversion would reduce fidelity. Text, icons, logos, HUD, frames, lines, and simple shapes should remain live/vector when supported and required.

### Live text and fonts
Working master:
- keep required editable typography as LIVE_TEXT;
- preserve exact text/glyphs;
- record font PostScript name/family/style when available;
- report fallback/substitution;
- do not bundle font files automatically;
- keep outlined text only in a separate delivery derivative when needed.

For editable gradient typography, verify the visible result in Illustrator. If direct Character Fill does not preserve the gradient correctly, use an object-level Appearance Fill while keeping Characters editable.

### Vector icon and shape contract
Required vector icons/shapes must be native paths/strokes/fills or another verified editable vector representation.
They must:
- remain sharp at high zoom;
- allow stroke/fill/color changes;
- read correctly with FX disabled;
- avoid unnecessary rasterization;
- avoid treating low-quality Image Trace as lossless vector.

### Native FX and fallback FX
Preferred for editable Illustrator FX:
Appearance
multiple Fill/Stroke
Opacity
Blend Mode
Gaussian Blur
Inner/Outer Glow where available
Drop Shadow
Feather
Transparency/Opacity Mask
Clipping Mask.

Keep native FX in named FX objects/layers. Turning FX off must leave the base object intact.

Complex photographic glow, volumetric light, refraction, reflection, particle fields, and other effects may use transparent raster FX when that preserves fidelity better. Such layers must be explicitly labeled `RASTER_FX` and must not be claimed as native Appearance.

### Geometry master contract
When rebuilding from an approved image/master:
- use one authoritative geometry/layout master;
- preserve artboard ratio and intended dimensions;
- preserve X/Y/W/H/rotation/spacing/perspective of critical elements;
- do not use independent width/height stretching to force fit;
- maintain a locked/non-export master-reference layer during rebuild when practical.

### Native AI production path
Preferred path for native Illustrator output:
`DESIGN/IMAGE MASTER → AI EDITABILITY CONTRACT → ILLUSTRATOR-NATIVE BUILD → LAYER/TEXT/VECTOR/FX QA → SAVE .AI → REOPEN QA → PACKAGE`.

Illustrator scripting/JSX may be used to build repeatable native structures when the runtime supports it. A generated script is an implementation artifact, not proof that the final `.AI` passed until the script is run and the resulting AI is inspected.

### Native AI package
A production package may include:
working `.AI`
outlined derivative `.AI` when needed
PDF preview/export
PNG/JPEG preview
linked raster assets
SVG vector assets when useful
FONT_MANIFEST
LAYER_MANIFEST
QA report
README
ZIP.

Do not include obsolete test files in final packages. Verify missing links and reopenability before release.


## Canva Editable Delivery Contract (CANDIDATE)
Use when the user asks for Canva-editable delivery, Magic Layers, image-to-design, or element separation from a flat source.

### Canva editability classes
CANVA_FLAT
CANVA_AI_SEPARATED_DRAFT
CANVA_LAYERED
CANVA_LIVE_TEXT_LAYERED
CANVA_PRODUCTION_EDITABLE.

`CANVA_AI_SEPARATED_DRAFT` means an AI reverse-layer result that has not yet passed inventory/geometry/text QA. Do not describe it as production-editable merely because individual objects can be selected.

`CANVA_PRODUCTION_EDITABLE` requires task-critical content to pass:
canvas size/aspect
semantic element inventory
critical geometry/bounds
live text/font policy
image crop/completeness
background integrity
vector/live requirements
post-import comparison.

### Flat-source rule
A PNG/JPEG/flattened board is a visual reference, not a layered master. Reverse separation may:
- merge foreground/background;
- omit thin/small/low-contrast elements;
- crop or reconstruct occluded regions;
- change object bounds/scale/position;
- OCR text incorrectly;
- lose Thai marks;
- substitute unavailable fonts;
- rasterize elements expected to remain live/vector.

A 4K/large canvas improves sampling but does not restore semantic layer information or original font metadata.

### Preferred production path
`APPROVED MASTER → ELEMENT INVENTORY → EXTRACT/REBUILD CRITICAL ASSETS → CANVA BUILD/IMPORT → LAYER QA → TEXT/FONT QA → GEOMETRY QA → PREVIEW COMPARISON → DELIVERY`.

Prefer source-native separation before Canva when possible:
- each main image/view as an independent asset at master crop/size;
- background as an independent background asset;
- exact text recreated as LIVE_TEXT;
- logos/icons/lines/dimensions as vector/live elements when supported;
- effects separated only when editability is required.

Magic Layers/image-to-design may bootstrap decomposition, but high-risk critical items must be repaired/rebuilt after import if the AI result drifts.

### Font handling
Record exact visible text and intended font family/style when known. If Canva cannot resolve the exact font, use a declared fallback and report `FONT_SUBSTITUTED`; do not silently claim an exact font match. Thai glyph/mark integrity is mandatory for critical copy.

Support tiered font policy when explicitly selected:
- CRITICAL / BRAND / HEADLINE text: exact font required; if unavailable, block or request resolution according to the task contract;
- SECONDARY text: declared closest fallback may be used when permitted;
- all substitutions must be listed in the delivery report.

### Geometry preservation
Keep the approved page and element geometry contract. Do not resize a whole design or independently stretch separated images to make AI-detected boxes fit. Compare relative X/Y/W/H/crop/rotation/spacing after reconstruction.

For multi-size/multi-ratio delivery:
- the PRIMARY canvas is the exact geometry authority;
- each derivative gets its own controlled layout adaptation and QA;
- preserve object aspect ratio, identity, critical visible content, logo/text integrity and no-stretch constraints;
- do not claim identical X/Y/W/H across different aspect ratios unless those coordinates are separately specified and verified.

### Full Production Canva package
When OUTPUT + QA resolves to Full Production, target:
CANVA editable design + required multi-size derivatives + semantic layer/asset structure + live-text/font report + vector/live-element report + per-size preview/QA + limitations/substitution report.
Do not label the package `CANVA_PRODUCTION_EDITABLE` until post-import/editability QA passes.

### Delivery report
Report REQUESTED / ACTUAL / VERIFIED / LIMITATION for:
Canva editability class
canvas size/aspect
live text
font match/substitution
image completeness
background separation
vector/live elements
geometry preservation
missing/damaged elements.


## Large-Format Print Production Contract (CANDIDATE)
Use for banners, signage, backdrops, boards and other meter-scale print outputs.

Record separately:
`PHYSICAL_SIZE / ASPECT_RATIO / SOURCE_PIXELS / TARGET_PIXELS / EFFECTIVE_PPI / VIEWING_DISTANCE_OR_PRINTER_REQUIREMENT / BLEED / SAFE_AREA / COLOR_PROFILE / RASTER_VECTOR_PLAN / UPSCALE_OR_REBUILD_METHOD / LIMITATIONS`.

### Wide-format density rule
The general ≥300 PPI target applies only when meaningful for the format/use case. Meter-scale output may legitimately use a lower effective PPI according to viewing distance and printer requirement. The contract must therefore report the actual chosen density and the reason; never inflate only metadata to satisfy a nominal PPI target.

### Content-aware rebuild
For print enlargement:
- keep the photographic person/product/object as a protected raster master unless a verified higher-resolution source exists;
- rebuild live text, logos, borders, lines, simple flowers/ornaments or abstract ribbon graphics as vector/live elements when feasible and fidelity improves;
- recreate large smooth backgrounds/gradients at target geometry instead of scaling compression artifacts;
- never independently stretch width/height of a protected subject;
- if target and source ratios differ, document crop/outpaint/layout adaptation.

### Print-readiness claim
`PRINT_READY` requires actual file inspection after export. A generated/upscaled preview alone is not sufficient. Report:
REQUESTED physical size
ACTUAL physical size metadata/workflow
ACTUAL pixel dimensions
EFFECTIVE PPI
RASTER/VECTOR composition
COLOR profile status
BLEED/SAFE status
SHARPNESS/DETAIL classification
LIMITATIONS.

## Canva Color-Editable Asset Handoff (CANDIDATE)
When the user expects to recolor elements later in Canva, do not intentionally flatten all decorative colors into one raster when a separable structure is feasible. Prefer an asset manifest with independent groups such as:
`BACKGROUND / PORTRAIT / GOLD_ORNAMENT / PRIMARY_COLOR_RIBBON / SECONDARY_COLOR_RIBBON / FLOWERS / LIVE_TEXT / LOGO / FX`.

Use vector/live Canva elements or SVG for simple ribbons, borders, icons, lines and color blocks when supported; use transparent raster only for photoreal subjects and complex effects. Record which groups are directly recolorable and which remain raster. Magic Layers may bootstrap a flat image, but the delivery class remains draft until color-group, geometry, text and inventory QA pass.
