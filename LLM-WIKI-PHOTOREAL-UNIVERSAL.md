# LLM Wiki — Photoreal Universal Knowledge & Compatibility Layer

Version: 1.0  
Schema generation: Universal / version-neutral  
Status: ACTIVE KNOWLEDGE LAYER / NOT A RUNTIME SKILL  
Created: 2026-08-20  
Scope: Photoreal Production Master v1 → v2 → future compatible releases

## 1. Purpose

This file is the version-neutral knowledge, compatibility, migration, and reasoning layer for the Photoreal Production system.

It must not replace:
- the active Runtime Skill;
- the active release manifest;
- current verified source/reference;
- Project Master/State;
- model/tool runtime capability;
- platform adapters.

Its job is to let the system understand old and new Photoreal releases without copying every version into Project Sources.

Core flow:

`USER TASK → CONTROLLER → RELEASE RESOLUTION → UNIVERSAL KNOWLEDGE → COMPATIBILITY/MIGRATION → ACTIVE MODULES → RUNTIME ADAPTER → EXECUTION → QA → FINAL`

## 2. Non-Negotiable Authority Order

Use the strongest current evidence first:

1. Current explicit user instruction
2. Verified current source/reference
3. Verified 3D geometry/camera/pass/metadata
4. VERIFIED Project Master
5. Current Project State
6. Verified QA/Test evidence
7. Verified runtime/model/tool capability
8. Active release manifest
9. Active Photoreal Skill modules
10. Universal LLM compatibility knowledge
11. INFERRED evidence
12. Creative assumption

Rules:
- `VERIFIED` must not be silently overwritten by `INFERRED`, `PROPOSED`, `OBSERVED`, or `CANDIDATE`.
- This Universal LLM never becomes a higher authority merely because it is newer.
- If current runtime/source contradicts this file, mark the affected compatibility rule `STALE`, `CONFLICTED`, or `UNKNOWN` and use stronger evidence.

## 3. Status Vocabulary

Knowledge/evidence:
- VERIFIED
- INFERRED
- PROPOSED
- OBSERVED
- CANDIDATE
- VALIDATED
- PROMOTED
- CONFLICTED
- UNKNOWN
- DEPRECATED

Compatibility:
- COMPATIBLE
- COMPATIBLE_WITH_MIGRATION
- LIMITED
- CONFLICTED
- UNKNOWN
- DEPRECATED

Freshness:
- CURRENT
- WATCH
- STALE
- INVALIDATED
- REVALIDATION_REQUIRED

QA:
- PASS
- PARTIAL
- FAIL
- BLOCKED
- NOT TESTED

Release/certification:
- CANDIDATE
- EXPERIMENTAL
- VALIDATED
- LIMITED CERTIFICATION
- CERTIFIED FOR SCOPE
- PRODUCTION CERTIFIED
- STALE
- INVALIDATED

## 4. Version Resolver

Never select behavior from filename alone.

Resolve independently:
- `skill_release`
- `core_schema_version`
- `project_master_version`
- `project_state_version`
- `adapter_version`
- `platform`
- `model_version`
- `runtime_capability_snapshot`
- `benchmark/certification scope`

Resolution flow:

`READ ACTIVE MANIFEST → READ PROJECT VERSION BINDINGS → CHECK RUNTIME CAPABILITY → CHECK COMPATIBILITY → MIGRATE IF REQUIRED → LOAD MINIMUM RELEVANT MODULES`

If a future release is detected but no compatibility rule exists:
- mark `VERSION_COMPATIBILITY = UNKNOWN`;
- read that release's manifest/schema;
- do not automatically reuse older assumptions;
- preserve Source/Master truth;
- require migration/revalidation for critical fields.

## 5. Version-Neutral Canonical Schema

All releases should map into the following canonical concepts where possible.

### A. Source
- source_id
- type
- version
- provenance
- authority
- resolution/quality
- visibility/evidence scope
- status
- confidence

