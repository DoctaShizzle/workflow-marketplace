---
name: TPL-structured-design-log
description: "Template: Structured design document with historical decision log. Use this template when creating any design document (ADR, specification, architecture) to maintain a clear history of decisions and their evolution."
---

# Template: Structured Design Document with Historical Log

> **Use this template for:** ADRs, Architecture Specifications, Design Documents, Feature Specifications
> **Purpose:** Maintain a clear, chronological history of design decisions and their evolution
> **Related Skill:** design-documentation

---

## How to Use This Template

1. **Copy this file** to your project's docs folder with a descriptive name
2. **Fill in the metadata** at the top
3. **Add decision entries** in the Decision Log section as you make design choices
4. **Update Current Design State** after each accepted decision
5. **Never delete old decisions** - mark them as "Superseded" instead

---

# [Project/Feature Name] - Design Document

**Status:** Draft | In Review | Approved | Deprecated
**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD
**Author:** [Your Name]
**Related Documents:** 
- [Link to related document 1]
- [Link to related document 2]

---

## Executive Summary

[Write 2-3 sentences summarizing:]
- What this project/feature is
- What problem it solves
- Current status (design phase, implementation phase, etc.)

**Example:**
> "This document describes the automated ore processing system for Factorio. It addresses the problem of manual ore insertion being tedious for players. The design has been approved and is ready for implementation."

---

## Decision Log

> **Add a new decision entry for EVERY design choice**
> **Never delete old decisions - use Status: Superseded**
> **Link related decisions to maintain traceability**

### [YYYY-MM-DD] - [Decision Title]

**Context:** [Why is this decision needed? What problem does it solve? What opportunity does it address?]

**Status:** Proposed | Accepted | Rejected | Superseded

**Options Considered:**
[List all viable options you considered. For each option, include:]
- **Option [ID]:** [Brief name]
  - **Description:** [What is this option?]
  - **Pros:** [List advantages]
  - **Cons:** [List disadvantages]
  - **Complexity:** High | Medium | Low
  - **Estimated Effort:** [Time, lines of code, or other metric]

**Decision:** [Which option did you choose? Reference the Option ID]

**Rationale:** [Detailed reasoning for the choice. Reference:]
- Requirements (from requirement-elicitation)
- Constraints (from requirement-elicitation)
- Stakeholder needs
- KP-001 constraints (context limits, etc.)
- Any other relevant factors

**Consequences:**
- **Positive:** [What good things will happen?]
- **Negative:** [What bad things might happen?]
- **Trade-offs:** [What are you giving up?]

**Implementation Notes:** [Technical details, if applicable]
- File locations
- Key functions/classes
- Integration points
- Configuration requirements

