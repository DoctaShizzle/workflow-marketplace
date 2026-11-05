---
id: SKL-003
name: bounded-context
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define clear boundaries for what the local LLM can reliably work on in a single context window. Prevents model losing-track by enforcing explicit scope limits."
dependencies: ["SKL-001"]
knowledgePacks: ["KP-001"]
---

# Skill: BoundedContext

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Starting any new work session | Declare working memory budget and max files |
| Expanding on existing design docs | Apply context anchor pattern |
| Writing or reviewing code beyond simple changes | Set section lock with scope boundaries |
| Model shows context degradation signals | Reduce active scope, establish anchor |

**Keywords:** `bounded`, `scope limit`, `context window`, "working memory", `section lock`, `anchor`
id: SKL-003
name: BoundedContext
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define clear boundaries for what the local LLM can reliably work on in a single context window. Prevents model losing-track by enforcing explicit scope limits."
dependencies: [SKL-001]
knowledgePacks: [KP-001]
---

# Skill: BoundedContext

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Starting any new work session | Declare working memory budget and max files |
| Expanding on existing design docs | Apply context anchor pattern |
| Writing or reviewing code beyond simple changes | Set section lock with scope boundaries |
| Model shows context degradation signals | Reduce active scope, establish anchor |

**Keywords:** `bounded`, `scope limit`, `context window`, "working memory", `section lock`, `anchor`
id: SKL-003
name: BoundedContext
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define clear boundaries for what the local LLM can reliably work on in a single context window. Prevents model losing-track by enforcing explicit scope limits."
dependencies: [SKL-001]
knowledgePacks: [KP-001]
---

# Skill: BoundedContext

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Starting any new work session | Declare working memory budget and max files |
| Expanding on existing design docs | Apply context anchor pattern |
| Writing or reviewing code beyond simple changes | Set section lock with scope boundaries |
| Model shows context degradation signals | Reduce active scope, establish anchor |

**Keywords:** `bounded`, `scope limit`, `context window`, "working memory", `section lock`, `anchor`

## Purpose
Define clear boundaries for what the local LLM can reliably work on in a single context window. Prevents the "model loses track" failure mode by enforcing explicit scope limits.

## When to Use
- Starting any new work session
- Expanding on an existing design document
- Writing or reviewing code beyond simple changes

## Core Principle

**The local LLM's effective working memory is ~2000-3000 tokens of active reasoning capacity**, not the model's token context window. Beyond that, fidelity drops sharply. This skill defines how to work within that constraint.

## Boundaries by Task Type

| Task Type | Context Budget | Max Files | Max Lines | Reliability |
|-----------|---------------|-----------|-----------|-------------|
| Simple code gen (new file) | 4096 tokens | 1 | 200 | >95% |
| Code explanation | 4096 tokens | 3 | 300 each | >90% |
| Focused refactor (same file) | 8192 tokens | 1 | 500 | >85% |
| Multi-file refactor | 4096 per pass | 5 per pass | 200 each | >80% with chunking |
| Architecture design | 4096 per section | 0 (docs) | N/A | >90% with chunks |
| Requirements analysis | 4096 tokens | 0 (docs) | 15 requirements max | >85% with list format |
| Market research synthesis | 4096 per source batch | 3 sources | N/A | >80% per batch |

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

## When to Stop and Chunk

Stop current work and invoke chunking when ANY of these hit:
- Working on >3 sections of a document simultaneously
- Document has been referenced >5 different ways in the session
- Model starts saying "as I mentioned earlier" about things you didn't mention
- User notices information was dropped between messages

## Recovery When Boundary Is Breached

If you detect the model has lost context:
1. **Stop** — do not continue from current state
2. **Restore** — load checkpoint file to re-establish anchor
3. **Restate** — explicitly write out what is known before proceeding
4. **Proceed** — continue with narrower scope than before
