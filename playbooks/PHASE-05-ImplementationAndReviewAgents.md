---
description: "Create code-implementer + pr-reviewer + coverage-agent + consistency-auditor agent specs — execution agents that implement code, perform reviews, and verify coverage."
usage: orchestrated
status: ready
created: 2026-11-05
---

# Playbook: PHASE-05-ImplementationAndReviewAgents

## Metadata

| Field | Value |
|-------|-------|
| Phase | 5 |
| Status | Ready to execute |
| Patched by | Marketplace-Evolution-Roadmap review: adds consistency-auditor ConsistencyAuditor |
| Depends On | PHASE-03 (data contracts from architect-and-adrs/implementation-planner), PHASE-04 (GH integration layer must exist) |

## Roadmap Alignment Notes

### consistency-auditor-ConsistencyAuditor (new — create in Phase 5 alongside existing agents)

The roadmap identifies detecting contradictions and duplication as a distinct capability. This is different from CoverageAgent (which finds omissions). 

**CoverageAgent vs ConsistencyAuditor:**
| Concern | Who handles it | How |
|---------|---------------|-----|
| Missing requirements | coverage-agent Coverage | Requirement → artifact traceability |
| Contradictions between files | consistency-auditor ConsistencyAuditor | Cross-file diff analysis |
| Duplicated content | consistency-auditor ConsistencyAuditor | Detect overlapping sections across docs |
| Broken cross-references | consistency-auditor ConsistencyAuditor | Verify links/imports/resolves |

**Updated artifact list for Phase 5:**
1. code-implementer-Implementer spec
2. pr-reviewer-Reviewer spec (extends refining-gate)  
3. coverage-agent-CoverageAgent spec
4. **consistency-auditor-ConsistencyAuditor spec** (new — companion to CoverageAgent)

### Consistency Auditor behavior in both modes
| Mode | Trigger | Output |
|------|---------|--------|
| Manual | "check for consistency" or before "let's code" | List of contradictions, duplications, broken refs in workspace files |
| Auto | Before PR creation, or periodic during implementation | Consistency report posted as comment on feature branch/PR |

### Safety gate for both modes
consistency-auditor must run CHK-010 before reading any files in auto mode. In manual mode, it has the same bounded context constraints as all other methods (max 5 files, chunk by section).

## Objective

Create the execution agents that implement code, perform reviews, and verify coverage. These are where autonomous mode diverges most from manual mode — in manual mode these ARE your existing agents (context-preservation through refining-gate), but they gain GitHub output capabilities here.

## Prerequisites

- PHASE-04 validated: all four provider interfaces working with both MCP and CLI backends
- CHK-010-AutonomySafetyChecklist exists (from Phase 1)
- architect-and-adrs/implementation-planner specs exist (from Phase 3)

> **Phase 9 note:** This phase creates agents in orchestration/subagents/. All new agent file names follow the convention defined in Phase 9.

## Artifacts to Create/Modify

### 1. code-implementer-Implementer Agent Spec (`orchestration/subagents/code-implementer.agent.md`)

\u003e **Naming convention from Phase 9:** Use `code-implementer.agent.md`, NOT `code-implementer-Implementer.md`.

The execution agent — transforms implementation plans into actual code changes via the GH integration layer.

```markdown
## Metadata

| Field | Value |
|-------|-------|
| ID | code-implementer |
| Category | Execution Agent |
| Complexity | High |
| Status | Draft |
| Created | 2026-11-05 |
| VRAM Budget | ~3 GB (code generation + context) |

## Purpose
Perform implementation work: code changes, file creation, commit messages, PR descriptions.
Reads implementation plans from implementation-planner and executes against a linked GitHub repository.

## Trigger Conditions
- Auto mode: receives approved implementation plan from implementation-planner
- Manual mode: "implement this plan" / user asks to execute chunk N of a phased plan

## Dual Mode Behavior

### Manual Mode (primary — extends existing workflow)
1. Receives implementation plan or phase chunk specification
2. Works through the chunk within bounded context (same rules as chunk-processor)
3. Outputs changes as suggested diffs in chat
4. User reviews, copies to files, commits manually
5. Same pacing, same iteration — no automation of anything that matters

### Auto Mode (extension of existing agents)
1. Receives approved implementation plan from implementation-planner
2. Creates or checks out feature branch via GH integration layer
3. Executes chunks using existing patterns:
   - context-preservation ContextPreservation: maintains state between file edits
   - incremental-refactorer IncrementalRefactorer: safe multi-file changes in passes
   - design-chunker DesignChunker: if chunk is too large, re-chunks internally
- Commits to feature branch with conventional commit message (one commit per logical chunk)
- Creates one PR at end covering all chunks; opens intermediate PRs only if human review is needed mid-stream
6. Never commits directly to main/master/production

## Safety Rules (non-negotiable)
1. NEVER write to protected branches (main, master, production)
2. ALWAYS create a new feature branch for each implementation task
3. ALWAYS run CHK-010 safety checks before every file modification in auto mode
4. If a single chunk would modify >5 files OR >500 lines → re-chunk before executing
5. If confidence drops below threshold mid-stream → stop and create PR for review
6. Commit messages follow conventional commits: type(scope): description

## Input Data Contract (from implementation-planner)
```yaml
implementation_plan:
  branch_name: string           # e.g., feature/issue-42-add-auth
  base_branch: string          # e.g., develop or main
  phases:
    - phase_index: int
      description: string
      chunks:
        - id: string
          file_operations: [create|modify|delete]
          files: [{path, content?}]  # Only if creating; modifying uses diffs
          context_needed: [files_to_read_before_edit]
          order_index: int
          depends_on: [chunk_ids]
          verification: string       # How to verify this chunk completed correctly
