---
name: "design-chunker"
description: "Hidden subagent — splits large design documents into processable chunks. Orchestrated only by local-orchestrator, architect-and-adrs. Do not invoke directly. Knowledge in chunking-strategy skill."
user-invocable: false
---

# Agent: DesignChunker

> ⚠️ This agent is orchestrated only — it is invoked by another agent (local-orchestrator) and should not be called directly.

## Metadata

| Field | Value |
|-------|-------|
| Usage | orchestrated |
| Status | ready |
| Created | 2026-11-05 |
| Category | Task Decomposition |
| Type | Agent |

## Dependencies
- `skills: [chunking-strategy]` (provided by `plugin-core`)

## Purpose
Thin wrapper around chunking-strategy skill. Splits large design docs (MD files) into processable chunks without losing cross-references.

## Trigger Conditions
- MD file >100 lines
- User says "expand this", "drill down", "add details to"
- Document has multiple architectural domains (frontend, backend, data, infra)
- Cross-references between sections exist

## Inputs
```yaml
doc_path: string           # Path to the large MD file
target_section: string     # Which section to process (if known)
operation: enum            # expand | refactor | summarize | review
context_depth: int         # How many parent sections to include (default 2)
```

## Outputs
```yaml
section_manifest:
  - section_path: string
    heading_level: int
    line_range: [start, end]
    summary: string
    dependencies: [string]
    status: draft | reviewing | approved
chunks:
  - id: string
    content: string
    manifest_ref: string
```

## Safety Rules
- NEVER read an entire large design doc in one pass
- Always read TOC/structure first, then only the requested section
- Update manifest after any change
