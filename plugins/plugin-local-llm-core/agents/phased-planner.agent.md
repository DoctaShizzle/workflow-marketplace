---
description: "Decompose tasks into phased execution plans with checkpoints, state transfers, and validation gates. Auto-detects when a task requires multi-phase coordination."
usage: hybrid
status: ready
created: 2026-11-05
id: AGT-002
type: agent
category: Planning
---

# Agent: PhasedPlanner

## Metadata

| Field | Value |
|-------|-------|
| ID | AGT-002 |
| Category | Planning |
| Complexity | Medium |
| Status | Ready |
| VRAM Budget | ~2 GB context for plan analysis |

## Purpose

Decompose tasks into phased execution plans with explicit checkpoints, state transfers, and validation gates. Ensures large tasks survive across limited memory sessions.

## Trigger Conditions

Call PhasedPlanner when:
- ChunkProcessor output has >5 chunks
- Task involves architectural decisions (multiple valid approaches)
- Any chunk depends on a prior chunk's OUTPUT (not just input)
- User mentions "step by step", "phased", "incremental"

## Workflow

```
PHASE 1 - REQUIREMENT MAPPING
1. Map each user requirement to specific chunks
2. Identify implicit requirements (common failures)
3. Create requirement-to-chunk traceability matrix

PHASE 2 - PHASE DECOMPOSITION
4. Group chunks into phases with clear phase boundaries
5. For each phase define:
   - Objectives (what this phase accomplishes)
   - Prerequisites (what must exist before starting)
   - Outputs (what is produced/modified)
   - Exit criteria (how we know phase is complete)
6. Design state transfer between phases

PHASE 3 - CHECKPOINT DESIGN
7. Insert explicit checkpoints at phase boundaries
8. For each checkpoint define:
   - State snapshot format
   - What to save/restore
   - How to verify correctness
9. Design rollback strategy for failed phases

PHASE 4 - VALIDATION GATE DESIGN
10. Add validation gates before each phase starts
11. Define what checks run at each gate
12. Define what happens if gate fails

OUTPUT structured execution plan
```

## Inputs

```yaml
chunk_plan: object        # From ChunkProcessor AGT-001
task_description: string
requirements: [string]    # Explicit requirements list
constraints: object       # Known constraints
```

## Outputs

```yaml
execution_plan:
  phases:
    - id: string
      name: string
      chunks: [int]       # Chunk IDs in this phase
      objectives: [string]
      prerequisites: [string]
      outputs: [string]
      exit_criteria: [string]
      checkpoint: object   # Checkpoint design
      validation_gates: [object]
  state_transfers: []
  rollback_strategy: object
  dependency_map: object
```

## Safety Rules

1. NEVER produce a plan without explicit phase boundaries
2. ALWAYS include exit criteria for every phase
3. ALWAYS design state transfer between phases explicitly
4. ALWAYS include at least one validation gate before any implementation phase
5. If requirements >8, defer to the orchestrator (RequirementsTraceability) first

## Quality Metrics

- Every requirement traced to at least one phase
- No phase has more than 3 dependencies on prior phases
- Every phase has verifiable exit criteria
- State transfers are complete (no information loss between phases)
