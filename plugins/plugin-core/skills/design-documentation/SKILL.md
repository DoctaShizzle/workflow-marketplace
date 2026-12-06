---
name: design-documentation
description: "Core logic skill: Dual-mode documentation - maintains clean current-state design docs AND creates separate ADR files with historical decisions for agentic follow-up. Can be loaded directly or orchestrated by agents like design-studio and design-orchestration."
---

# Skill: Design Documentation (Dual-Mode)

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Integration |
| Dependencies | [templates, checkpoint-pattern, markdown-quality-gate]. Accepts input from design-orchestration; does not require the caller. |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User creates/edits a design doc (spec, architecture.md) | Maintain clean current-state doc + extract decisions to ADRs |
| User makes a significant design decision | Create/update ADR file + update design doc |
| User says "document this design", "update the design doc" | Update current-state design doc, extract decisions to ADRs |
| User says "ADR for", "create ADR" | Create standalone ADR file (no design doc modification) |
| Design work spans multiple sessions | Maintain clean design doc + accumulate ADRs |
| Design changes are requested | Update design doc (current) + create new ADR if significant |

**Keywords:** `design doc`, `architecture`, "document design", "update design", `ADR`, "create ADR", "design decision", `spec`, `documentation`

## Purpose

**Dual-mode documentation system** that maintains:

1. **Clean Design Documents** - Current state only, no historical clutter. Human-readable.
2. **Separate ADR Files** - Historical decision records. Machine-readable for agentic follow-up.

This addresses the need to keep design files clean while preserving all decisions and historical data in separate, queryable ADR files.

> **⚠️ This implements the user's requirement:** Design docs are current state (cleared of historical data), while all decisions and historical context are bundled into separate ADR files for agent use.

## Dual-Mode Operation

### Mode 1: Design Document Updates (Current State)
**Behavior:** Maintain clean, current-state documentation

- **Always** clear historical thinking from design files
- **Only** keep the current, approved design state
- **Reference** ADR files for decision context
- **Human-focused** - easy to read and understand

### Mode 2: ADR Creation (Historical Record)
**Behavior:** Extract and preserve all decisions in separate files

- **Never** modify ADR files after acceptance (or mark as Superseded)
- **Always** include full context, options considered, rationale
- **Machine-focused** - structured for agentic query and follow-up
- **Separate files** - typically in `docs/adr/ADR-N.md`

### Simultaneous Operation
When user makes a decision during design work:
```
1. Extract decision context, options, rationale
2. Create/update ADR file (historical record)
3. Update design doc (current state only)
4. Link ADR from design doc
```

---

## File Structure

```
project/
├── docs/
│   ├── design/
│   │   ├── auth-system.md          (clean, current state)
│   │   ├── api-design.md           (clean, current state)
│   │   └── data-model.md           (clean, current state)
│   │
│   └── adr/
│       ├── ADR-001-auth-mechanism.md  (historical decisions)
│       ├── ADR-002-api-style.md        (historical decisions)
│       └── ADR-003-storage-strategy.md (historical decisions)
│
└── src/
    └── ...
```

---

## Design Document Format (Current State Only)

**Template:** Use `TPL-design-doc.md` (to be created)

```markdown
# [Component/Feature Name] - Design Specification

**Status:** Draft | In Review | Approved | Deprecated
**Version:** 1.0
**Last Updated:** YYYY-MM-DD
**Author:** [Name]

## Overview
[Brief description of the component/feature and its purpose]

## Current Design
[Clean, current-state description only - no history]

### Architecture
[Current architecture diagram/description]

### Components
| Component | Responsibility | Interface |
|-----------|---------------|-----------|
| ComponentA | [purpose] | [interface] |
| ComponentB | [purpose] | [interface] |

### Data Flow
[How data moves through the system]

### Configuration
[Configurable aspects]

## Interfaces
[APIs, contracts, interfaces]

## Dependencies
[External and internal dependencies]

## Related ADRs
[Links to ADR files that document significant decisions]
- ADR-001: [Decision title](docs/adr/ADR-001.md)
- ADR-002: [Decision title](docs/adr/ADR-002.md)
```

### Rules for Design Documents

- ✅ Always current state only
- ✅ No historical thinking or superseded decisions
- ✅ Clean, concise, readable
- ✅ Reference ADRs for decision context
- ❌ No decision logs
- ❌ No "revisions" sections
- ❌ No "options considered" sections

---

## ADR File Format (Historical Record)

**Template:** Use existing `TPL-adr.md` from templates/references/

