---
name: issue-triage-form
type: template
description: "Structured triage form output — produces consistent analysis of any GitHub issue."
created: 2026-11-05
---

# Issue Triage Form

## Summary

> [Restate the issue in 1–2 sentences]

[Summary text here]

## Classification

| Field | Value |
|-------|-------|
| **Type** | `feature` / `bug` / `refactor` / `docs` / `task` / `epik` |
| **Complexity** | `low` / `medium` / `high` / `xhigh` |

## Complexity Justification

Based on KP-001 constraints:

- Files affected: [estimated range, e.g., "3–5 files"]
- Lines of code: [estimated range, e.g., "<500 lines"]
- Reasoning: [concrete explanation]

## Dependencies

- [Dependency 1 — component or issue]
- [Dependency 2 — component or issue]

## Recommended Workflow

`issue-lifecycle` / `adr-lifecycle` / `doc-refactor` / `debugging`

**Reason:** [Why this workflow was selected, per the decision matrix]

## Risk Assessment

**Level:** `high` / `medium` / `low`

**Justification:**

[Risk explanation]

## Suggested Branch Strategy

| Field | Value |
|-------|-------|
| **Type** | `feature` / `fix` / `docs` / `refactor` |
| **Naming** | `[type]/[component]-[short-description]` |

## Implementation Notes

[Any additional context for downstream agents]
