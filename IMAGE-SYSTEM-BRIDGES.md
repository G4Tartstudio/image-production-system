# IMAGE-SYSTEM-BRIDGES

Status: ACTIVE BRIDGE CONTRACTS
Version policy: VERSION-NEUTRAL

## Principle
Bridge only the minimum contract. Do not copy another system's full Skill into Image System.

## BigBike → Image
BigBike owns: real model/year/generation, geometry/landmarks/asymmetry, livery-panel logic, exact vehicle text.
Image owns: photoreal execution, lighting/material/camera realism, repair, image QA.
Handoff:
`target_vehicle / model_year_generation / verified_sources / geometry_lock / object_inventory_lock / asymmetry_map / surface_edit_scope / livery_lock / exact_text / views / texture_mode / output / actual_pixel_dimensions / risks / acceptance`

### Official workflow sources for BigBike bridge
Use these files as part of the official BigBike → Image workflow:
- `BIGBIKE-MASTER-CASE-KAWASAKI-KLE500-SE-ABS-BLACK-NO-STICKER.md` (not included in this public release) — reference master case for geometry-preserving base-color/no-sticker work
- `BIGBIKE-VEHICLE-INTAKE-MASTER-TEMPLATE-v1.0.md` (not included in this public release) — intake template and handoff schema for vehicle-accurate work

### BigBike routing contract
When any of these are true, the bridge loads the official workflow sources above when available (they are not included in this public release):
- the target is a real motorcycle or other real vehicle;
- the user asks for color conversion, sticker removal, no-sticker work, new livery, or panel-based redesign on a real vehicle;
- the user asks for multi-view/360 continuation from an approved vehicle master;
- the user asks to remove the vehicle and extract only the approved livery/texture;
- the user asks for a panel/decal-kit layout or high-resolution 4K/8K graphic delivery;
- geometry fidelity, model/year/generation identity, or multi-view consistency are critical;
- the work is intended to become a reusable master case for future vehicle jobs.

### BigBike handoff extension
For vehicle-accurate work, extend the handoff with:
`master_case_reference / intake_template / landmark_lock / asymmetry_notes / object_inventory_lock / editable_surface_rule / base_no_sticker_master / primary_view_gate / multi_view_plan / texture_mode / manufacturing_template_evidence / resolution_requested / resolution_actual / qa_defect_log`

### BigBike execution rule
- Use current verified vehicle images as PRIMARY truth.
- Use official/spec/parts references as SUPPORTING truth.
- Use the master case as a workflow example, not a stronger authority than the current vehicle source.
- Use the intake template to normalize the work order before execution.
- If geometry/identity is not yet validated, do not expand to full multi-view output.
- For livery-only work, treat all non-surface vehicle parts as protected unless explicitly changed.
- Wrong model/year/generation is a structural failure; return to verified/base master rather than cosmetically patching the wrong vehicle.
- `LIVERY_TEXTURE_EXTRACT` must remove the motorcycle itself and preserve only the approved design field.
- `PANEL_DECAL_KIT_LAYOUT` is conceptual unless exact cut templates/dimensions/bleed/tolerance evidence is available.
- Verify actual pixel dimensions before claiming 4K/8K; prompt labels are not evidence.

## Canva ↔ Image
Canva owns: composition, layout, typography, brand placement, native editability.
Image owns: generated/edited raster image assets, source-fidelity edits, alpha quality and image-side color separation.
Handoff:
`canvas_size / output_ratio / transparent_bg / alpha_policy / locked_subject / identity_lock / crop_safe_area / preserve_geometry / editable_color_groups / layer_asset_manifest / live_text_required / vector_candidate`
