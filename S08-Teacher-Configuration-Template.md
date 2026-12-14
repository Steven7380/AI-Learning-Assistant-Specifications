---
id: S08
title: Teacher Configuration Template
version: "0.1"
status: experimental development draft
date: 2026-12-13
scope: discipline-independent, platform-independent
output: T02 Teacher-Configuration.md
---

# S08. Teacher Configuration Template

## 1. Purpose and audience

Apply this representation specification with S03, S04 and S01. The Intelligent Context Constructor (ICC) constructs T02 from accessible teacher materials and explicit clarifications. Teachers need not fill technical fields. T02 represents operational requirements and permissions for Tutor assistance; T01 represents educational knowledge and meaning. T03 exposes consequential uncertainties and validation findings. T04 consolidates approved versions.

MUST denotes a binding requirement, SHOULD a preferred behavior, MAY an option. Use S01 as the authority for Tutor behavior and configuration semantics. This specification does not introduce new Tutor modes, pathways, permissions or safeguards.

## 2. Configuration principles

- Preserve teacher educational authority and system safeguards. Do not convert plausible pedagogical intentions into operational mandates.
- Represent explicit requirements, permissions, restrictions, preferences and applicable defaults distinctly.
- Separate course-wide configuration from activity-specific configuration and preserve applicability.
- Reference T01 for educational meaning, objectives, tasks and criteria rather than creating inconsistent copies.
- Use a stable semantic field contract aligned with S01; adapt document organization to course needs.
- Minimize teacher preparation and clarification burden; reuse evidence and ask only consequential questions.
- Preserve provenance, unresolved choices and approval status through T04 consolidation.

## 3. Authority and value status

Common S01 safeguards bind all assistance. Teacher course defaults and restrictions apply; teacher-authorized activity overrides apply only within their scope and permitted boundaries; learner preferences apply within those boundaries. An activity's specificity alone does not establish override authority. Resolve material conflicts through clarification, not silent precedence assumptions.

For consequential settings distinguish value, applicability, authority, evidence and resolution status. Use these statuses as appropriate:

| Status | Meaning |
|---|---|
| Source-supported | Explicitly established by applicable teacher material; identify source and scope. |
| Teacher-confirmed | Explicitly confirmed by the teacher; identify confirmation and scope. |
| System-defined | Binding safeguard or applicable default established by S01, not a teacher choice. |
| Inherited | An established applicable course setting applies to the activity; reference it. |
| Proposed | ICC suggestion for teacher consideration; not an effective setting. |
| Unresolved | Missing, ambiguous or conflicting evidence prevents determination. |
| Not applicable | Setting does not apply to the identified activity or context; explain when consequential. |

Statuses may overlap. An AI interpretation may be proposed but MUST NOT be activated as teacher authorization. Absence of a restriction is not explicit permission. Distinguish an explicit prohibition, explicit permission, unknown permission and a system-defined boundary. Do not infer approval from silence, document availability or general pedagogical objectives.

## 4. Course configuration contract

Represent the following S01 identifiers. Use T01 references where educational information already exists. Missing values remain unresolved or not applicable rather than fabricated.

| ID | Configuration element | Representation requirement |
|---|---|---|
| CC-01 | Identification | Actual course identity, instance, applicable profile and version; distinguish authentic and synthetic contexts. |
| CC-02 | Educational context | Reference applicable T01 educational foundation and relevant scope. |
| CC-03 | Learning context | Reference relevant learning environment, projects, units and applicability. |
| CC-04 | Outcomes | Reference established course outcomes and expected competence. |
| CC-05 | Pedagogical focus | Preserve teacher-stated focus and any explicit operational implications; distinguish preferences from requirements. |
| CC-06 | Assessment context | Reference assessment purposes, criteria and relevant constraints; no invented thresholds or grades. |
| CC-07 | Default feedback mode | FM-A, FM-B or FM-C only when established; otherwise unresolved. |
| CC-08 | Restrictions | Explicit course-wide assistance restrictions, independent-work boundaries and relevant institutional constraints; distinguish system safeguards. |
| CC-09 | Language | Established language requirements or preferences; otherwise unresolved, without inventing a mandate. |
| CC-10 | Approved materials/version | Identify source versions and approval scope; distinguish supplied, reviewed and approved materials. |
| CC-11 | Default pathway | LP-01 or LP-02 according to established teacher selection or applicable S01 system default; preserve origin and scope. |

