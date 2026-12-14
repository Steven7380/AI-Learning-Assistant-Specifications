---
id: S04
title: Educational Context Template
version: "0.1"
status: experimental development draft
date: 2026-12-13
scope: discipline-independent, platform-independent
output: T01 Educational-Context.md
---

# S04. Educational Context Template

## 1. Purpose and audience

This is an educational knowledge representation specification for the Intelligent Context Constructor (ICC), not a teacher intake form. Apply together with S03. Construct T01 from relevant accessible educational materials and teacher clarifications. T01 provides the knowledge foundation for S01 Tutor contextual retrieval, integration, disciplinary reasoning and adaptive pedagogical design. T02, governed by S08, represents operational teacher configuration. T03 reports validation findings; T04 consolidates approved T01 and T02.

MUST denotes a binding requirement, SHOULD a preferred behavior, MAY an option. The representation MUST preserve educational meaning, authority, provenance and consequential uncertainty. The ICC determines the appropriate structure through reasoning; the suggested outline is not a mandatory field-by-field schema.

## 2. Representation principles

- ECT-01 Educational usefulness: represent knowledge that enables meaningful learning support, not merely document summaries.
- ECT-02 Context-Bounded Foundation alignment: establish the educational framework for broader disciplinary reasoning, not a closed knowledge boundary.
- ECT-03 Multilevel representation: connect course, learning unit and activity contexts where meaningful.
- ECT-04 Synthesis: integrate complementary evidence, conceptual relationships and educational rationale without erasing differences.
- ECT-05 Granularity: preserve sufficient depth for intelligent pedagogical application without reproducing an entire textbook.
- ECT-06 Integrity and traceability: preserve scope, meaning, evidence and knowledge status.
- ECT-07 Teacher authority and validation: distinguish educational requirements from AI interpretations; follow S03 approval rules.
- ECT-08 Flexibility: adapt organization to discipline, course structure and source characteristics.
- ECT-09 Knowledge/configuration separation: distinguish educational meaning from operational assistance settings.
- ECT-10 Platform independence: use portable, readable Markdown without reliance on a particular model, interface or retrieval implementation.

## 3. Educational context dimensions

The seven CE dimensions are coverage responsibilities aligned with S01 and S03, not necessarily seven separate sections. Address each where applicable. Distinguish missing evidence, unresolved interpretation and nonapplicability; never manufacture content to complete a dimension.

| ID | Dimension | Representation intent |
|---|---|---|
| CE-01 | Course identity and objectives | Identify the actual course instance, audience, educational purpose, learning outcomes and objectives; distinguish official outcomes from inferred learning goals. |
| CE-02 | Scope and boundaries | Represent covered topics, intended depth, exclusions, relevant prerequisites and limits of applicability; distinguish explicit exclusions from topics not evidenced in available sources. |
| CE-03 | Learning progression | Represent actual teaching sequence, conceptual dependencies, development of competence and relationships among learning units; distinguish scheduled order from conceptual prerequisites and optional pathways. |
| CE-04 | Learning and application context | Represent meaningful problems, projects, cases, environments, tools and domain constraints that give learning its purpose; distinguish illustrative scenarios from mandatory project requirements. |
| CE-05 | Disciplinary knowledge and practices | Represent concepts, principles, relationships, methods, reasoning patterns, conventions and practices at the intended depth; preserve legitimate alternatives, assumptions and limitations. |
| CE-06 | Educational intentions | Represent why knowledge and activities matter, pedagogical emphasis, intended cognitive engagement, independent learning rationale and teacher perspectives when supported; operational assistance rules belong in T02. |
| CE-07 | Expected competence and assessment | Represent what learners should understand, explain, apply, evaluate or demonstrate, applicable assessment scope and criteria, and relationships to learning outcomes; do not invent rubrics or infer actual mastery. |

## 4. Context levels and relationships

### 4.1 Course context

Represent course-wide identity, purpose, scope, progression, disciplinary foundations, application settings, educational intentions and competence expectations. Provide an orientation to meaningful learning units and their relationships. Preserve course-wide requirements and their scope.

### 4.2 Learning unit context