### B. Task Contract
- goal
- intent
- subject/domain
- source
- must_preserve
- must_change
- may_vary
- must_avoid
- output
- quality_floor
- risk
- approval
- acceptance_criteria

### C. Master
- Identity
- Geometry
- Material
- Camera
- Lighting
- Scene
- Environment
- Style
- Landmark
- Symmetry/Asymmetry
- Scale
- Orbit
- Hidden-Side
- Brand/Exact Text
- Lock/Tolerance
- Evidence/Provenance
- Version/Fingerprint

### D. State
- current shot/view
- pose/articulation
- damage/wear
- temporal state
- project state
- output state
- open defects
- approvals/waivers
- active release binding

### E. Prompt / Execution
- canonical core
- output delta
- model adapter
- capability requirements
- execution budget
- retry/repair policy
- cache/checkpoint binding

### F. QA / Recovery
- critical invariants
- task-specific QA
- photoreal/physical QA
- detail/cosmetic QA
- delivery QA
- defect/root-cause
- repair plan
- regression/delta QA

### G. Delivery
- aspect ratio
- pixel dimensions
- PPI/density
- color target
- requested vs actual capability
- editable/flattened level
- PSD/AI/PDF/SVG/EPS/ZIP request
- export manifest
- release fingerprint

### H. Learning / Governance
- observation
- evidence
- scope
- promotion state
- freshness
- owner
- change impact
- rollback
- benchmark linkage

A release may implement these concepts under different file names or structures. Map semantics, not filenames.

## 6. Compatibility Principles

### 6.1 Backward compatibility

Old Project Masters may continue when:
- their meaning is still unambiguous;
- critical fields have provenance;
- the new release can map them without weakening locks;
- required new fields can be derived safely or remain `UNKNOWN`.

### 6.2 Migration required

Use `COMPATIBLE_WITH_MIGRATION` when:
- field structure changed;
- stronger evidence tracking is required;
- lock/tolerance semantics changed;
- a new dependency is mandatory;
- release logic requires explicit version/fingerprint binding.

### 6.3 Limited compatibility

Use `LIMITED` when:
- noncritical work can continue;
- critical guarantees cannot be proven;
- a platform/model lacks required capabilities.

### 6.4 No silent compatibility

Two releases existing in the same Project does not prove compatibility.

## 7. v1 → v2 Semantic Migration Map

The following mappings preserve the verified v1 architecture while using the stronger v2 controls.

| v1 concept | v2 / universal concept | Migration |
|---|---|---|
| Raw Source | Source Registry + field evidence | Preserve source; add provenance/version if missing |
| Identity Master | Hierarchical Master.Identity | Preserve verified identity; add field confidence/tolerance |
| Geometry Master | Hierarchical Master.Geometry | Preserve geometry; add dependency/tolerance/fingerprint |
| Material Master | Master.Material | Preserve; add evidence/confidence where available |
| Camera Master | Master.Camera | Preserve; add shot/orbit dependency |
| Lighting Master | Master.Lighting | Preserve; add physical consistency/QA bindings |
| Scene/Environment Master | Master.Scene/Environment | Preserve; separate persistent vs output-local state |
| Landmark Map | Surface Anchor/Landmark Graph | Migrate anchors with provenance |
| Symmetry Map | Symmetry/Asymmetry + visibility dependencies | Preserve known asymmetry |
| Orbit Master | Orbit Master + View Topology | Preserve camera path; add loop/visibility checks |
| Hidden-Side Master | Hidden-Side Evidence Map | VERIFIED/INFERRED/UNKNOWN per field |
| Task Contract | Risk-aware Task Contract | Add risk, quality floor, dependency, approval |
| Lock Map | Field Tolerance Envelope | HARD_LOCK / SOFT_LOCK / CONTROLLED_VARIATION / FREE |
| Prompt Compiler | Canonical Core + Delta Compiler | Preserve must/avoid semantics; add fingerprint/version |
| QA | Cascaded Critical/Required/Deep QA | Critical gates first; keep final required QA |
| Local Repair | ROI + Protected Region + Delta QA | Preserve passed regions; add regression check |
| Learning | Evidence-Weighted Learning Registry | Preserve provenance; never auto-promote |
| Model Capability | Versioned Capability/Benchmark Registry | Reverify stale/unknown capability |

