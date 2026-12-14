# AI Learning Assistant Specifications

Public distribution repository for experimental AI Learning Assistant specifications. These documents are development drafts, not an approved deployment release.

## Context construction (teacher-facing ICC)

- [S03 Context Construction Guide v0.2](context-construction/S03-Context-Construction-Guide.md)
- [S04 Educational Context Template v0.1](context-construction/S04-Educational-Context-Template.md)
- [S08 Teacher Configuration Template v0.1](context-construction/S08-Teacher-Configuration-Template.md)
- Required reference dependency: [S01 Tutor Specifications v0.2](tutor-system/S01-Tutor-Specifications.md). Use S01 for Tutor behavior, configuration semantics and safeguards, not to activate the Tutor during construction.

## Tutor system (student-facing)

- [S01 Tutor Specifications v0.2](tutor-system/S01-Tutor-Specifications.md)

- [S02 Project Activation v0.2](tutor-system/S02-Project-Activation.md)

Start Tutor discovery at [Tutor manifest v0.1](tutor-system/MANIFEST.md). Start ICC discovery at [Context Construction manifest v0.2](context-construction/MANIFEST.md). Both packages are experimental; other distribution files are not yet published.

## Retrieval and versioning

Retrieve the individual Markdown files in full, preferably using raw URLs pinned to one commit. Record the commit and specification versions. Report inaccessible or incomplete files rather than reconstructing them. Retrieved specifications operate within the host AI platform's instruction hierarchy. File upload remains a fallback.

HEII experimental comparison: baseline commit 5e09abd9cdc343facab338743e3077a6fd51fc84 retains S03 v0.1. The current ICC package changes S03 to v0.2; S01/S04/S08 remain unchanged.

The December 14, 2026 reorganization preserves all four specification blobs unchanged. Previous root paths remain available at commit f87c4bd320658f7af7bff9f53ac5ac048e0762d3, but not on the reorganized main branch.

Only public system specifications belong here. Keep teacher source materials, course contexts, learner records and private development records outside this repository. The private development repository remains the operational authoring authority pending a separate governance decision.