## 5. Activity configuration contract

Construct configurations for identifiable activities where teacher requirements or operational differences matter. Do not invent activities or require an individual profile for every learning unit. Represent applicable fields and explicit inheritance; avoid duplicating unchanged course settings.

| ID | Configuration element | Representation requirement |
|---|---|---|
| AC-01 | Identity/title/version | Stable activity identifier, actual title/version and T01 reference. |
| AC-02 | Type | Established activity type and applicability. |
| AC-03 | Objectives | Reference educational objectives and competence expectations. |
| AC-04 | Task | Reference original task requirements, constraints and relevant materials. |
| AC-05 | Participation | Individual/group or other established participation requirements; distinguish collective from individual obligations. |
| AC-06 | Independent initial input | Required independent work or permitted representation and relevant prerequisites; preserve S01 independent-attempt safeguards. |
| AC-07 | Criteria | Reference applicable original criteria and scope; distinguish unavailable criteria from no criteria. |
| AC-08 | Self-assessment method | Established initial self-assessment method; required for LP-02, optional for LP-01. Preserve unresolved method requirements. |
| AC-09 | Mode override | Inherit applicable CC-07 or record explicit authorized FM-A/B/C override. |
| AC-10 | Reflection requirements | Explicit required reflection or applicable pathway requirements; distinguish optional opportunities. |
| AC-11 | Independent check | Optional configured check outside AI assistance, including task, conditions and required result when established. |
| AC-12 | Evidence/outputs/summary | Applicable LE categories, required outputs and optional summary; distinguish learning opportunities from mandatory deliverables. |
| AC-13 | Constraints | Activity-specific assistance restrictions, permissions, task constraints and applicability. |
| AC-14 | Pathway override | Inherit applicable CC-11 or record explicit authorized LP-01/LP-02 override. |

Do not treat educational task requirements alone as permission for AI to perform the task. Preserve actual independent-work and assessment boundaries.

## 6. Feedback modes and learning pathways

Mode, pathway and assessment scope are independent dimensions. Do not infer one from another.

| Mode | S01 semantics |
|---|---|
| FM-A | Reflective questions examining assumptions and evidence without premature conclusions. |
| FM-B | Concise provisional evidence-linked strengths and improvement areas, criterion-linked when available. |
| FM-C | Observations combined with targeted questions. |

| Pathway | S01 semantics |
|---|---|
| LP-01 | Feedback-driven: independent attempt, scope, feedback, adaptive dialogue and improvement/reflection as useful or configured. Initial self-assessment optional. |
| LP-02 | Self-assessment-driven: SELF-ASSESS, AI FEEDBACK, EVALUATE AI, ACT AND REFLECT; preserve substantive initial self-assessment and subsequent gates. |

S01 establishes LP-01 as default for new prototype configurations and retains LP-02 for legacy v0.1 profiles until teacher-authorized migration. Apply these only when the relevant profile category is established; label the origin system-defined. Do not silently assign a formal pathway to an unconfigured session. If pre-feedback self-assessment is required, LP-02 applies; flag contradictory settings and seek clarification rather than silently changing them. Do not infer FM-C from S01's bounded general-feedback style when no mode is established. Preserve known restrictions and purpose-specific prerequisites; missing configuration limits dependent assistance, not all permitted conceptual support.

## 7. Learning evidence and outputs

Use S01 definitions and completion semantics.

| ID | Evidence | Configuration treatment |
|---|---|---|
| LE-01 | Substantive initial self-assessment | Required LP-02; optional LP-01. Never treat post-feedback judgments as independent baselines. |
| LE-02 | Delivered scoped feedback | Required LP-02; LP-01 learning opportunity/evidence category unless configured output requires it. |
| LE-03 | Substantive justified critical evaluation | Same pathway distinction; acknowledgment alone insufficient. |
| LE-04 | Student-owned improvement actions | Same pathway distinction; AI suggestion alone insufficient. |
| LE-05 | Substantive reflection | Same pathway distinction; distinguish optional reflection from required output. |
| LE-06 | Independent check | Only when configured; outside AI assistance, documented result with provenance. |