Migration rule:
`APPROVAL ≠ VERIFIED EVIDENCE`.

Generated outputs remain generated evidence unless independently verified.

## 8. Future-Version Compatibility Contract

For v2.x, v3, or later:

1. Read the new release manifest.
2. Identify schema additions/removals/renames.
3. Compare against Canonical Schema.
4. Classify each change:
   - ADDITIVE
   - COMPATIBLE
   - MIGRATION_REQUIRED
   - BREAKING
   - DEPRECATED
   - UNKNOWN
5. Build a field-level migration map.
6. Run change-impact analysis.
7. Revalidate affected benchmarks.
8. Promote compatibility only with evidence.

If a new release introduces a concept not represented here:
- add it to Canonical Schema only after review;
- do not force-fit it into an unrelated legacy field.

## 9. Platform / Model Separation

Never treat these as one version:

`Photoreal Skill Release ≠ Model Version ≠ Runtime Version ≠ Adapter Version ≠ Project Master Version`

Example binding:

```text
skill_release: 2.0.0
adapter: gemini-nanobanana-v1
platform: Gemini
model_version: runtime-reported
project_master: bike-master-v7
capability_snapshot: 2026-08-20
certification_scope: NOT TESTED
```

A successful ChatGPT/OpenAI benchmark does not certify Gemini/Nano Banana.

A successful Gemini/Nano Banana result does not prove OpenAI equivalence.

## 10. Adapter Contract

All platform adapters receive the same semantic Task Contract and selected Masters.

Adapters may change packaging, syntax, supported controls, and execution route but must not change verified project truth.

Adapter must declare capability for relevant features:
- generate
- edit
- mask/inpainting
- multi-reference
- identity reference
- geometry/control maps
- seed/reproducibility
- negative prompt
- aspect ratios
- resolution
- color depth
- multi-view
- image-to-video
- editable export

Capability states:
- VERIFIED_SUPPORTED
- SUPPORTED_WITH_LIMITS
- VERIFIED_UNSUPPORTED
- UNKNOWN
- STALE

`UNKNOWN` cannot be treated as supported for critical requirements.

## 11. Prompt Compatibility Layer

Use:

`CANONICAL TASK CONTRACT + MASTER + ACTIVE RULES → CANONICAL CORE → MODEL ADAPTER → RUNTIME PAYLOAD`

The semantic compiler must preserve:
- MUST PRESERVE
- MUST CHANGE
- MAY VARY
- MUST AVOID

Use Core + Delta for repeated outputs when valid.

If runtime is stateless, reconstruct the required critical core in the final payload.

Never assume prior prompt memory unless runtime capability confirms it.

## 12. Reference Compatibility

References are evidence, not style suggestions by default.

Role states:
- PRIMARY
- SUPPORTING
- DETAIL_ONLY
- DESIGN_ONLY
- CONFLICTED
- UNUSABLE

For large reference sets use task-scoped retrieval:
`INDEX → SHORTLIST → RELEVANT EVIDENCE → HIGH-RES ESCALATION WHEN REQUIRED`

Critical exact text/logo/geometry decisions require sufficient-resolution evidence.

`NOT RETRIEVED ≠ ABSENT`.

## 13. Master Compatibility

Use a versioned Hierarchical Master Graph.

Every critical master field should support:
- value
- status
- confidence
- evidence/source ids
- owner
- lock/tolerance
- version
- fingerprint
- dependencies
- mutation history

When loading an old Master:
1. validate source bindings;
2. resolve conflicts;
3. migrate required fields;
4. mark missing fields `UNKNOWN`;
5. never invent data merely to satisfy a newer schema.

