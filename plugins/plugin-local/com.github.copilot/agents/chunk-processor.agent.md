---
name: "chunk-processor"
description: "Hidden subagent — splits large tasks into bounded chunks that fit within local LLM context windows. Orchestrated only by local-orchestrator. Do not invoke directly. Knowledge in chunking-strategy skill."
usage: orchestrated
status: ready
created: 2026-11-05
user-invocable: false
---

# Agent: ChunkProcessor

> ⚠️ This agent is orchestrated only — it is invoked by another agent (local-orchestrator) and should not be called directly.

## Metadata

| Field | Value |
|-------|-------|
| Category | Orchestration |
| Complexity | Medium |
| Type | Agent |
| Status | Ready |
| Created | 2026-11-05 |
| VRAM Budget | ~1.5 GB context per chunk |

## Dependencies
- **Skills:** chunking-strategy (`skills/chunking-strategy/SKILL.md`)

## Purpose
Thin wrapper around chunking-strategy skill. Splits large tasks into bounded, independently executable chunks that fit within local LLM context window limits.

## Trigger Conditions
- Task involves >3 files
- Task involves >500 lines of code total
- Task requires changes across >2 modules/directories
- User says "this is complex", "big task", "entire project", "all of", "everything"
- Estimated dependency chain depth >2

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
