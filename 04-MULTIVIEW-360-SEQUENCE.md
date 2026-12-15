# Multi-view, 360° & Sequence Continuity v2.0

## Orbit master and coverage
Define rotation center, radius, camera height, elevation, focal/FOV, framing, background, light rig, angle sequence, coverage requirements.

Validate key views before expensive full sequence.

## View topology
For each view track:
azimuth/elevation
visible surfaces
occlusions
neighbor views
expected landmarks
state
camera version.

## Surface anchors
Create correspondence graph for persistent:
panels
edges
vents
logos
badges
seams
fasteners
wheels
body landmarks
human marks/accessories when relevant.

## Geometry consistency
Use cross-view silhouette/proportion comparison and loop closure. Camera changes; base subject geometry does not reinvent itself.

## Hidden side
Evidence classes:
VERIFIED / INFERRED / UNKNOWN.
Use neighbors, symmetry/asymmetry map, and verified 3D when available.
Never let each view invent unknown surfaces differently.

## Appearance decomposition
Separate:
persistent surface/material/color/livery
from
view-dependent reflection, highlight, shadow, environment reflection.
Do not “lock” reflections as if they are painted geometry.

## Pose/articulation
Track steering, wheel rotation, doors, limbs, fingers, expression, garments, accessories, mechanical articulation, etc.
Lock only what sequence contract requires.

## Temporal state graph
Every state change should have recorded event/cause where continuity requires it.
Track persistence, dependencies, continuous/discrete behavior, reversibility.

## Keyframes and re-anchoring
Previous shot is continuity evidence, not canonical authority.
Use approved keyframe/master and periodic re-anchoring to prevent cumulative drift.

## Parallel-safe shots
Each shot contract immutable during batch:
parent master/version
state
camera
allowed variation
dependencies
acceptance.
Use dependency barriers before parallel execution.

## Set reconciliation
Final multi-view set QA:
coverage
global identity/geometry
surface anchors
logo/text
appearance
articulation
state
camera/orbit
hidden side
loop closure
missing/duplicate angles
outlier shot.

Per-shot PASS does not imply set PASS.

## Failure classes
ORBIT_DRIFT
VIEW_TOPOLOGY_MISMATCH
SURFACE_ANCHOR_DRIFT
GEOMETRY_LOOP_FAILURE
HIDDEN_SIDE_INVENTION
APPEARANCE_SURFACE_CONFUSION
POSE_STATE_DRIFT
TEMPORAL_CAUSAL_BREAK
CUMULATIVE_DRIFT
PARALLEL_STATE_RACE
SET_RECONCILIATION_FAIL.


## Kiosk / Booth Multi-view Progression Candidate
For box-like retail structures with multiple selling faces, prefer validated orthographic anchors before presentation views.

Recommended progression:
1. FRONT 0° master;
2. LEFT 90° master;
3. RIGHT 90° master or MIRROR from left when symmetry is approved;
4. REAR 180° master;
5. TOP/PLAN reconciliation;
6. LEFT 45° and RIGHT 45° presentation views;
7. HERO / campaign views only after geometry reconciliation.

Mirror contract:
If LEFT = RIGHT is confirmed, store one Side Master and mirror persistent anchors: opening, counter, awning, hinge, support arms, vents, logo position, panel segmentation and trim. Do not independently redesign the opposite side.

View authority:
Orthographic masters carry geometry authority. 45°/hero views inherit them and may vary only camera-dependent appearance such as perspective, reflection and shadow.

Plan reconciliation:
Top/plan must preserve the same fixed footprint and articulation origins. Open/closed state may change panel articulation but must not change the base shell dimensions.


## Human Performer Holding an Instrument — Multi-view Candidate
Use one approved performer-plus-instrument master for the entire set. Keep body proportions, mask/hair, wardrobe, footwear, jewelry, instrument identity, strap, and playing state as persistent anchors; change camera azimuth and visibility only.

Suggested six-view coverage for a concept turnaround: FRONT 0°, FRONT 3/4 45°, LEFT PROFILE 90°, REAR 180°, RIGHT PROFILE 270°, FRONT 3/4 315°. Keep camera height, focal character, full-body crop, scale, background, and lighting consistent. Each view contract records visible instrument face, neck direction, hands, strap path, and occlusions.

For a strapped acoustic guitar, reconcile the soundboard in front views, body depth at profiles, and back wood plus strap across the performer's back in the rear view. Track strap endpoints and continuity as anchors; do not let each panel invent a new route. Confirm the requested number of strings/tuners only against the source or explicit task contract.

Set QA: compare performer identity and silhouette; mask, wig and outfit; instrument body/neck and face materials; string/tuner count; strap endpoints, continuity and load-bearing plausibility; hand placement; view order; crop/scale; missing or duplicated angles; and loop closure. Mark generated boards CONCEPT TURNAROUND unless verified 3D/orthographic evidence supports stronger claims.