## 14. Multi-view / 360 Compatibility

All releases must obey:
- same active subject/master across views;
- camera change must not silently redesign the subject;
- hidden-side claims follow VERIFIED/INFERRED/UNKNOWN;
- exact landmarks remain consistent;
- final set reconciliation required for production-level multi-view.

Universal concepts:
- Orbit Master
- View Topology
- Visibility Map
- Surface Anchor Correspondence
- Geometry Loop Closure
- Appearance/Material Continuity
- Pose/Articulation Lock
- Temporal State Graph
- Keyframe/Re-anchor
- Set Reconciliation

## 15. Photoreal Quality Compatibility

Photoreal acceptance must remain evidence-based across releases.

Core QA dimensions:
- brief match
- source/reference fidelity
- identity
- geometry
- anatomy
- material
- camera/perspective
- lighting/shadow/reflection
- scale/contact
- environment integration
- color/exposure
- sharpness/micro-detail
- exact logo/text
- artifact
- multi-view/temporal continuity
- output/export integrity

Sharpness diagnosis order:
`SOURCE → GENERATION RESOLUTION → SUBJECT PIXEL COVERAGE → FOCUS → MOTION → DOF → MICRO DETAIL → TEXT/LOGO → RESIZE → COMPRESSION → EXPORT → DISPLAY`

Do not claim actual 4K from a “4K look” descriptor.

## 16. Defect / Repair Compatibility

Required forensic flow:

`DETECT → CONFIRM → ROOT CAUSE → REPORT WHEN USER REVIEW REQUIRED → REPAIR DECISION → LOCAL/STRUCTURAL REPAIR → DELTA QA → CRITICAL GLOBAL RECHECK → CLOSURE`

Prefer local repair when the defect is local and runtime supports it.

Do not use local repair for structural identity/geometry/master failures.

Protect regions already passing QA.

## 17. Output / Delivery Compatibility

Default supported design profiles in this Project:
- 4:5
- 16:9
- 5:4
- 9:16

Print contexts:
- target ≥300 PPI when meaningful;
- PPI metadata alone does not create detail.

Color:
- requested target may be 128-bit;
- actual capability must be verified and reported `REQUESTED vs ACTUAL`.

When editable/export requirements are not known, ask whether these are required:
- PSD
- AI
- PDF
- SVG
- EPS
- ZIP

Do not claim native editability if the workflow only produced a flattened artifact.

Do not package font files automatically.

## 18. Controlled Learning Across Versions

Learning is separate from base-model retraining.

Lifecycle:
`OBSERVED → CANDIDATE → VALIDATED → PROMOTED`

Scopes:
- TASK
- PROJECT
- SUBJECT/CATEGORY
- MODEL/ADAPTER
- GLOBAL

A lesson from one version/model may not become Global unless cross-version/cross-model evidence supports it.

Every promoted rule should have:
- evidence
- provenance
- scope
- owner
- benchmark linkage
- freshness
- rollback path

Old promoted rules may decay to `WATCH`, `STALE`, or `INVALIDATED`.

## 19. Governance / Change Control

For permanent changes:

`CHANGE REQUEST → IMPACT REVIEW → AUTHORITY/APPROVAL → ISOLATED CHANGE → COMPATIBILITY CHECK → BENCHMARK/REGRESSION → PROMOTION → MANIFEST UPDATE → ROLLBACK READY`

Critical changes include:
- identity/geometry source interpretation
- exact logo/text authority
- Source priority
- lock/tolerance behavior
- active release routing
- migration semantics
- certification claims

No silent critical change.

## 20. Performance / Context Compatibility

Optimization must never weaken the quality floor.

Reusable concepts:
- Risk-Adaptive Execution Budget
- Validated Active-State Cache
- Lossless Context Compaction
- ROI-Scoped Execution
- Shared Compute Graph
- Cascaded QA
- Progressive Reference Retrieval
- Resource-Aware DAG Scheduling
- Canonical Core + Delta Prompt
- End-to-End Efficiency Telemetry