```markdown
# ADR-N: [Decision Title]

## Status
Proposed | Accepted | Rejected | Superseded | Deprecated

## Context
[What is the issue or opportunity motivating this decision?]
[Include: problem statement, requirements, constraints]

## Decision
[What did we decide to do? Clear, unambiguous statement.]

## Consequences
### Positive
- [Benefits of this decision]

### Negative
- [Risks and trade-offs]
- [Mitigations if risks materialize]

### Neutral
- [Things that neither help nor harm]

## Alternatives Considered
[List all viable options that were considered]
- **Option A:** [description] - [why rejected or chosen]
- **Option B:** [description] - [why rejected or chosen]

## Related ADRs
- ADR-M: [related decision](docs/adr/ADR-M.md)

## Implementation Notes
- [ ] Task 1
- [ ] Task 2

## Metadata (for agentic follow-up)
**Created:** YYYY-MM-DD
**Author:** [Name]
**Related Design Docs:** [links]
**Constraints Referenced:** [KP-001, etc.]
**Stakeholders:** [list]
**Complexity:** High | Medium | Low
**Effort Estimate:** [time/lines]
```

### Rules for ADR Files

- ✅ Always preserved (never deleted, only Superseded)
- ✅ Full context and rationale
- ✅ All options considered documented
- ✅ Structured for machine reading
- ✅ Separate file per decision
- ✅ Stored in `docs/adr/` directory

---

## Workflow: Dual-Mode Operation

### Scenario: User is designing a system and makes decisions

```
User: "Let's design the authentication system"

Step 1: Initialize design document
→ Create: docs/design/auth-system.md (clean, current state)
→ Create: docs/adr/ directory (if doesn't exist)

Step 2: User makes first significant decision
User: "We'll use JWT for authentication"

→ EXTRACT: Context, options, decision, rationale
→ CREATE: docs/adr/ADR-001-auth-mechanism.md
   - Status: Accepted
   - Context: Need secure, stateless auth for API
   - Decision: Use JWT with refresh tokens
   - Alternatives: Sessions, OAuth2, API keys
   - Rationale: Stateless scales better, matches our constraints
   - Metadata: Complexity=Medium, Effort=3 days

→ UPDATE: docs/design/auth-system.md
   - Current Design: "Uses JWT with refresh tokens"
   - Related ADRs: [ADR-001](docs/adr/ADR-001-auth-mechanism.md)
   - (No historical clutter - just current state)

Step 3: User makes second decision
User: "Token expiration will be 1 hour"

→ EXTRACT: Context, options, decision, rationale
→ CREATE: docs/adr/ADR-002-token-expiry.md
   - Status: Accepted
   - Context: Balance security and UX
   - Decision: 1 hour expiry
   - Alternatives: 15min, 24hr, 7days
   - Rationale: Security best practice, acceptable UX

→ UPDATE: docs/design/auth-system.md
   - Current Design: "JWT tokens expire after 1 hour"
   - Related ADRs: 
     - [ADR-001](docs/adr/ADR-001-auth-mechanism.md)
     - [ADR-002](docs/adr/ADR-002-token-expiry.md)

Result:
- docs/design/auth-system.md: Clean, current state, human-readable
- docs/adr/ADR-001.md: Full historical decision record
- docs/adr/ADR-002.md: Full historical decision record
```

### Scenario: User explicitly creates an ADR

```
User: "Create ADR for caching strategy"

→ Create: docs/adr/ADR-003-caching-strategy.md
   - Full ADR with all historical data
   - No modification to any design doc
   - Available for agentic query
```

### Scenario: User updates a design without decisions

```
User: "Update the auth system design to add rate limiting"

→ UPDATE: docs/design/auth-system.md
   - Current Design: "... + rate limiting at 100 req/min"
   - (No ADR needed - this is a design refinement, not a decision)
```

### Scenario: User revises a previous decision

```
User: "Change auth mechanism from JWT to OAuth2"

→ CREATE: docs/adr/ADR-004-auth-mechanism-revision.md
   - Status: Accepted
   - Context: JWT has limitations for our use case
   - Decision: Switch to OAuth2
   - Supersedes: ADR-001
   - Rationale: Better integration with existing services

→ UPDATE: docs/adr/ADR-001-auth-mechanism.md
   - Status: Superseded
   - Superseded By: ADR-004

→ UPDATE: docs/design/auth-system.md
   - Current Design: "Uses OAuth2 for authentication"
   - Related ADRs: [ADR-004](docs/adr/ADR-004-auth-mechanism-revision.md)
```

---

## ADR Directory Management

### Initialization

- When first ADR is created, ensure `docs/adr/` directory exists
- Create `docs/adr/README.md` with index of all ADRs

