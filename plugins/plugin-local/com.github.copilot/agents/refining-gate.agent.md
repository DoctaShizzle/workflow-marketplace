---
name: "refining-gate"
description: "Hidden subagent — validates design documents reach a ready-to-code state before coding begins. Orchestrated only by phased-planner. Do not invoke directly. Knowledge in design-readiness-gate skill."
usage: orchestrated
status: ready
created: 2026-11-05
user-invocable: false
---

# Agent: RefiningGate

> ⚠️ This agent is orchestrated only — it is invoked by another agent (phased-planner) and should not be called directly.

## Metadata

| Field | Value |
|-------|-------|
| Category | Safety |
| Type | Agent |
| Status | Ready |
| Created | 2026-11-05 |

## Dependencies
- **Skills:** design-readiness-gate (`skills/design-readiness-gate/SKILL.md`)

## Purpose
Thin wrapper around design-readiness-gate skill. Ensures each MD file reaches a "ready to code" state before the user attempts to code from it.

## Trigger Conditions
- User says "this is ready", "I'm done with this section", "let's code"
- Design doc has all sections filled in
- Transition from design phase to implementation phase detected

## Inputs
```yaml
design_doc: string      # Path to the design document
context_files: [string]  # Related files to cross-reference
```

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
When design is incomplete and LLM tries to code from it, it hallucinates missing interface details, guesses at error handling, and forgets edge cases. This gate catches gaps before coding starts.
