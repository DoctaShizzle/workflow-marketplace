---
name: design-documentation
description: "Core logic skill: Maintain structured design documents as historical decision logs. Can be loaded directly for document creation, or orchestrated by agents like design-studio and design-orchestration."
usage: hybrid
---

# Skill: Design Documentation

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Integration |
| Dependencies | [design-orchestration, templates, checkpoint-pattern] |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User creates/edits a design doc (ADR, spec, architecture.md) | Apply structured historical log template |
| User says "document this decision", "record rationale" | Add entry to decision log |
| Design work spans multiple sessions | Ensure continuity in historical log |
| User says "ADR for", "design doc for" | Create new structured document |
| Design changes are requested | Update decision log with new context and rationale |
| Multi-person design collaboration | Maintain single source of truth with full history |

**Keywords:** `design doc`, `ADR`, `architecture`, `decision log`, `rationale`, "document decision", "historical", "log", "design history", "record decision"`

## Purpose
Enforce a **structured historical log pattern** for design documents, ensuring every decision, option considered, and rationale is preserved chronologically. Prevents design documents from becoming messy mix of thinking and final decisions without clear evolution path.

> **⚠️ This addresses the user's specific need** for Factorio and other projects where design docs need to show the **journey**, not just the destination.

## When to Use
- Creating any design document (ADR, specification, architecture overview)
- Documenting design decisions
- Maintaining history of design evolution
- Onboarding new team members to existing designs
- Reviewing past decisions and their rationale

## The Historical Log Pattern

### **Core Principle**
Design documents should be **living histories**, not just snapshots of the current state. Every decision, alternative considered, and rationale should be preserved to:
- Understand **why** decisions were made
- Track **evolution** of thinking
- Enable **better future decisions** based on past context
- Support **new team member onboarding**

### **Document Structure**

Every design document MUST follow this structure (see `TPL-structured-design-log.md` in templates/references/):

```markdown
# [Project/Feature Name] - Design Document

**Status:** Draft | In Review | Approved | Deprecated
**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD
**Author:** [Name]
**Related Documents:** [list of links]

---

## Executive Summary
[2-3 sentence overview of the project and its current state]

---

## Decision Log

### [YYYY-MM-DD] - [Decision Title]
**Context:** [The problem, opportunity, or requirement being addressed]
**Status:** Proposed | Accepted | Rejected | Superseded

**Options Considered:**
1. **Option A** - [Brief description]
   - Pros: [list]
   - Cons: [list]
   - Complexity: High | Medium | Low
   - Estimated Effort: [time/lines]

2. **Option B** - [Brief description]
   - Pros: [list]
   - Cons: [list]
   - Complexity: High | Medium | Low

**Decision:** [Chosen option - reference Option ID]
**Rationale:** [Why this option - reference constraints, stakeholder needs, KP-001, etc.]
**Consequences:** 
   - Positive: [list]
   - Negative: [list]
   - Trade-offs: [list]

**Implementation Notes:** [Technical details, if any]

**Related Decisions:** [Links to other decision IDs in this or other documents]

**Open Questions:** [Unresolved items]
- [ ] Question 1
- [ ] Question 2

**Revisions:** [Chronological list of changes to this decision]
- [YYYY-MM-DD] - Updated rationale based on [new information]
- [YYYY-MM-DD] - Added constraint: [new constraint]
- [YYYY-MM-DD] - Changed priority from Should to Must

---

## Current Design State
[Summary of the current, approved design - updated as decisions are accepted]

---

## Appendices
- [Appendix A: Technical Details]
- [Appendix B: References]
```

## Decision Entry Template

When adding a new decision to the log, use this format:

```markdown
### [YYYY-MM-DD] - [Decision Title]
**Context:** [Why is this decision needed? What problem does it solve?]
**Status:** Proposed | Accepted | Rejected | Superseded

**Options Considered:**
[List all viable options with brief analysis]

**Decision:** [The chosen option]
**Rationale:** [Detailed reasoning - reference requirements, constraints, stakeholder needs]
**Consequences:** [What will happen as a result of this decision?]

