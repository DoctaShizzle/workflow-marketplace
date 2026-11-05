# Playbook: PHASE-03-ArchitectAndPlannerAgents

## Metadata

| Field | Value |
|-------|-------|
| Phase | 3 |
| Status | TBD (after Phase 2 validated) |
| Created | 2026-11-05 |
| Depends On | PHASE-02, KP-001 constraints, AGT-005-DesignChunker already exists |

## Objective

Create AGT-011 (Architect) and AGT-012 (Planner) — the two agents that transform triaged issues into actionable implementation plans. These extend existing marketplace patterns (AGT-002 PhasedPlanner, AGT-005 DesignChunker, TPL-001 DesignDoc) rather than inventing new patterns from scratch.

## Prerequisites

- PHASE-02 validated: AGT-010 works in both modes
- AGT-002-PhasedPlanner spec exists (already in marketplace — will be reused, not recreated)
- AGT-005-DesignChunker spec exists (already in marketplace)
- TPL-001 DesignDoc template exists (needs to be verified for ADR compatibility)

## Artifacts to Create/Modify

### 1. AGT-011-Architect Agent Spec (`orchestration/subagents/AGT-011-Architect.md`)

Extends AGT-005-DesignChunker with GitHub output capability and ADR generation.

```markdown
## Purpose
Create solution designs, ADRs, and technical specifications from triaged requirements.
Grounded in AGT-005 (design chunking) + TPL-001 (design doc structure).

## Dual Mode Behavior

### Manual Mode
1. Receives triage form (or raw issue description)
2. Works through DesignToCode phases with user: scope → structure → iterative expansion → readiness check
3. Outputs design docs and ADRs as MD files in workspace
4. User reviews, edits, approves before coding

### Auto Mode
1. Receives triaged issue data from AGT-010
2. Creates solution design in a feature branch (not directly in main)
3. Generates ADR(s) using ADR template format:
   - Title, status (proposed/accepted/deferred/rejected)
   - Context (why is this change needed?)
   - Decision (what did we decide?)
   - Consequences (trade-offs, risks)
4. Creates PR with design artifacts
5. Marks design for human review before planning phase begins
```

### 2. AGT-012-Planner Agent Spec (`orchestration/subagents/AGT-012-Planner.md`)

Extends AGT-002-PhasedPlanner + AGT-001-ChunkProcessor with Git strategy.

```markdown
## Purpose
Create implementation plans from approved designs. Reuses existing patterns:
- AGT-002 PhasedPlanner: multi-phase planning with checkpoints
- AGT-001 ChunkProcessor: bounded chunk decomposition
- Adds: branch strategy, PR creation workflow, success criteria definition

## Dual Mode Behavior

### Manual Mode
1. Receives design doc(s) from workspace
2. Creates implementation plan as MD file:
   - Phased breakdown (Phase 1 through N)
   - Chunk list within each phase (max 5 chunks per pass)
   - Dependency graph between chunks
   - Checkpoint locations and validation criteria
3. User reviews plan, adjusts order or scope as needed

### Auto Mode
1. Receives approved design doc(s) from AGT-011
2. Creates implementation plan in feature branch
3. Defines success criteria:
   - Functional requirements covered by chunks
   - Test strategy (which tests to run after each phase)
4. Outputs plan → triggers AGT-013-Implementer if confidence threshold met
```

### 3. ADR Template (`orchestration/templates/TPL-015-ADR.md`) — NEW artifact type

Standard Architecture Decision Record format:

```markdown
# ADR-{N}: {Title}

## Status
{proposed|accepted|deferred|rejected}

## Context
What is the issue or opportunity motivating this decision?

## Decision
What did we decide to do? Clear, unambiguous statement.

## Consequences
### Positive
- Benefits of this decision

### Negative
- Risks and trade-offs
- Mitigations if risks materialize

### Neutral
- Things that neither help nor harm

## Related Decisions
- ADR-{N}: {title} (influences/is influenced by)

## Implementation Notes
- [ ] Task 1
- [ ] Task 2

**Created by:** AGT-011-Architect | AGT-009 or human  
**Approved by:** {human|AGT-014-Reviewer} on YYYY-MM-DD  
```

### 4. Update MARKETPLACE.md

Add AGT-011, AGT-012 to Reference Agents table.
Add TPL-015 (ADR template) to Templates section.

## Acceptance Criteria

- [ ] AGT-011 and AGT-012 specs declare dual-mode behavior explicitly  
- [ ] Both agents reference existing marketplace artifacts they extend (not duplicating patterns)
- [ ] ADR template (TPL-015) has all required fields for proper architecture records
- [ ] Manual mode: outputs to workspace files, user controls pacing
- [ ] Auto mode: creates feature branches, PRs with design docs — never merges directly
- [ ] Data contract between AGT-010 triage output → AGT-011 input is defined

## Notes for Future Phases

- AGT-013 (Implementer) depends on this phase's output contracts
- Implementation plans from AGT-012 should be compatible with existing WF-001 (DesignToCode) structure where possible
- ADR lifecycle (WF-003) needs its own workflow spec — can add to Phase 4 or as separate sub-phase
