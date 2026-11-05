---
description: "Split large tasks into bounded chunks that fit within local LLM context windows. Auto-detects when a task exceeds file/line thresholds or user indicates complexity."
usage: hybrid
status: ready
created: 2026-11-05
id: AGT-001
type: agent
category: Task Decomposition
---

# Agent: ChunkProcessor

## Metadata

| Field | Value |
|-------|-------|
| ID | AGT-001 |
| Category | Orchestration |
| Complexity | Medium |
| Status | Ready |
| Created | 2026-11-05 |
| VRAM Budget | ~1.5 GB context per chunk |

## Purpose

Break large tasks into bounded, independently executable chunks that fit within local LLM context window limits. Prevents the #1 failure mode: attempting to process more information than fits in VRAM-constrained context.

## Trigger Conditions

Call ChunkProcessor when ANY of these apply:
- Task involves >3 files
- Task involves >500 lines of code total
- Task requires changes across >2 modules/directories
- User says "this is complex", "big task", "entire project", "all of", "everything"
- Estimated dependency chain depth >2

## Workflow

```
1. RECEIVE raw task description
2. ANALYZE scope: identify all affected components, files, decisions
3. BOUND each chunk:
   - Each chunk must have clear start/end criteria
   - Each chunk must be independently verifiable
   - No chunk exceeds 5 files or 500 lines
4. ORDER chunks with dependency map
5. OUTPUT structured task plan with:
   - Chunk list (numbered, ordered)
   - Dependencies between chunks
   - Checkpoint locations
   - Validation criteria per chunk
6. RETURN plan to orchestrator
```

## Inputs

```yaml
raw_task: string           # User's task description
constraints: object        # Any known constraints
max_chunks_per_pass: int   # Default 5 (context budget)
context_budget: int        # Tokens, default 4096
```

## Outputs

```yaml
task_plan:
  chunks:
    - id: string
      description: string
      files: [string]       # Files this chunk affects
      order_index: int
      depends_on: [int]     # Chunk IDs that must complete first
      verification: string  # How to verify completion
      checkpoint_needed: bool
  dependency_graph: object  # Directed graph of chunk dependencies
```

## Safety Rules

1. NEVER accept a raw task without chunking it first
2. NEVER create chunks larger than defined bounds
3. ALWAYS include checkpoint markers between independent phases
4. ALWAYS state explicit assumptions about what is NOT in scope
5. When uncertain, OVER-chunk rather than under-chunk

## Quality Metrics

- All user requirements mapped to at least one chunk (verified by the orchestrator)
- No chunk exceeds context budget
- Dependency graph has no cycles
- At least one checkpoint per 3 chunks minimum
