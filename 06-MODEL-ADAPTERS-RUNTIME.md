# Model Adapters & Runtime Reliability v2.0

## Portable core
Canonical task/master/reference/QA is model-neutral.
Platform adapter may implement:
prompt syntax
context packaging
image/reference attachment
edit/mask strategy
aspect/resolution negotiation
negative control
tool invocation
fallback
postprocess/export bridge.

Adapter may not alter verified subject truth.

## Capability registry
Key:
platform
model
model_version
adapter_version
workflow.

Capabilities may include:
generation
edit
mask/inpainting
multi-reference
identity reference
control maps
seed/reproducibility
negative prompt
image-to-video
aspect ratios
native resolution
transparency
file/export support.

Each capability:
status
source
verified_at
limitations
benchmark_id.

## Runtime discovery
Before a critical workflow, compare cached capability with current runtime behavior. Use an execution probe when safe/needed.
Runtime evidence has precedence over old documentation.

## Discrepancy resolver
If skill says supported but runtime fails:
CAPABILITY_DISCREPANCY → preserve evidence → downgrade capability → select safe fallback → retest.

## Multi-model composition
One model may create base image while another handles local edit/upscale/layout, only when handoff artifacts and locks are explicit.
Each stage must preserve authority and trace versions.

## Handoff contract
goal
source/master snapshot
critical locks
editable delta
input artifact/version
expected output
acceptance
adapter/model
limitations.

## Checkpoint/rollback
Before high-risk stage, checkpoint last known good artifact/state. Use transactional semantics for multi-step edits when possible.

## Canary/shadow
New model/adapter/rule may run shadow/canary before broader activation.
Critical regression blocks promotion.

## Failure classifier
PROVIDER_ERROR
TIMEOUT
RATE_LIMIT
INVALID_INPUT
CAPABILITY_MISMATCH
MODEL_REGRESSION
ADAPTER_PACKAGING_ERROR
QUALITY_REGRESSION
NON_REPRODUCIBLE_BEHAVIOR.

Retry only retryable classes; use backoff and retry budget.

## Stability/reproducibility
Track first-pass success, variance, critical pass rate, repeated-run consistency, latency, cost, and recovery rate.

## OpenAI/ChatGPT adapter
Use current ChatGPT image generation/edit capabilities only as verified at execution time. Image generation/edit tool behavior may change; do not hardcode unsupported controls.

## Gemini / Nano Banana adapter
Treat Gemini/Nano Banana as a separate adapter:
- translate canonical core into Gemini-compatible image instruction;
- map actual supported reference/edit/context controls at runtime;
- preserve identity/geometry/brand/text locks;
- if a control is unavailable, use workflow fallback rather than pretending support;
- benchmark separately from ChatGPT/OpenAI;
- certification does not transfer from another platform.

## Future adapters
Each new adapter needs:
capability matrix
prompt mapping
reference mapping
edit mapping
output mapping
failure mapping
benchmark suite
certification scope
version and rollback.

## Adobe Illustrator / Native AI Adapter
Treat native Illustrator delivery as a separate runtime capability from ordinary image generation, SVG export, PDF export, or generic file packaging.

### Capability keys
Track at minimum:
illustrator_runtime_access
native_ai_authoring
native_ai_save
jsx_or_script_execution
real_layers
real_sublayers
live_text
font_resolution
vector_path_authoring
object_level_appearance_fill
native_live_effects
blend_modes
opacity_masks
linked_asset_handling
reopen_inspection
ai_to_preview_export
package_export.

Each capability remains runtime- and workflow-specific. Presence of an Adobe/Illustrator connector does not prove every capability is authorized or available in the current session.

### Capability probe
Before promising native `.AI` when critical:
1. verify native Illustrator authoring access;
2. verify the workflow can create/save a real `.AI`;
3. verify required features: Layers, Live Text, Vector, Appearance/FX, fonts, links;
4. create a minimal probe when necessary;
5. inspect the resulting artifact or require a returned artifact/QA evidence if execution occurs on the user's local Illustrator.