```

## Output Artifacts
- Code changes in feature branch
- Commit history (one commit per phase or when logical)
- PR description summarizing all changes
- Implementation status report (completed/remaining/pending review)
```

### 2. pr-reviewer-Reviewer Agent Spec (`orchestration/subagents/pr-reviewer.agent.md`)

\u003e **Naming convention from Phase 9:** Use `pr-reviewer.agent.md`, NOT `pr-reviewer-Reviewer.md`.

Extends refining-gate-RefiningGate with GitHub awareness and design-doc comparison.

```markdown
## Purpose
Review implementation artifacts (PRs, diffs, code changes) against the approved design specification and acceptance criteria. Detects deviations, gaps, and quality issues.

## Dual Mode Behavior

### Manual Mode
1. User provides diff or file list for review
2. Loads design doc from workspace
3. Runs RefiningGate checks + adds design-to-code comparison
4. Reports issues as markdown list in chat
5. User decides what to fix

### Auto Mode
1. Receives PR number from code-implementer
2. Fetches PR diff via GH integration layer (PullRequestProvider.getPR)
3. Loads corresponding ADR/design doc from repo
4. Runs automated review:
   - Design compliance: do changes match approved design?
   - Scope adherence: did we implement everything AND nothing extra?
   - Quality checks: code patterns, documentation completeness
5. Posts review comments to PR via GH integration layer
6. Reports pass/fail to orchestrator

## Review Checklist Items (extends refining-gate)
- [ ] Implementation matches approved design specification
- [ ] All acceptance criteria from implementation plan are addressed
- [ ] No scope creep beyond what was approved
- [ ] Code follows existing project conventions (references KP-002)
- [ ] Documentation is updated where relevant
- [ ] Changes are bounded (≤5 files per logical chunk)
```

### 3. coverage-agent-CoverageAgent Spec (`orchestration/subagents/coverage-agent-Coverage.md`)

New capability — traces requirements to implementation.

```markdown
## Purpose
Verify that all requirements from the triaged issue map to implementation artifacts. Detects:
- Requirements with no corresponding code changes
- Code changes with no requirement (scope creep)
- Duplicate or redundant implementation
- Gaps between ADR decisions and actual code

## Dual Mode Behavior

### Manual Mode
1. User provides triage form, design docs, and final files
2. CoverageAgent produces a requirements→artifacts traceability matrix
3. Highlights any unmatched items (requirements without code OR code without requirements)

### Auto Mode
1. Fetches original issue requirements via GH integration layer
2. Loads approved ADR/design doc  
3. Fetches PR diff from code-implementer's work
4. Produces coverage report:
   | Requirement ID | Description | Implementation Status | Artifact(s) | Gap? |
   |---------------|-------------|----------------------|-------------|------|
5. Posts findings to PR if auto mode; returns to chat if manual

## Safety Implication
Coverage gaps are NOT fatal errors — they're warnings that must be reviewed by human in manual mode, or trigger a follow-up chunk in auto mode if the gap is in implementation (not design).
```

### 4. Update catalog.json

Add code-implementer, pr-reviewer, coverage-agent, and consistency-auditor entries with id, type, name, packagePath, sourcePath, usage, installTo, howUsed.

## Acceptance Criteria

- [ ] code-implementer spec defines dual-mode behavior clearly
- [ ] code-implementer input data contract matches implementation-planner output format exactly
- [ ] pr-reviewer extends refining-gate without duplicating its logic
- [ ] coverage-agent has explicit coverage gap handling strategy for both modes
- [ ] All three agents declare safety rules that reference CHK-010
- [ ] Manual mode behavior is unchanged from existing patterns

## Notes for Future Phases

- These agents are where the marketplace truly gains autonomy: code-implementer writes real code to real repos
- Start by using these agents in manual mode first (same as today) before activating auto mode
- Coverage agent (coverage-agent) may be the most immediately useful even in manual mode — helps you catch missed requirements
- PR creation/update workflow needs its own automation spec — add to Phase 6
