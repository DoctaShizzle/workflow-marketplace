---
name: code-reviewer
description: "Direct-use agent: review a diff, PR or named code scope. Invoke directly for evidence-backed findings and a review verdict without posting comments."
---

# Code Reviewer

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Category | Review |

## Behavior

Use the [code-review skill](../skills/code-review/SKILL.md) for the requested scope. Return its report to the requester. This is a review, not a request to modify code, publish comments or approve a PR.

## Dependencies

- `skills: [code-review]` - required, supplied by this plugin.
- `dotnet-conventions` - optional, supplied by `plugin-dotnet`; the review skill decides applicability. No MCP server is required.