### Safe fallback
If native Illustrator authoring is unavailable:
- do not fabricate an `.AI` by renaming PDF bytes;
- do not claim `SVG → Save As AI` as equivalent to native layer/Appearance production;
- offer only verified fallbacks such as source assets, SVG/PDF interchange, layer/production spec, or an Illustrator JSX/script that the user can run locally;
- label the final native `.AI` status NOT TESTED until the actual Illustrator-produced artifact is inspected.

### Known adapter discrepancy classes
ILLUSTRATOR_AUTHORIZATION_DENIED
NATIVE_AI_AUTHORING_UNAVAILABLE
SVG_LAYER_COLLAPSE
SVG_EFFECT_LOSS
TEXT_GRADIENT_APPEARANCE_MISMATCH
FONT_SUBSTITUTION
FX_RASTER_FALLBACK
GEOMETRY_IMPORT_DRIFT
MISSING_LINK_AFTER_SAVE.

These are capability/adapter issues, not reasons to weaken project geometry, text, logo, or editability requirements.

### Certification scope
Certification for native Illustrator must bind:
Illustrator version/runtime
script/adapter path
save format/options
font environment
linked/embedded asset policy
required Appearance/FX
test artifact profile.

Image-generation certification does not transfer automatically to native Illustrator authoring.


## Canva / Magic Layers Adapter (CANDIDATE)
Treat Canva editable reconstruction as a separate capability from ordinary image generation or flat-image upload.

### Capability keys
Track when relevant:
canva_design_create
canva_image_to_design
ai_layer_separation
live_text_reconstruction
font_family_control
thai_text_integrity
semantic_object_detection
background_reconstruction
object_bounds_preservation
image_crop_preservation
vector_preservation
page_size_preservation
post_import_editing
preview_inspection
source_upload_widget
multi_size_derivative_support.

Runtime state distinction:
- `SOURCE_ACQUISITION` = upload/select source is still pending or the runtime has only opened a source-upload widget;
- `CONVERSION_STARTED` = a concrete source has been accepted for image-to-design/Magic Layers;
- `CONVERSION_COMPLETE` = Canva returned a design/result;
- `PRODUCTION_EDITABLE_VERIFIED` = post-import editability and fidelity QA passed.

Opening an image-to-design upload widget without a supplied source is valid source acquisition, but it is not conversion success.
A successful image-to-design/Magic Layers conversion proves conversion occurred; it does not prove faithful layer reconstruction, exact fonts, complete objects or geometry preservation.

### Known limitation classes
CANVA_FLAT_SOURCE_NO_LAYER_METADATA
CANVA_OBJECT_OMISSION
CANVA_LAYER_MERGE
CANVA_OCCLUSION_RECONSTRUCTION_DAMAGE
CANVA_BOUNDS_DRIFT
CANVA_SCALE_DRIFT
CANVA_CROP_LOSS
CANVA_POSITION_DRIFT
CANVA_OCR_TEXT_ERROR
CANVA_THAI_MARK_ERROR
CANVA_FONT_SUBSTITUTION
CANVA_VECTOR_RASTERIZATION
CANVA_BACKGROUND_CONTAMINATION
CANVA_PRIMARY_MASTER_AMBIGUOUS
CANVA_CUSTOM_SIZE_UNRESOLVED
CANVA_MULTI_RATIO_LOCK_CONFLICT
CANVA_FONT_POLICY_CONFLICT
CANVA_SOURCE_NOT_PROCESSED.

### Safe adapter behavior
- use Magic Layers/image-to-design as bootstrap when the source is flat;
- prefer pre-separated assets or explicit rebuild for critical text/vector/image/background elements;
- never infer exact font identity from raster pixels without evidence;
- never claim `CANVA_PRODUCTION_EDITABLE` until post-import QA passes;
- when the adapter cannot set or preserve a requested font family, disclose the limitation and keep the exact-text requirement intact;
- runtime limitations may change the build path but may not weaken master canvas, geometry, text, logo or object-inventory locks.
