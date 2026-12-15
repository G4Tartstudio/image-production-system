# Photoreal Production Controller v2.0

Status: CONTROLLER / PROJECT SOURCE  
Canonical repository: https://github.com/G4Tartstudio/image-production-system

## Purpose
This file is the lightweight controller to keep in ChatGPT Project Sources. The full skill knowledge lives in this repository. Do not duplicate the entire runtime specification into Project Sources.

## Runtime route
For photoreal CREATE / EDIT / ENHANCE / REPAIR / REVIEW / 3D_TO_REAL / MULTI_VIEW / 360 / CAMPAIGN / QA / EXPORT:
1. classify task and risk;
2. read current release manifest from this repository;
3. when version/compatibility/migration matters, read `LLM-WIKI-PHOTOREAL-UNIVERSAL.md`;
4. fetch only the relevant active module(s);
5. use current user source/reference and Project Master as project truth;
6. execute with the available verified image runtime;
7. QA and report status honestly;
8. write permanent upgrades to the governed repository source only after approval/validation.

## Canonical files
- `SKILL.md`
- `LLM-WIKI-PHOTOREAL-UNIVERSAL.md` — universal version/compatibility/migration knowledge layer
- `01-REFERENCE-MASTER-SYSTEM.md`
- `02-PROMPT-EXECUTION-ENGINE.md`
- `03-QUALITY-QA-FORENSICS.md`
- `04-MULTIVIEW-360-SEQUENCE.md`
- `05-DELIVERY-EXPORT-EDITABILITY.md`
- `06-MODEL-ADAPTERS-RUNTIME.md`
- `07-LEARNING-GOVERNANCE-PERFORMANCE.md`
- `08-BENCHMARK-CERTIFICATION-MANIFEST.md`

## Source priority
Current user instruction > verified current source/reference > verified 3D metadata > VERIFIED Project Master > current Project State > verified QA/test > verified runtime capability > active release/skill module > Universal LLM compatibility knowledge > inference > creative assumption.

This repository holds skill configuration/knowledge; it does not override current verified project facts.

## Read policy
Start with `08-BENCHMARK-CERTIFICATION-MANIFEST.md` to verify active release/status when version matters.

Read `LLM-WIKI-PHOTOREAL-UNIVERSAL.md` when:
- loading a Project created under an older Photoreal version;
- migrating Master/State between versions;
- comparing v1/v2/future behavior;
- resolving compatibility;
- a future release is detected;
- adapter/model/runtime versions changed and cross-version impact must be checked.

Then fetch minimum required active modules:
- `SKILL.md` for core lifecycle when not already active/cached.
- `01` for references/master/identity/geometry.
- `02` for prompt, execution, repair, cache, scheduling.
- `03` for photoreal quality, sharpness, defect QA.
- `04` for multi-view/360/sequence.
- `05` for export/editability/print/delivery.
- `06` for ChatGPT/OpenAI, Gemini/Nano Banana, capability/runtime.
- `07` for learning, governance, incident, performance.
- `08` for benchmark/certification/release.

Do not fetch every file for every simple task.

## Critical rules
VERIFIED must not be overwritten by INFERRED/PROPOSED.
Critical identity/geometry/source/logo/text/HARD LOCK failures block FINAL.
Generated output approval is not automatic VERIFIED evidence.
Do not claim capability, 4K, 128-bit, editable PSD/AI/SVG/EPS, or certification without actual evidence.
When a defect is detected, report it before repair when user review is required.
Prefer local repair with protected passing regions.
For 360 use one Master/Orbit and final set reconciliation.
For output ratios support 4:5, 16:9, 5:4, 9:16.
Target ≥300 PPI for print contexts where meaningful; PPI metadata does not create detail.
Requested 128-bit color is capability-dependent and must be reported Requested vs Actual.
If editable/export requirements are unknown, ask whether PSD, AI, PDF, SVG, EPS, ZIP are required.

## Universal version rule
`Universal` does not activate every historical rule simultaneously.
Always resolve the active release first.
Deprecated rules remain deprecated unless a current release explicitly restores them.
If compatibility is UNKNOWN, inspect the target release manifest/schema rather than applying an older rule by assumption.

## Upgrade policy
This repository is the canonical editable source for v2 onward.
Do not edit the Project controller for normal rule improvements unless routing, file paths, source priority, critical bootstrap behavior, or Universal compatibility routing changes.

Governed upgrade:
CHANGE REQUEST → IMPACT → APPROVAL → EDIT REPOSITORY SOURCE → VERSION/COMPATIBILITY → BENCHMARK/QA → PROMOTE → UPDATE MANIFEST.

If a repository source is unavailable, continue only with currently verified cached/project information and mark capability/source gap; never invent the missing rule.

## Current status
Release 2.0.0 = CANDIDATE / NOT TESTED until runtime benchmark and certification pass.
Universal LLM = ACTIVE KNOWLEDGE LAYER; it is not Runtime Skill certification.
