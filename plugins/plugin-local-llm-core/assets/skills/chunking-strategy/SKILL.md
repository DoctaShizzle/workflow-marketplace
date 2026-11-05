---
id: SKL-001
name: chunking-strategy
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Method for splitting large tasks, documents, or codebases into bounded chunks that fit within local LLM context window limits."
dependencies: []
knowledgePacks: ["KP-001"]
---

# Skill: ChunkingStrategy

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Task involves >500 lines of content | Apply chunking strategies |
| More than 3 files involved | Activate chunking before processing |
| Work spans multiple architectural domains | Use vertical slicing approach |
| Model shows signs of context degradation | Chunk into smaller units |

**Keywords:** `chunk`, `split`, `break down`, `bounded scope`, "large task", "big task"
id: SKL-001
name: ChunkingStrategy
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Method for splitting large tasks, documents, or codebases into bounded chunks that fit within local LLM context window limits."
dependencies: []
knowledgePacks: [KP-001]
---

# Skill: ChunkingStrategy

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Task involves >500 lines of content | Apply chunking strategies |
| More than 3 files involved | Activate chunking before processing |
| Work spans multiple architectural domains | Use vertical slicing approach |
| Model shows signs of context degradation | Chunk into smaller units |

**Keywords:** `chunk`, `split`, `break down`, `bounded scope`, "large task", "big task"
id: SKL-001
name: ChunkingStrategy
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Method for splitting large tasks, documents, or codebases into bounded chunks that fit within local LLM context window limits."
dependencies: []
knowledgePacks: [KP-001]
---

# Skill: ChunkingStrategy

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Task involves >500 lines of content | Apply chunking strategies |
| More than 3 files involved | Activate chunking before processing |
| Work spans multiple architectural domains | Use vertical slicing approach |
| Model shows signs of context degradation | Chunk into smaller units |

**Keywords:** `chunk`, `split`, `break down`, `bounded scope`, "large task", "big task"

## Purpose
The method for splitting large tasks, documents, or codebases into bounded chunks that fit within local LLM context window limits.

## When to Use

This skill applies whenever:
- A task involves more than 500 lines of content total
- More than 3 files are involved
- The work spans multiple architectural domains
- You feel the model "losing track" mid-task

## Chunking Strategies

### Strategy 1: Horizontal Slicing (For Documents)

Split a large document by logical sections. Each chunk is independently complete.

**Best for:** Design docs, ADRs, specification documents
```
Example: Splitting a 50-section architecture doc
┌─ Section 1-5: Overview & Goals ──────────────┐
│ - Architecture vision                          │
│ - Non-functional requirements                   │
│ - Scope boundaries                              │
│ - Glossary                                      │
└────────────────────────────────────────────────┘
┌─ Section 6-12: Component Design ──────────────┐
│ - API Gateway design                            │
│ - Service A internal architecture               │
│ - Service B internal architecture               │
└────────────────────────────────────────────────┘
... (repeat)

Each chunk has its own complete structure.
Cross-references preserved in a separate manifest.
```

### Strategy 2: Vertical Slicing (For Code)

Split by feature/user story, not by layer. Each slice is independently deployable.

**Best for:** Feature implementation, refactoring
```
Example: Splitting a feature across layers
Vertical Slice 1: User Registration
┌───────────────────────────────────────────────┐
│ Controller layer (add new endpoint)            │
│ Service layer (add business logic)             │
│ Repository layer (add data access)             │
│ Test layer (add tests for this feature)        │
└───────────────────────────────────────────────┘

All changes in ONE slice are a complete, testable unit.
```

### Strategy 3: Depth-First Chunking (For Drill-Down)

Work top-down through hierarchical documents. Each level is processed independently.

**Best for:** Your primary workflow — brainstorm → drill down
```
Level 1: Document Overview
  ├── Section A: Auth Design
  │   ├── Subsection A1: JWT Strategy       ← Process this one
  │   ├── Subsection A2: Refresh Tokens     ← Then this one
  │   └── Subsection A3: Token Storage      ← Then this one
  ├── Section B: Data Design
  │   ├── Subsection B1: Schema             ← Next session
  │   └── ...
  └── Section C: API Design
```

### Strategy 4: Dependency-Ordered Chunking (For Complex Tasks)

Order chunks by their dependency graph. Cannot process chunk N until chunks 1..N-1 are complete.

**Best for:** Multi-step refactoring, phased implementation
```
Order: 1 → 2 → 3 → 4
(Chunk 3 depends on output of chunks 1 and 2)
```

## Sizing Rules

| Chunk Type | Max Size | Rationale |
|------------|----------|-----------|
| Design doc section | ~3KB (800-1500 words) | Fits in Qwen35B context with manifest overhead |
| Code file edit | 200 lines max | Leaves room for surrounding context |
| Code review pass | 5 files max | Each file understood, not just skimmed |
| Research search | 3 sources per pass | Synthesis quality drops after 3 |
| Requirements list | 8 items max | Beyond this, items are dropped |

## Manifest Pattern

Every chunked document MUST have a manifest:

```yaml
manifest:
  title: "Architecture Design — Microservice X"
  version: 1
  last_updated: 2026-11-05
  
  sections:
    - id: sec-1
      heading: "Overview"
      path: "docs/architecture.md"
      line_range: [1, 50]
      summary: "Vision, goals, NFRs"
      status: approved
      dependencies: []
      
    - id: sec-2
      heading: "Component Design"
      path: "docs/architecture.md"
      line_range: [51, 180]
      summary: "Service boundaries and interfaces"
      status: draft
      dependencies: [sec-1]
```

## Chunking Checklist

Before chunking a large task:
- [ ] All sections/units identified
- [ ] Dependencies mapped
- [ ] Manifest created with summaries
- [ ] Each chunk sized within limits above
- [ ] Each chunk has independent verification criteria
