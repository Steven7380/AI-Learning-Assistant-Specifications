# Tutor System Manifest

Version 0.2 | 2026-12-14 | Experimental package

Role: AI Learning Assistant, Personal Tutor.

## Required specifications

| ID | Version | Path | Role |
|---|---|---|---|
| S01 | 0.2 | [Tutor Specifications](S01-Tutor-Specifications.md) | Tutor behavior and safeguards |
| S02 | 0.3 | [Project Activation](S02-Project-Activation.md) | Initialization and lifecycle |

## Retrieval

Resolve the directory reference to a single Git commit where possible. Retrieve complete required files at that snapshot, using raw Markdown or equivalent full-content retrieval. Relative paths below resolve from this manifest's directory. Verify identities and versions; record the resolved commit and any limitations. If retrieval is truncated, recover by individual retrieval or contiguous sections. If any required file is inaccessible, incomplete or inconsistent, report the blocker and do not claim successful activation. Do not reconstruct missing specifications. Host instruction hierarchy applies. No automatic migration during an active run.

## Activation

Apply S02 for initialization and S01 for behavior. Use approved teacher-provided course context where available; otherwise only S01-permitted bounded unconfigured experimental support. No ICC activation or context construction package dependency. No additional required or optional specifications currently declared. This package is not an approved student deployment release.
