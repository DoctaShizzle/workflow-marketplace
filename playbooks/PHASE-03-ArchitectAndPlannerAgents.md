---
description: "Create AGT-architect-and-adrs + AGT-implementation-planner agent specs plus TPL-adr template — transform triaged issues into actionable implementation plans. Also introduces AGT-memory-librarian for compaction."
usage: orchestrated
status: ready
created: 2026-11-05
---

# Playbook: PHASE-03-ArchitectAndPlannerAgents

## Metadata

| Field | Value |
|-------|-------|
| Phase | 3 |
| Status | Ready to execute |
| Patched by | Marketplace-Evolution-Roadmap review |
| Depends On | PHASE-02, KP-001 constraints, design-chunker-DesignChunker already exists |

## Roadmap Alignment Notes

The roadmap adds TWO agents not in the original plan:

### AGT-017-MemoryLibrarian (new — create during Phase 3)
Converts conversation context into persistent assets when compaction is needed.
Triggers: thread handoff, session boundary, or explicit "compact this".
Behavior: **NOT a summary.** Converts context into ADRs, Coverage Reports, Architecture Graphs, Decision Logs, Project State files.
This is Principle 3 in action: compaction = asset creation.

### AGT-018-ConsistencyAuditor (new — create during Phase 5)
Detects contradictions and duplication across workspace files.
The #1 failure mode when local LLMs work over multiple sessions.
Companion to AGT-015-CoverageAgent: Coverage finds omissions, Consistency finds errors.

### Updated artifact list for Phase 3 (adds AGT-017):
1. AGT-011-Architect spec
2. AGT-012-Planner spec
3. **AGT-017-MemoryLibrarian spec** (new)
4. TPL-015-ADR template

### MemoryLibrarian triggers in both modes
| Mode | Trigger | Behavior |
|------|---------|----------|
| Manual | ThreadHandoff context filling up | Convert current conversation into: ProjectState file + any ADRs/DecisionLogs that can be extracted. NOT a chat summary.
| Auto | Session boundary or explicit compact request | Create/update assets in feature branch, then PR for human review |

### Key distinction from ThreadHandoff method
ThreadHandoff = "give me text to paste into my next thread"
MemoryLibrarian = "convert this context into files that become persistent memory"
The orchestrator must prefer MemoryLibrarian over ThreadHandoff whenever workspace files can be written.

Create AGT-011 (Architect) and AGT-012 (Planner) — the two agents that transform triaged issues into actionable implementation plans. These extend existing marketplace patterns (phased-planner PhasedPlanner, design-chunker DesignChunker, TPL-001 DesignDoc) rather than inventing new patterns from scratch.

## Prerequisites

- PHASE-02 validated: AGT-010 works in both modes
- phased-planner-PhasedPlanner spec exists (already in marketplace — will be reused, not recreated)
- design-chunker-DesignChunker spec exists (already in marketplace)
- TPL-015 ADR template (created during this phase)

> **Phase 9 note:** When Phase 9 executes, it will rename all existing files to descriptive names. You only need to create files with the correct new convention for your artifacts.

## Artifacts to Create/Modify

### 1. AGT-011-Architect Agent Spec (`orchestration/subagents/AGT-architect-and-adrs.agent.md`)

> **Naming convention from Phase 9:** Use `AGT-architect-and-adrs.agent.md`, NOT `AGT-011-Architect.md`.

Extends design-chunker-DesignChunker with GitHub output capability and ADR generation.

```markdown
## Purpose
Create solution designs, ADRs, and technical specifications from triaged requirements.
Grounded in design-chunker (design chunking) + TPL-001 (design doc structure).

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

### 2. AGT-012-Planner Agent Spec (`orchestration/subagents/AGT-implementation-planner.agent.md`)

> **Naming convention from Phase 9:** Use `AGT-implementation-planner.agent.md`, NOT `AGT-012-Planner.md`.

Extends phased-planner-PhasedPlanner + chunk-processor-ChunkProcessor with Git strategy.

```markdown
## Purpose
Create implementation plans from approved designs. Reuses existing patterns:
- phased-planner PhasedPlanner: multi-phase planning with checkpoints
- chunk-processor ChunkProcessor: bounded chunk decomposition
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

### 3. ADR Template (`orchestration/templates/TPL-adr.md`) — NEW artifact type

> **Naming convention from Phase 9:** Use `TPL-adr.md`, NOT `TPL-015-ADR.md`.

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

**Created by:** AGT-011-Architect | marketplace-contributor or human  
**Approved by:** {human|AGT-014-Reviewer} on YYYY-MM-DD  
```

### 4. Update catalog.json

Add AGT-011 and AGT-012 entries with id, type, name, packagePath, sourcePath, usage, installTo, howUsed.
Add TPL-015 (ADR template) entry.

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