**Related Decisions:** [Links to other decisions in this or other documents]
- [YYYY-MM-DD - Decision Title (this document)](#link)
- [ADR-XXX - Related Decision (other document)](link)

**Open Questions:** [What's still unknown or undecided?]
- [ ] Question 1 - [Brief description]
- [ ] Question 2 - [Brief description]

**Revisions:** [Chronological history of changes to this decision]
- [YYYY-MM-DD] - [What changed and why]
- [YYYY-MM-DD] - [What changed and why]

---

---

## Current Design State

> **Update this section after each Accepted decision**
> **This is the "current truth" - the approved design**

[Summarize the current, approved design in these sections:]

### Architecture Overview
[High-level description of the design]

### Key Components
[List main components with brief descriptions]

### Data Flow
[How data/control flows through the system]

### Interfaces
[Key interfaces and their contracts]

### Configuration
[Configurable aspects of the design]

---

## Appendices

> **Use appendices for detailed technical information**

### Appendix A: Technical Implementation Details
- File structure
- Key code locations
- Dependencies

### Appendix B: Testing Strategy
- Test cases
- Testing approach
- Validation methods

### Appendix C: Performance Considerations
- Performance targets
- Optimization strategies
- Benchmarking results

### Appendix D: References
- Related documents
- External resources
- Standards compliance

---

## Maintenance Checklist

Before finalizing any design document:

- [ ] Every non-trivial decision has a dedicated entry in Decision Log
- [ ] Each decision entry has: Context, Options, Decision, Rationale, Consequences
- [ ] Options considered are genuinely different (not straw men)
- [ ] Rationale references specific requirements, constraints, or principles
- [ ] Consequences include both positive and negative impacts
- [ ] Related decisions are linked
- [ ] Open questions are tracked
- [ ] Revisions are logged chronologically
- [ ] Current Design State is up-to-date
- [ ] No decisions are deleted (only marked as Superseded)
- [ ] All stakeholders have reviewed and approved Accepted decisions

---

## Quick Reference: Decision Status Meanings

| Status | Meaning | When to Use |
|--------|---------|-------------|
| **Proposed** | Decision is being considered | Initial state when decision is first documented |
| **Accepted** | Decision is approved and will be implemented | After stakeholder approval |
| **Rejected** | Decision was considered but not chosen | When a better option exists |
| **Superseded** | Decision was replaced by a new decision | When circumstances change and decision is no longer valid |

---

## Quick Reference: Complexity Levels

| Level | Description | Example Effort |
|-------|-------------|----------------|
| **Low** | Simple change, minimal impact | < 1 hour, < 50 lines |
| **Medium** | Moderate change, some impact | 1-4 hours, 50-200 lines |
| **High** | Complex change, significant impact | > 4 hours, > 200 lines |

---

## Example Entry

### 2024-11-06 - Ore Processing Pipeline Architecture

**Context:** Need to automate iron ore → iron plate production with minimal player intervention. Players currently have to manually insert ore into smelters and plates into assemblers, which is tedious and breaks immersion.

**Status:** Accepted

**Options Considered:**
- **Option A: Single Mega-Building**
  - **Description:** One custom entity that handles both smelting and crafting internally
  - **Pros:** Simple for players, compact footprint, easy to understand concept
  - **Cons:** Hard to balance, inflexible, doesn't match Factorio's modular philosophy
  - **Complexity:** Medium
  - **Estimated Effort:** 200 lines of Lua, 3 days

- **Option B: Modular Pipes**
  - **Description:** Separate smelter + assembler entities connected by conveyor belts and inserters
  - **Pros:** Matches Factorio's existing mechanics, flexible, realistic, easy to understand
  - **Cons:** Takes more space, more entities to manage, belt throughput calculations
  - **Complexity:** Low
  - **Estimated Effort:** 150 lines of Lua, 2 days

- **Option C: Bot-Based System**
  - **Description:** Use logistics bots to transport items between standard Factorio entities
  - **Pros:** No belt spaghetti, scalable, uses modern Factorio mechanics
  - **Cons:** Requires bot setup, higher UPS impact, more complex for new players
  - **Complexity:** Medium
  - **Estimated Effort:** 180 lines of Lua, 2.5 days

**Decision:** Option B - Modular Pipes

**Rationale:** 
- Best matches Factorio's existing mechanics and player expectations (Requirement: "Matches Factorio's philosophy")
- Lower complexity for players to understand and use (Constraint: KP-001 - context limits)
- Each component can be upgraded independently, fitting within max 5 files per PR (Constraint: KP-001)
- Lower UPS impact than bot-based system (NFR: Performance)
- More flexible for adding new materials in the future (Requirement: "Extensible")

**Consequences:**
- **Positive:** Players familiar with Factorio will immediately understand the concept
- **Positive:** Easy to add new materials later (iron, copper, stone, etc.)
- **Negative:** Will require more space in player bases
- **Negative:** Need to handle belt throughput calculations for balancing
- **Trade-offs:** Slightly more entities to manage, but better performance and player comprehension

**Implementation Notes:**
- Use Factorio's built-in inserter and belt entities (no custom entities needed)
- Add custom GUI in `prototypes/gui.lua` for configuration
- Implement circuit network control in `control.lua` for advanced users
- Entity definitions in `prototypes/entity.lua`

**Related Decisions:** 
- [2024-11-07 - Circuit Network Control](#2024-11-07---circuit-network-control)
- [ADR-005 - Power Consumption Standard](../power-standard.md)

**Open Questions:**
- [x] How to handle ore variants (iron, copper, etc.)? → **Resolved:** Configurable recipes via mod settings
- [ ] Should we support circuit network control in v1?
- [ ] What's the maximum throughput per smelter entity?

**Revisions:**
- 2024-11-07 - Added implementation notes based on prototype testing
- 2024-11-08 - Updated rationale to include KP-001 constraint reference
- 2024-11-09 - Marked ore variants question as resolved with solution

---

---

*This template is part of the workflow-marketplace design-documentation skill.*
*For more information, see: plugins/plugin-core/skills/design-documentation/SKILL.md*