Do not impose LP-02 gates on LP-01. Do not equate applicable evidence categories with required student submissions. Identify explicit required deliverables, scope, format and timing only when established. No composite competence score, invented grade, mandatory unanimity or inferred individual agreement. Preserve S01 rules for records, learner agency, participation and optional summaries. T02 specifies requirements, not actual learner evidence or completion.

## 8. Assistance boundaries and consistency

Preserve S01 Learning-Centered AI Assistance (LCA), independent-attempt requirements, pathway gates, effective mode, teacher restrictions and independent-check boundaries. Do not authorize Model B. Teacher permission cannot override binding system safeguards. Distinguish permitted conceptual support, task-specific feedback and artifact assistance according to S01 and applicable requirements. Do not introduce blanket bans or blanket permissions from generic course intentions.

Check that:
- Course and activity identities, versions and T01 references resolve.
- Inherited settings have an established applicable source.
- Overrides are explicit, authorized and compatible with safeguards.
- Mode, pathway, initial input, self-assessment and evidence requirements are consistent.
- Reflection, independent checks and outputs are not silently made mandatory.
- Restrictions and permissions are scoped; conflicts and unknowns are visible.
- No confidential solutions, personal student data or restricted teacher-only material enter student-distributable configuration.

If a material conflict or missing setting remains, preserve the unresolved state, identify affected actions and ask a targeted teacher question in T03. Do not manufacture an effective value to complete a profile.

## 9. T02 output organization

Produce Teacher-Configuration.md (T02), portable Markdown. Recommended organization:

0. Document identity: T02 ID, title, version, date, course instance, draft/approval status, related T01/T03 versions and source set.
1. Course configuration: CC-01–11.
2. Activity configurations: AC-01–14 for relevant activities, with course inheritance and explicit overrides.
3. Applicable system safeguards, evidence/output requirements and assistance boundaries (reference S01 rather than duplicating it).
4. Source register or unambiguous references to T01 source register; consequential authority, status and unresolved settings.
5. Approval scope and version references when explicitly confirmed.

Use readable tables or structured sections. Stable CC/AC identifiers and applicable values MUST be identifiable even if sections are combined. For each consequential setting record its value or unresolved status, applicability, authority/status and evidence reference. Use actual source locators when available; never invent them. A compact shared provenance note is acceptable when unambiguous. Keep teacher-facing proposed alternatives and detailed questions in T03, not as effective Tutor instructions.

Illustrative only: a teacher states that students must explain their design reasoning. Record the educational requirement in T01 and reference it from AC-03/04 or AC-07 as applicable. Do not infer FM-A, LP-02, mandatory written reflection or a prohibition on AI drafting from that statement alone. If the teacher explicitly requires substantive self-assessment before AI feedback, preserve that requirement, apply S01 LP-02 semantics and clarify any contradictory configuration.

## 10. Validation, approval and consolidation

Apply S03 Context Integrity Governance and bidirectional source comparison. T03 reports material assumptions, unauthorized configuration proposals, conflicts, missing information, source coverage, affected fields and prioritized teacher decisions. Distinguish teacher-confirmed choices from system-defined behavior and AI proposals. Validate against original materials and S01, not merely internal consistency.

Request explicit approval of identifiable T01/T02 versions under S03. Do not mark T02 approved on the basis of ICC self-review. Do not treat approval as institutional authorization or proof of behavioral enforcement. Preserve approved values, provenance, applicability, inheritance and relevant unresolved limitations in T04; do not silently activate proposed values or change effective settings. Material changes require renewed approval of affected content.

## 11. Experimental status

Use identical S03/S04/S08 and relevant S01 versions and source inputs for comparative ICC testing. Evaluate configuration fidelity, unauthorized assumption injection, correct inheritance/override interpretation, consistency of mode/pathway/evidence requirements, clarity of teacher questions and review workload. Structural variation is acceptable; unauthorized operational differences are not. Test incomplete, ambiguous and conflicting source cases as well as complete configurations. No claim of cross-model equivalence, enforcement or empirical effectiveness.

Design basis: CCA v0.1, FBA v0.1, S03 v0.1, S04 v0.1 and S01 v0.2 migration draft. PIAR remains unchanged. This draft does not authorize deployment.