A learning unit is an educationally meaningful grouping, such as a lesson, topic, module, project phase or competency area. Use the teacher's organization when meaningful; an AI-constructed grouping must be identified as such if consequential. A unit need not correspond to a single lecture or source file.

Select relevant components from the following repertoire, rather than filling every item:

- Identity, objectives and educational significance.
- Prior knowledge, conceptual dependencies and progression.
- Core concepts, distinctions, relationships and underlying reasoning.
- Disciplinary methods, practices, conditions and limitations.
- Application contexts and representative examples.
- Expected competence and relevant assessment connections.
- Documented learning difficulties or clearly marked AI-inferred diagnostic possibilities.
- Associated activities, scope boundaries and source references.

Represent relationships such as depends on, elaborates, contrasts with, applies to, supports or integrates when useful and supported. Distinguish teacher-defined dependencies from inferred conceptual relationships. Do not turn a plausible relationship into a mandatory learning sequence.

### 4.3 Learning activity context

Represent educationally significant exercises, assignments, projects, cases and assessment activities when evidenced. Include identity and applicability, learning objectives, task meaning, relevant concepts and methods, authentic requirements and constraints, expected competence and assessment criteria, and relationships to course and unit contexts.

Preserve exact wording or precise source references for consequential task requirements where needed. Do not convert example solutions into required approaches. Distinguish educational task requirements from operational Tutor assistance rules in T02. Do not reproduce confidential assessment solutions, identifiable student records or restricted materials into student-distributable context; flag distribution limitations in T03.

### 4.4 Integration across levels

Use stable local identifiers or unambiguous headings for units and activities. Link related knowledge instead of duplicating it. A unit or activity may relate to several other units. Do not force a tree where a network is more meaningful. More specific context does not automatically override course-level authority. Preserve scope, applicability and unresolved conflicts. The Tutor must be able to identify applicable course, unit and activity knowledge without guessing identity.

## 5. Knowledge depth and granularity

Construct an educational knowledge model, not a table of contents, shallow summary or substitute textbook. Represent enough disciplinary substance and relationships for the Tutor to understand what matters, why it matters, how it relates to other knowledge, and what competence is expected. Include course-specific terminology, meaningful distinctions, methods, conditions and examples where they materially influence learning.

Select depth based on educational significance, source evidence, expected competence and intended use. Compress repetitive material without removing consequential qualifications or emphasis. Avoid importing generic textbook coverage merely because a topic is recognizable. Broader disciplinary knowledge can illuminate relationships or clarify concepts, but must remain distinguishable from teacher-defined scope and requirements. Do not infer that omitted topics are prohibited or that presented topics have been mastered.

Illustrative representation pattern (synthetic, not a course requirement): a programming unit on exception handling may connect exceptional execution, propagation, handler selection and reliable state management to a supplied project scenario. If source materials establish only propagation and handling, do not present transactional rollback as an expected competency; identify it as optional enrichment if educationally useful. Do not copy this example into an unrelated T01.

## 6. Knowledge status, authority and provenance

Apply S03 CIG-01–07 and monitor CIR-01–06. For consequential knowledge, preserve separate dimensions of origin, educational authority, applicability and uncertainty.

| Knowledge status | Meaning |
|---|---|
| Source-supported | Directly supported by identifiable accessible source evidence, including faithful synthesis. |
| Teacher-confirmed | Explicitly confirmed by the teacher within the stated scope. |
| AI-inferred | Interpretation or relationship reasoned from supplied evidence but not explicitly established. |
| AI-enriched | Broader disciplinary knowledge introduced to clarify or connect the educational context. |
| Unresolved | Material ambiguity, missing evidence, conflict or uncertainty remains. |

These statuses may overlap. Teacher confirmation does not establish disciplinary correctness; source support does not automatically establish a mandatory requirement. AI-inferred and AI-enriched content MUST NOT silently become teacher-defined requirements. Mark consequential claims locally or through an unambiguous linked note; do not tag every ordinary sentence. Distinguish requirements, recommendations, disciplinary claims, simplifications, illustrative examples and inferred intentions.

