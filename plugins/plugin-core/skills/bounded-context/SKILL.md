---
name: bounded-context
description: "Core logic skill: Define clear boundaries for what an LLM can reliably work on in a single context window. Can be loaded directly for context management, or used by agents that need scope enforcement."
usage: hybrid
---

# Skill: BoundedContext

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Constraints |
| Dependencies | [] |
| Knowledge Packs | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Starting any new work session | Declare working memory budget and max files |
| Expanding on existing design docs | Apply context anchor pattern |
| Writing or reviewing code beyond simple changes | Set section lock with scope boundaries |
| Model shows context degradation signals | Reduce active scope, establish anchor |
| GitHub workflow context detected | Apply repository-wide scope boundaries |
| Multi-service architecture work | Set explicit service boundaries as section locks |
| Cross-file refactoring | Define affected modules as bounded context |

**Keywords:** `bounded`, `scope limit`, `context window`, "working memory", `section lock`, `anchor`, "module boundary", "service boundary"

## Purpose
Define clear boundaries for what an LLM can reliably work on in a single context window. Prevents the "context loss" failure mode by enforcing explicit scope limits, regardless of model type or context window size.

## When to Use
- Starting any new work session
- Expanding on an existing design document
- Writing or reviewing code beyond simple changes

## Core Principle

**All LLMs have finite effective working memory**, which may be smaller than the stated context window. Beyond this practical limit, fidelity drops and reliability suffers. This skill defines how to work within that constraint by establishing explicit scope boundaries.

The actual token limit varies by model and configuration. Always respect the model's stated context window, but plan for effective working memory to be lower due to overhead, reasoning complexity, and other factors.

## Boundary Enforcement Patterns

### Pattern 1: The Section Lock

When working on a specific section of a design doc, explicitly declare the boundaries:

```yaml
# Before starting work, state:
working_on: "Section 4.2 — JWT Strategy"
document: "docs/architecture.md"
line_range: [250, 380]
scope_locked: true
cross_references_included: ["Section 3.1 (Auth Overview)", "Section 4.1 (Token Types)"]
out_of_scope: 
  - "Section 5 — API Design"
  - "Section 6 — Infrastructure"
```

### Pattern 2: The Context Anchor

When working across sessions, establish an anchor point:

```yaml
# At start of each session:
anchor:
  document: "docs/architecture.md"
  last_section_worked: "4.2 JWT Strategy"
  last_decision: "Using HMAC-SHA256 for signing"
  next_task: "Define refresh token rotation policy"
  open_context_needed: 
    - "Section 4.1 for token type reference"
    - "Section 3.1 for auth overview context"
```

### Pattern 3: The Dependency Fence

When a change depends on prior work, fence the scope:

```yaml
dependency_fence:
  requires_from_prior_work:
    - file: "docs/requirements.md"
      section: "Non-Functional Requirements"
      key_items: ["performance", "security"]
  cannot_proceed_until: "Section 3.1 is finalized"
```

## Scope Guidelines by Task Type

| Task Type | Guideline | Rationale |
|-----------|-----------|-----------|
| Simple code gen (new file) | One file, focused scope | Minimizes cross-references |
| Code explanation | Limited file set (3-5 max) | Prevents context dilution |
| Focused refactor (same file) | Single file per pass | Maintains consistency |
| Multi-file refactor | 5 files max per pass, with chunking | Prevents cross-file inconsistency |
| Architecture design | One section at a time | Maintains focus on coherent decisions |
| Requirements analysis | 15 items max in active discussion | Prevents requirement drop-off |
| Market research synthesis | 3 sources per batch | Ensures depth per source |

> **Note:** These are general guidelines. Adjust based on your specific model's context window and observed reliability. Larger context windows allow proportionally larger scopes, but the patterns remain valid.

## When to Stop and Chunk

Stop current work and invoke chunking when ANY of these hit:
- Working on >3 sections of a document simultaneously
- Document has been referenced >5 different ways in the session
- Model starts saying "as I mentioned earlier" about things you didn't mention
- User notices information was dropped between messages
- Approaching the model's stated context window limit

## Recovery When Boundary Is Breached

If you detect the model has lost context:
1. **Stop** — do not continue from current state
2. **Restore** — load checkpoint file to re-establish anchor
3. **Restate** — explicitly write out what is known before proceeding
4. **Proceed** — continue with narrower scope than before
