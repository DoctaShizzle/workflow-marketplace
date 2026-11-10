---
name: design-readiness-gate
description: "Core logic skill: Validates that design documents reach a 'ready-to-code' state before implementation begins. Can be loaded directly for design validation, or orchestrated by agents like refining-gate and pr-reviewer."
usage: hybrid
---

# Skill: Design Readiness Gate

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Safety |
| Dependencies | [] |
| Knowledge Packs | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User says "this is ready", "I'm done with this section", "let's code" | Run readiness check before proceeding |
| Design doc has all sections filled in (no empty headings) | Auto-validate structural completeness |
| Transition from design phase to implementation phase detected | Gate activates automatically |
| GitHub PR references design doc | Validate design before PR review |
| ADR approved and ready for implementation | Run readiness gate on ADR |
| Auto-mode code-implementer triggered | Must pass gate before coding |

**Keywords:** `ready`, `let's code`, "is this ready", "ready to implement", "design complete", "ADR ready", "ready for review"

## Purpose
Ensure each design document reaches a "ready to code" state before the user attempts to implement from it. This prevents the common failure mode where incomplete design docs produce broken or hallucinated code because the LLM had to guess missing details.

## When to Use
- Before any design doc is promoted to coding phase
- When a user signals readiness to start implementation
- In auto mode: before code-implementer starts work

## Readiness Criteria (Hard Requirements)

### Structural Completeness
| Criterion | Check | Status |
|-----------|-------|--------|
| All sections have content | No empty headings in the design doc | Pass/Fail |
| Cross-references resolvable | All internal links (`[[ref]]`, `[text](link)`) point to existing sections | Pass/Fail |

### Component Completeness
| Criterion | Check | Status |
|-----------|-------|--------|
| Every component defined | Each component has: **purpose**, **interface**, **dependencies** | Pass/Fail |

### Decision Completeness
| Criterion | Check | Status |
|-----------|-------|--------|
| Every decision documented | Each architectural decision includes: **decision**, **rationale**, **alternatives considered** | Pass/Fail |

### Contract Completeness
| Criterion | Check | Status |
|-----------|-------|--------|
| Interface contracts clear | For each interface: **parameters**, **return types**, **error modes** are specified | Pass/Fail |
| Data model complete | All entity **types/fields** and **relationships** are defined | Pass/Fail |

## Output Format
A structured readiness report:

```yaml
readiness_report:
  overall_status: pass | fail | partial
  criteria:
    - name: "Structural Completeness"
      status: pass | fail | n/a
      notes: "All sections contain content; no empty headings"
    - name: "Component Completeness"
      status: pass | fail | n/a
      notes: "Every component has purpose + interface + dependencies"
    - name: "Decision Completeness"
      status: pass | fail | n/a
      notes: "All decisions have rationale + alternatives"
    - name: "Contract Completeness"
      status: pass | fail | n/a
      notes: "All interfaces specify params, returns, error modes; data model defined"
  blockers: [string]           # Must resolve before coding can begin
  ready_sections: [string]   # Sections that meet all criteria
  incomplete_sections: [
    {name: "Section X", missing_elements: ["purpose", "interface"]}
  ]
```

## Safety Behavior
- If **overall_status = fail**: Block transition to coding, report blockers to user
- If **overall_status = partial**: Warn user, list incomplete sections, ask for confirmation before proceeding
- In auto mode: only proceeds if **overall_status = pass**

## Why This Matters for Local LLMs
When a local LLM tries to code from an incomplete design, it:
- **Hallucinates** missing interface details
- **Guesses** at error handling and edge cases
- **Forgets** earlier requirements mentioned in the doc

The gate catches these gaps **before** coding starts, while the full design is still in context. Once caught, the user can address gaps in focused chunk mode rather than debugging bad code later.