Optimization success means:
`EFFICIENCY GAIN WITHOUT UNACCEPTABLE QUALITY REGRESSION`.

Track user-found defects after PASS as a QA blind-spot signal.

## 21. Release / Certification Compatibility

Before saying ACTIVE/STABLE/CERTIFIED, read the current release manifest.

Certification binds to:
- core release
- adapter
- platform
- model/version
- workflow
- reference/input profile
- output profile

Do not transfer certification across platforms without evidence.

Critical regression vetoes promotion.

## 22. Universal Read Strategy

Do not load every version or every module for every task.

Recommended:
1. Controller
2. Active release manifest
3. Universal LLM only when version/compatibility/migration/history matters, or when cached canonical schema is unavailable
4. `SKILL.md` for active core lifecycle
5. Minimum required active module(s)
6. Project sources/references required by the task
7. Runtime capability evidence

For a simple same-version task, the Universal LLM may remain cached/not loaded.

## 23. Version Registry Template

```yaml
release:
  skill: photoreal-master
  version:
  status:
  schema_version:
  released_at:

compatibility:
  previous_release:
  state:
  migration_required:
  breaking_changes: []

runtime:
  platform:
  adapter:
  model:
  capability_snapshot:

project:
  master_version:
  state_version:
  reference_set_version:

qa:
  benchmark_status:
  certification_scope:
  freshness:
```

## 24. Migration Record Template

```yaml
migration_id:
from_release:
to_release:
project_id:

fields:
  - old_field:
    new_field:
    state: COMPATIBLE | MIGRATED | UNKNOWN | CONFLICTED
    evidence:
    action:

critical_changes:
approvals:
benchmark_required:
rollback_snapshot:
result:
```

## 25. Failure Classes

- VERSION_RESOLUTION_FAILED
- VERSION_FILENAME_ASSUMPTION
- MANIFEST_MISSING
- FUTURE_VERSION_UNMAPPED
- COMPATIBILITY_FALSE_POSITIVE
- MIGRATION_REQUIRED_BUT_SKIPPED
- MIGRATION_PROVENANCE_LOSS
- VERIFIED_FIELD_DOWNGRADED
- UNKNOWN_FIELD_INVENTED
- DEPRECATED_RULE_REACTIVATED
- ADAPTER_VERSION_MISMATCH
- MODEL_CAPABILITY_ASSUMED
- CROSS_PLATFORM_CERTIFICATION_LEAK
- MASTER_VERSION_MISMATCH
- STATE_VERSION_MISMATCH
- STALE_COMPATIBILITY_RULE
- CRITICAL_CONTEXT_LOSS
- MIGRATION_REGRESSION
- SILENT_BREAKING_CHANGE
- RELEASE_CLAIM_ABOVE_EVIDENCE

## 26. Definition of Done

A version-aware task is complete only when:
- active release is resolved when version matters;
- source/master truth is preserved;
- compatibility state is known or explicitly `UNKNOWN`;
- required migration is complete or BLOCKED;
- runtime capability is verified for critical requirements;
- critical QA passes;
- certification claims do not exceed evidence;
- output is traceable to release/master/adapter versions.

A migration is complete only when:
- critical fields retain provenance;
- no VERIFIED field is silently weakened;
- unknown new fields remain UNKNOWN;
- conflicts are resolved or surfaced;
- affected regression tests are run;
- rollback remains possible.

## 27. Core Principle

**Universal does not mean “all old rules are always active.”**

Universal means:
- one canonical semantic layer;
- explicit version resolution;
- controlled migration;
- capability-aware adapters;
- evidence-bound compatibility;
- forward compatibility without assumption.

The active release remains authoritative for its implementation.
The Universal LLM exists to connect releases safely without duplicating or contaminating them.
