---
name: coding-behavior
description: "Implement a feature or fix against observable behavior. Use when a coding task needs a scoped edit, evidence from existing code and a focused verification."
---

# Skill: Coding Behavior

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid | ready | 2026-12-06 | Orchestration | [test-driven-development] | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Implement a feature or fix a regression | Trace one observable outcome from caller to test |

## Procedure

Translate the request into an observable result and one behavior that must not
change. Trace a real caller to the responsible code and its nearest tests. If an
unresolved choice would change the public result, clarify it before editing.

Follow the project's existing pattern. Change the code that owns the behavior
and its directly affected callers; avoid speculative helpers and unrelated cleanup.
For a defect, reproduce the mismatch first when possible. Use the project's own
runner and the [TDD workflow](../test-driven-development/SKILL.md) for regression coverage.

Run the smallest check that exercises the requested result. Inspect the diff
for accidental scope changes. Report the result and what the check actually
proved; if it couldn't run, name the blocker rather than claiming success.