### Index File (docs/adr/README.md)
```markdown
# Architecture Decision Records (ADRs)

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| ADR-001 | Auth Mechanism | Superseded | 2024-11-06 |
| ADR-002 | Token Expiry | Accepted | 2024-11-06 |
| ADR-003 | Caching Strategy | Accepted | 2024-11-07 |
| ADR-004 | Auth Mechanism Revision | Accepted | 2024-11-08 |

## How to Use
- Each ADR is a standalone document
- ADRs are never deleted, only Superseded
- Design docs reference relevant ADRs
```

---

## Integration with Other Skills

| Skill | Integration Point |
|-------|-------------------|
| `design-orchestration` | Triggers ADR creation for significant decisions during design phases |
| `templates` | Uses `TPL-adr.md` for ADR files, `TPL-design-doc.md` for design docs |
| `checkpoint-pattern` | Saves state of both design docs and ADR index between sessions |
| `brainstorming-strategy` | Feeds options into ADR alternatives section |
| `requirement-elicitation` | Feeds requirements into ADR context section |
| `consistency-check` | Validates no contradictions between ADRs and design docs |
| Any agent | Can query ADR files for historical context and decision rationale |

## Agentic Follow-Up

### ADR files are designed for machine consumption by other agents

- **Issue Triage:** Can query ADRs to understand architectural constraints
- **Code Implementation:** Can reference ADRs for decision context
- **PR Review:** Can validate implementation against ADR decisions
- **Refactoring:** Can review ADRs to understand why decisions were made

### Example

```
Agent: "Why does auth use OAuth2?"
→ Query ADR-004: "Switch to OAuth2"
→ Find: Context, Decision, Alternatives, Rationale
→ Answer: "Because JWT had limitations for our use case, specifically [X, Y, Z]. We considered [A, B] but chose OAuth2 because [rationale]."
```

---

## Design Document Types

This skill supports multiple types of current-state documents:

| Type | File Pattern | Purpose |
|------|-------------|---------|
| Design Spec | `docs/design/[name]-design.md` | Component/feature design |
| Architecture | `docs/architecture/[name].md` | System architecture |
| Specification | `docs/specs/[name]-spec.md` | Detailed specifications |
| Plan | `docs/plans/[name]-plan.md` | Implementation plans |

**All follow the same pattern:** Current state only, reference ADRs for decisions.

---

## Maintenance Rules

### For Design Documents

1. **ALWAYS** keep current state only
2. **NEVER** include historical thinking or superseded designs
3. **ALWAYS** reference relevant ADRs
4. **UPDATE** whenever the design changes
5. **REMOVE** outdated information

### For ADR Files

1. **NEVER** delete an ADR file
2. **NEVER** modify an Accepted ADR (create new one with Supersedes instead)
3. **ALWAYS** include full context and rationale
4. **ALWAYS** document all considered alternatives
5. **LINK** related ADRs and design docs

---

## Final Markdown Quality Gate

After all design-document, ADR, and ADR-index edits for the current workflow are complete, invoke `markdown-quality-gate` on only the Markdown files created or edited by that workflow. Include any ADR or index changed by the workflow; exclude only files that were read but not edited. Run the gate before marking a new ADR as Accepted or handing off the documentation; rerun it if any Markdown file changes afterward. Report its status, exact scope, limitations, and any remaining diagnostics. Do not claim the documentation is finalized while diagnostics remain or the gate is blocked.

## Quality Metrics

### Design Documents

- [ ] Current state only (no history)
- [ ] Clean, readable format
- [ ] References to ADRs for decisions
- [ ] No superseded information
- [ ] Up-to-date with latest design

### ADR Files

- [ ] Full context documented
- [ ] All alternatives considered
- [ ] Clear decision statement
- [ ] Detailed rationale
- [ ] Consequences documented
- [ ] Proper status (Proposed/Accepted/Rejected/Superseded)
- [ ] Linked to related ADRs and design docs
- [ ] Index updated

---

## When to Create an ADR vs. When to Just Update Design Doc

| Situation | Action | Rationale |
|-----------|--------|-----------|
| Significant architectural decision | Create ADR | Major impact, needs historical record |
| Choice between multiple approaches | Create ADR | Important to remember why we chose X over Y |
| Decision with long-term consequences | Create ADR | Will affect future work |
| Decision that others will question | Create ADR | Provides answer to "why?" |
| Simple design refinement | Update design doc only | No significant decision |
| Typo fix or clarification | Update design doc only | Not a decision |
| Reorganization of existing design | Update design doc only | No new decision |

**Rule of thumb:** If you can imagine someone in 6 months asking "Why did we do it this way?", create an ADR.