**Related Decisions:** [Links to other relevant decisions]
**Open Questions:** [What's still unknown?]
**Revisions:** [History of changes to this decision entry]
```

## Example: Factorio Ore Processing Mod

```markdown
# Ore Processing Automation - Design Document

Status: Approved
Created: 2024-11-06
Last Updated: 2024-11-08
Author: Stijn
Related Documents: [Factorio Modding Guidelines](link)

---

## Executive Summary
This mod adds automated ore processing capabilities to Factorio, allowing players to create smelting and crafting automation without manual item insertion. The design evolved from a simple single-building approach to a modular system based on stakeholder feedback and technical constraints.

---

## Decision Log

### 2024-11-06 - Ore Processing Pipeline Architecture
**Context:** Need to automate iron ore → iron plate production with minimal player intervention. Players currently have to manually insert ore into smelters, which is tedious.
**Status:** Accepted

**Options Considered:**
1. **Single Mega-Building** - One entity handles smelting and crafting
   - Pros: Simple for players, compact footprint
   - Cons: Hard to balance, inflexible, doesn't match Factorio's modular philosophy
   - Complexity: Medium
   - Estimated Effort: 200 lines of Lua

2. **Modular Pipes** - Separate smelter + assembler with conveyor belts
   - Pros: Matches Factorio's existing mechanics, flexible, realistic, easy to understand
   - Cons: Takes more space, more entities to manage
   - Complexity: Low
   - Estimated Effort: 150 lines of Lua

3. **Bot-Based System** - Use logistics bots for transport between entities
   - Pros: No belt spaghetti, scalable, modern Factorio mechanic
   - Cons: Requires bot setup, higher UPS impact, more complex for new players
   - Complexity: Medium
   - Estimated Effort: 180 lines of Lua

**Decision:** Option 2 - Modular Pipes
**Rationale:** 
- Best matches Factorio's existing mechanics and player expectations
- Lower complexity for players to understand and use
- Each component can be upgraded independently (constraint: max 5 files per PR per KP-001)
- Lower UPS impact than bot-based
- More flexible for future expansion

**Consequences:**
- Positive: Players familiar with Factorio will immediately understand the concept
- Positive: Easy to add new materials later (iron, copper, stone, etc.)
- Negative: Will require more space in player bases
- Negative: Need to handle belt throughput calculations
- Trade-offs: Slightly more entities, but better performance

**Implementation Notes:**
- Use Factorio's built-in inserter and belt entities
- Add custom GUI for configuration
- Implement circuit network control for advanced users

**Related Decisions:** 
- 2024-11-07 - Circuit Network Control (this document)
- ADR-005 - Power Consumption Standard (power-standard.md)

**Open Questions:**
- [x] How to handle ore variants (iron, copper, etc.)? → Resolved: Configurable recipes
- [ ] Should we support circuit network control in v1?
- [ ] What's the maximum throughput per smelter?

**Revisions:**
- 2024-11-07 - Added implementation notes based on prototype testing
- 2024-11-08 - Updated rationale to include KP-001 constraint reference

---

### 2024-11-07 - Circuit Network Control
**Context:** Players want to control ore processing dynamically based on inventory levels.
**Status:** Proposed

**Options Considered:**
1. **No circuit control** - Simple on/off
2. **Basic circuit control** - Read inventory, enable/disable
3. **Advanced circuit control** - Full Factorio circuit network integration

**Decision:** Option 3 - Advanced circuit control
**Rationale:** Matches player expectations for Factorio mods, enables creative factory designs
**Consequences:** Higher complexity, but more powerful
**Related Decisions:** 2024-11-06 - Ore Processing Pipeline Architecture

---

## Current Design State

**Architecture:** Modular pipeline with separate smelter and assembler entities
**Transport:** Conveyor belts with inserters
**Control:** Advanced circuit network integration (planned for v1.1)
**Materials:** Configurable support for all Factorio ore types
**Performance:** Target 60 FPS with 1000 entities

---

## Appendices

### Appendix A: Technical Implementation
- Entity definitions in `prototypes/entity.lua`
- Circuit network logic in `control.lua`
- GUI definitions in `prototypes/gui.lua`

### Appendix B: Testing Checklist
- [ ] Basic ore processing works
- [ ] Multiple materials supported
- [ ] Performance at scale
- [ ] Circuit network control (v1.1)
```

## Integration with Other Skills

| Skill | Integration Point |
|-------|-------------------|
| `design-orchestration` | Provides the structured decision log format |
| `templates` | Provides the `TPL-structured-design-log.md` template |
| `checkpoint-pattern` | Ensures document state is saved between sessions |
| `brainstorming-strategy` | Feeds options into decision log |
| `requirement-elicitation` | Feeds requirements context into decisions |
| `consistency-check` | Validates no contradictions in decision log |

## Workflow Integration

### With design-orchestration:
1. **Phase 1 (SCOPE):** Create initial document with problem statement
2. **Phase 2 (BRAINSTORM):** Add options to decision log
3. **Phase 3 (REQUIREMENTS):** Add requirements context to decisions
4. **Phase 4-6:** Continue adding decisions as design evolves

### With design-studio:
The agent guides users to create documents in this format, prompting for:
- Context for each decision
- Options considered
- Rationale
- Consequences
- Related decisions

## Maintenance Rules

1. **ALWAYS add a new decision entry** when making a design choice
2. **NEVER delete old decisions** - mark as Superseded instead
3. **ALWAYS include rationale** - future you (or others) need to understand why
4. **ALWAYS link related decisions** - maintain traceability
5. **Update Current Design State** after each accepted decision
6. **Review Open Questions** at start of each session
7. **Use Revisions section** to track changes to decisions over time

## Quality Metrics

- [ ] Every decision has explicit context
- [ ] Multiple options considered for non-trivial decisions
- [ ] Rationale references requirements, constraints, or KP-001
- [ ] Consequences (positive and negative) documented
- [ ] Related decisions are linked
- [ ] Open questions are tracked
- [ ] Revisions are logged chronologically
- [ ] Current Design State is up-to-date
- [ ] No deleted decisions (only Superseded)
