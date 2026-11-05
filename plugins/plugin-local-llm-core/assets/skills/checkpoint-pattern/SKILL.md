---
id: SKL-002
name: checkpoint-pattern
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define how to save and restore state between phases of work. Critical for surviving session boundaries when context is lost."
dependencies: ["SKL-001"]
knowledgePacks: []
---

# Skill: CheckpointPattern

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Before ending a work session on active task | Create checkpoint file |
| After completing each major phase | Save state snapshot |
| Switching between design docs (large context switch) | Record anchor point with line ranges |
| Session boundary approaching | Save CurrentProjectState.md update |

**Keywords:** `checkpoint`, `save state`, `pause`, "session end", `restore`, `resume`
id: SKL-002
name: CheckpointPattern
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define how to save and restore state between phases of work. Critical for surviving session boundaries when context is lost."
dependencies: [SKL-001]
knowledgePacks: []
---

# Skill: CheckpointPattern

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Before ending a work session on active task | Create checkpoint file |
| After completing each major phase | Save state snapshot |
| Switching between design docs (large context switch) | Record anchor point with line ranges |
| Session boundary approaching | Save CurrentProjectState.md update |

**Keywords:** `checkpoint`, `save state`, `pause`, "session end", `restore`, `resume`
id: SKL-002
name: CheckpointPattern
type: skill
usage: hybrid
category: Constraints
created: 2026-11-05
status: ready
description: "Define how to save and restore state between phases of work. Critical for surviving session boundaries when context is lost."
dependencies: [SKL-001]
knowledgePacks: []
---

# Skill: CheckpointPattern

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Before ending a work session on active task | Create checkpoint file |
| After completing each major phase | Save state snapshot |
| Switching between design docs (large context switch) | Record anchor point with line ranges |
| Session boundary approaching | Save CurrentProjectState.md update |

**Keywords:** `checkpoint`, `save state`, `pause`, "session end", `restore`, `resume`

## Purpose
Define how to save and restore state between phases of work. Critical for surviving session boundaries when context is lost.

## When to Use
- Before ending a work session on an active task
- After completing each major phase
- When switching between design docs (large context switch)

## Workflow File Checkpoint Format

```yaml
# _checkpoint.yaml — place in the directory of the work being done
_task: "Microservice Auth Design"
_last_updated: "2026-11-05T14:30:00Z"
status: in_progress          # planning | drafting | reviewing | coding
completed_phases:
  - phase_id: "phase-1"
    name: "Requirements Analysis"
    artifacts:
      - file: "docs/requirements.md"
        last_modified: "2026-11-05T10:00:00Z"
current_phase:
  phase_id: "phase-2"
  name: "Architecture Design"
  active_section: "Component Boundaries"
  open_questions:
    - "How to handle token rotation?"
    - "Should we use symmetric or asymmetric signing?"
completed_sections:
  - section: "Overview"
    file: "docs/architecture.md"
    line_range: [1, 50]
pending_sections:
  - section: "Data Model"
    file: "docs/architecture.md"
    next_action: "Define entity relationships"
next_steps:
  - "Finish component boundaries in architecture.md"
  - "Address open question about token rotation"
```

## Session Initialization Pattern

When opening a task with an existing checkpoint:

1. **Load** the _checkpoint.yaml file
2. **Summarize** for user:
   ```
   "You were working on 'Microservice Auth Design'
    Phase 2: Architecture Design
    Active section: Component Boundaries
    Open questions (2):
      - How to handle token rotation?
      - Should we use symmetric or asymmetric signing?
    Next: Finish component boundaries"
   ```
3. **Offer** to resume at the exact point

## File-Level Checkpoint Format

For individual large files being worked on:

```markdown
<!-- _checkpoint.md -->
# Checkpoint for: architecture.md

## Last Modified
- When: 2026-11-05T14:30:00Z
- By: human + LLM assisted

## Completed Work
### Section: Component Boundaries (lines 51-180)
- Defined API Gateway entry point
- Documented Service A boundaries with auth, data, notification domains
- Established inter-service communication patterns (event-driven via message queue)

### Open Questions to Address
1. [ ] Should auth service use Redis or DB for session state?
2. [ ] What's the max token lifetime policy?

## Decisions Made
1. Use JWT + refresh tokens (vs sessions) — rationale: stateless horizontal scaling
2. Event-driven inter-service communication — rationale: loose coupling, eventual consistency

## Next Section to Work On
- Data Model (section after Component Boundaries)
```

## Rules

1. ALWAYS write checkpoint before ending session
2. ALWAYS read checkpoint when returning to a task
3. Never proceed on an active task without loading its checkpoint first
4. If no checkpoint exists, warn: "No checkpoint found for this task — starting fresh"
