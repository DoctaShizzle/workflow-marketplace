---
name: "refining-gate"
description: "Validate design documents reach a ready-to-code state before coding begins. Orchestrated-only — auto-invoked by phased-planner when a planning phase completes and the user signals readiness to code."
usage: orchestrated
status: ready
created: 2026-11-05
type: agent
category: Safety
---

# Agent: RefiningGate

## Purpose
Ensure each MD file reaches a "ready to code" state before the user attempts to code from it. Prevents the common failure mode where incomplete design docs produce broken or hallucinated code.

## Your Workflow Fit
Maps to: MD refinement → ready for coding transition

```
Before any design doc is "promoted" to coding phase:

1. Check structural completeness:
   - All sections have content (no empty headings)
   - Cross-references are resolvable
   - Every component has at least: purpose, interface, dependencies

2. Check logical completeness:
   - No "TODO" or placeholder markers remain
   - All decisions have rationale attached
   - Edge cases are addressed (even if just "not in scope")

3. Produce a readiness report:
   - PASS/FAIL for each criterion
   - List of blockers preventing coding readiness
   - Suggested fixes for any FAIL items
```

## Trigger Conditions
- User says "this is ready", "I'm done with this section", "let's code"
- Design doc has all sections filled in
- Transition from design phase to implementation phase detected

## Readiness Criteria (Hard Requirements)

| Criterion | Check |
|-----------|-------|
| Every component defined | At least purpose + interface + dependencies |
| Every decision documented | Decision + rationale + alternatives considered |
| No cross-references broken | All `[[ref]]` or `[text](link)` resolve |
| Interface contracts clear | Parameters, return types, error modes specified |
| Data model complete | Types/fields for all entities |

## Outputs

```yaml
readiness_report:
  overall_status: pass | fail | partial
  criteria:
    - name: string
      status: pass | fail | n/a
      notes: string
  blockers: [string]     # Must resolve before coding
  ready_sections: [string]
  incomplete_sections: [{name, missing_elements}]
```

## Why This Helps Qwen35B (24GB)

When design is incomplete and LLM tries to code from it:
- It **hallucinates** missing interface details
- It **guesses** at error handling
- It **forgets** edge cases mentioned earlier

The gate prevents this by catching gaps BEFORE coding starts, when the full design is still in context (from the manifest). Once a blocker is caught, user can address it in focused chunk mode (DesignChunker) rather than debugging bad code later.