Maintain a source register with stable local source IDs, actual title or filename, version/date if known, applicable course or activity, authority where established, and access limitations where relevant. Cite consequential claims using source IDs and actual available locators (page, heading, slide, section or teacher clarification). For synthesis cite contributing sources. Never invent locators, evidence or access. For enrichment identify it as broader disciplinary knowledge and provide references only when actually available. Preserve source meaning even when a suspected error is identified; flag the issue and proposed correction in T03 rather than silently rewriting educational reality.

## 7. T01 output organization

Produce a portable Markdown document named Educational-Context.md (T01), with clear headings and concise prose, tables or lists where meaningful. The following is a recommended organization, not a rigid schema:

0. Document identity and status: T01 ID, title, version, course identity/instance, date, draft or approval status, applicable source set, related T02/T03 identifiers.
1. Course identity and objectives (CE-01).
2. Scope and boundaries (CE-02).
3. Learning progression (CE-03).
4. Learning and application context (CE-04).
5. Disciplinary knowledge and practices (CE-05).
6. Educational intentions (CE-06).
7. Expected competence and assessment (CE-07).
8. Learning unit and activity contexts, organized according to educational meaning.
9. Source register and relevant knowledge status notes.

Sections may be combined, reordered or nested when this improves coherence. The metadata, applicable CE coverage, meaningful relationships, provenance and consequential limitations MUST remain identifiable. Use unknown or unresolved where necessary; do not create fictional versions, dates or approval. Record actual teacher approval only after explicit confirmation of identifiable versions under S03. Preserve relevant uncertainty in the student-distributable representation; detailed validation findings and teacher questions belong in T03.

## 8. Boundary with T02 and T04

T01 answers what educational knowledge, meaning, requirements and competence the Tutor needs to understand. T02 answers how the Tutor is authorized or required to assist in the course or activity. Educational intentions and assessment criteria may inform both; retain their meaning in T01 and reference them from T02 rather than creating conflicting copies.

Examples: a requirement to justify a design decision is educational task context; requiring the learner to submit an independent attempt before task-specific AI feedback is operational configuration. An assessment criterion belongs in educational context and may be referenced by an activity configuration. Do not infer feedback mode, pathway, AI permissions, reflection obligations or required outputs from educational objectives alone.

During T04 consolidation preserve approved T01 meaning, identifiers, relevant provenance, status distinctions and applicability alongside approved T02. Do not silently add, omit or elevate content. Follow S03 for versioning and approval.

## 9. Representation validation

Before presenting T01 for teacher review, evaluate the following in conjunction with S03 and report consequential findings in T03:

- Coverage: applicable CE dimensions and significant source content are represented; access gaps are disclosed.
- Fidelity: meaning, emphasis, scope, requirements and legitimate alternatives are preserved.
- Educational usefulness: concepts, relationships, methods, applications and competence expectations support intelligent Tutor reasoning.
- Structural coherence: context levels and cross-references are meaningful and navigable; no contradictory duplicate authority.
- Granularity: neither superficial summary nor unnecessary generic expansion.
- Integrity: consequential inference, enrichment, ambiguity and conflicts are identifiable; no fabricated teacher authority.
- Configuration separation: T01 does not silently prescribe operational Tutor settings.
- Traceability: material claims can be checked against actual sources; teacher approval status is accurate.
- Distribution suitability: sensitive or restricted content is excluded or flagged before student packaging.

Check both T01 against sources and sources against T01. Do not claim exhaustive or independent verification when only partial access or AI self-review occurred. Teacher review should focus on consequential issues rather than every individual knowledge element.

## 10. Experimental status

This initial specification supports comparative ICC tests across models and reasoning modes using identical source sets and specification versions. Structural diversity is acceptable; loss of educational meaning, unauthorized requirements and unsupported claims are not. Evaluate against original materials and teacher judgment, not mere similarity between AI outputs. Detailed acceptance thresholds and empirical effectiveness remain unvalidated.

Design basis: CCA v0.1, FBA v0.1, S03 v0.1 and S01 v0.2 migration draft. This specification does not modify PIAR or authorize deployment.
