---
name: phased-planning
description: "Core logic skill: Method for decomposing large tasks into phased execution plans with checkpoints. Can be loaded directly for planning, or orchestrated by agents like phased-planner."
usage: hybrid
---

# Skill: Phased Planning

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Orchestration |
| Dependencies | [chunk-processor] (agent), [chunking-strategy, checkpoint-pattern] (skills) |
| Knowledge Packs | [KP-001] (constraints in `../core-constraints/references/KP-001.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Chunk-processor output has >5 chunks | Requires phased decomposition |
| Task involves architectural decisions (multiple valid approaches) | Use phased planning for option evaluation |
| Any chunk depends on a prior chunk's OUTPUT (not just input) | Phase boundaries needed |
| User mentions "step by step", "phased", "incremental" | Auto-detect phased planning intent |
| GitHub milestones defined | Map milestones to phases |
| PR requires multi-step deployment | Create phase per deployment step |
| Cross-service changes | Phase by service dependency order |

**Keywords:** `phase`, `step by step`, `phased planning`, `incremental`, `multi-phase`, "phase decomposition", "milestone", "deployment phase"

## Purpose
Decompose large tasks into phased execution plans with explicit checkpoints, state transfers, and validation gates. Ensures large tasks survive across limited memory sessions and each phase stays within local-LLM context limits.

## When to Use
- Any chunk-processor plan with >5 chunks
- Cross-chunk dependencies exist
- User wants a structured, multi-phase approach

## Phased Decomposition Workflow

### PHASE 1 — Requirement Mapping
1. Map each user requirement to specific chunks (from chunk-processor)
2. Identify implicit requirements (common failure patterns)
3. Create a requirement-to-chunk traceability matrix

### PHASE 2 — Phase Decomposition
4. Group chunks into phases with clear phase boundaries
5. For each phase define:
   - **Objectives**: What this phase accomplishes
   - **Prerequisites**: What must exist before starting
   - **Outputs**: What is produced/modified
   - **Exit criteria**: How we know the phase is complete
6. Design state transfer between phases (what state moves from one phase to the next)

### PHASE 3 — Checkpoint Design
7. Insert explicit checkpoints at every phase boundary
8. For each checkpoint define:
   - State snapshot format (what to save)
   - What to save/restore (files, decisions, constraints)
   - How to verify correctness after restore
9. Design rollback strategy for failed phases

### PHASE 4 — Validation Gate Design
10. Add validation gates before each phase starts
11. Define what checks run at each gate (pre-flight criteria)
12. Define what happens if a gate fails (stop, report, remediate)

## Output Format
A structured execution plan:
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
      validation_gates: [object]  # Gate checks
  state_transfers: []       # How state moves between phases
  rollback_strategy: object
  dependency_map: object
```

## Safety Rules
1. NEVER produce a plan without explicit phase boundaries
2. ALWAYS include exit criteria for every phase
3. ALWAYS design state transfer between phases explicitly
4. ALWAYS include at least one validation gate before any implementation phase
5. If requirements >8, defer to local-orchestrator for RequirementsTraceability

## Quality Metrics
- Every requirement traced to at least one phase
- No phase has more than 3 dependencies on prior phases
- Every phase has verifiable exit criteria
- State transfers are complete (no information loss between phases)
