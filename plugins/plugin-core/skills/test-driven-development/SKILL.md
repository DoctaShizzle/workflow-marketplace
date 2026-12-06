---
name: test-driven-development
description: "Drive a defect fix or behavior change with a failing example, a minimal fix and a regression check. Use when adding coverage or working test-first."
---

# Skill: Test-Driven Development

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid | ready | 2026-12-06 | Orchestration | [] | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Fix a defect or change existing behavior | Demonstrate the mismatch with a failing test first |
| Add a wholly new capability | Cover its result and a meaningful boundary |

## Procedure

1. Pick a concrete input and expected observable result. Start near an existing
   test of the same boundary; assert the outcome, not the implementation steps.
2. For a fix or changed behavior, run the example against the old implementation.
   Confirm it fails for the intended mismatch. A collection error, unavailable
   dependency or unrelated failure isn't evidence of the defect.
3. Make the smallest correct production change and rerun the same test. If
   cleanup is useful, do it with the test passing and rerun the surrounding suite.
4. For wholly new functionality without a callable entry yet, it is fine to
   introduce the entry first; cover its useful result and a meaningful boundary
   before reporting completion. Never describe this as an observed red run.

Report the command and outcome. If a test unexpectedly passes before the fix,
revisit the example or the diagnosis rather than weakening its assertion.
