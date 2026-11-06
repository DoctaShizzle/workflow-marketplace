---
description: "Define reusable workflows (WF-issue-lifecycle + WF-adr-lifecycle + WF-doc-refactor + WF-repo-onboarding) that chain agents together. Create project-board-manager for GitHub Projects board management. Add self-improvement protocol."
usage: orchestrated
status: ready
created: 2026-11-05
---

# Playbook: PHASE-06-AutonomousWorkflowsAndBoardAgent

## Metadata

| Field | Value |
|-------|-------|
| Phase | 6 |
| Status | Ready to execute |
| Patched by | Marketplace-Evolution-Roadmap review: confirms workflow chains + adds SelfImprovement protocol |
| Depends On | PHASE-02 through PHASE-05: all agent specs must exist before workflow orchestration can be defined |

## Roadmap Alignment Notes

The roadmap's Issue Lifecycle, Architecture, and Documentation Refactor workflows match our issue-lifecycle/003/004 exactly:

| Roadmap Workflow | Our Workflow | Match |
|-----------------|--------------|-------|
| Triage → Architecture → Planning → Implementation → Review → Coverage → PR → Update | issue-lifecycle IssueLifecycle | ✓ exact chain |
| Requirements → Constraints → ADR Creation → Architecture Review → Plan | adr-lifecycle ADRLifecycle | ✓ same stages |
| Discovery → Coverage Mapping → Migration → Execution → Audit → Link Audit | doc-refactor DocRefactor | ✓ same stages |

### project-board-manager-ProjectBoardAgent (unchanged, confirmed by roadmap)
The roadmap confirms "Manage GitHub Projects / Update issue status / Track workflow progress" as a single agent concern. No changes needed to the spec we drafted.

### Self-Improvement protocol (NEW — add during Phase 6 execution)
The roadmap defines a distinct self-improvement loop that must be codified:

```text
Failure → Root Cause → Missing Asset? Missing Agent? Missing Workflow? Missing Validation? → Improve Marketplace → Document lessons learned
```

This maps to asset-builder-AssetBuilder's "extending conventions" capability. We need to add this as a formal workflow trigger — when any auto-mode agent encounters an unresolvable scenario, it MUST:
1. Record the failure in `playbooks/LESSONS-{date}.md`
2. Identify which asset/agent/workflow is missing
3. Propose the change (using asset-builder scaffolding)
4. In manual mode: inform user with what happened + proposed fix
5. In auto mode: create PR with the marketplace improvement (never silently self-modify)

## Objective

Define reusable workflows that chain agents together, and create project-board-manager (ProjectBoardAgent) for GitHub Projects board management. This is where individual agents become an "engineering organization" that processes issues end-to-end.

## Prerequisites

- PHASE-04 validated: GH integration layer fully working
- All agent specs from Phases 2-5 exist and tested in manual mode first
- CHK-010-AutonomySafetyChecklist exists (from Phase 1)

## Artifacts to Create/Modify

### 1. issue-lifecycle Workflow (`plugins/plugin-github-integration/skills/autonomous-workflow/references/WF-issue-lifecycle.md`)

> **Naming convention:** kebab-case functional names (`WF-issue-lifecycle.md`).

```markdown
# Workflow: Issue Lifecycle (Auto-Mode Pipeline)

End-to-end pipeline for processing GitHub issues in auto mode.

## Trigger Conditions
- Auto mode activated with linked GitHub repo
- Issue triaged by issue-triage and approved for auto execution

## Agent Chain

| Step | Agent | Input | Output | Gate Before Next |
|------|-------|-------|--------|------------------|
| 1 | issue-triage-Triage | GitHub issue | Triage form | Complexity ≤ medium OR user approves high-complexity triage |
| 2 | architect-and-adrs-Architect | Triage form | Design doc + ADR(s) | CHK-010 safety check passes; if auto mode and confidence ≥ threshold, proceed |
| 3 | implementation-planner-Planner | Design docs | Implementation plan + branch strategy | Same design scope? Yes → continue |
| 4 | code-implementer-Implementer | Implementation plan | Code in feature branch + PR | CHK-010 before every file write; re-chunk if needed |
| 5 | pr-reviewer-Reviewer | PR diff + design doc | Review report (pass/fail) | All review checks pass OR reviewer approved with known issues documented |
| 6 | coverage-agent-Coverage | Original requirements + PR diff | Coverage report | No unaddressed requirement gaps OR user acknowledged gaps |
| 7 | GH Integration | All artifacts | Created PR + updated issue status | CHK-010 passes before any GitHub operation |

## Manual Mode Equivalent
Same agent chain, but each step outputs to workspace MD files. You review and approve between steps before manually copying work into the repo.

## Safety Gates
- No auto-merge under any circumstances
- All changes go through PRs (never direct commits to protected branches)
- CHK-010 loaded before step 4+ (first execution agent action)
- If agent encounters unexpected state at ANY step → stop and report to user, do not guess
```

### 2. adr-lifecycle Workflow (`plugins/plugin-github-integration/skills/autonomous-workflow/references/WF-adr-lifecycle.md`)

> **Naming convention:** `WF-adr-lifecycle.md`.

```markdown
# Workflow: Architecture Decision Record Lifecycle

For when a design decision needs formal documentation and approval.

## Agent Chain

| Step | Agent | Input | Output |
|------|-------|-------|--------|
| 1 | architect-and-adrs-Architect | Problem statement / triage form | ADR draft (TPL format) |
| 2 | pr-reviewer-Reviewer | ADR draft | Review comments on decision quality |
| 3 | architect-and-adrs-Architect | Review comments | Revised ADR (if needed) |
| 4 | GH Integration | Approved ADR | Commit to repo, update project board if linked |

## Safety Gates
- ADR status must be "proposed" until human approves
- No automatic status changes — humans set status to accepted/deferred/rejected
```

### 3. doc-refactor Workflow (`plugins/plugin-github-integration/skills/autonomous-workflow/references/WF-doc-refactor.md`)

> **Naming convention from Phase 9:** Use `WF-doc-refactor.md`, NOT `doc-refactor-DocRefactor.md`.

```markdown
# Workflow: Documentation Refactoring Pipeline

For when documentation needs review, expansion, or restructuring.

## Agent Chain

| Step | Agent | Input | Output |
|------|-------|-------|--------|
| 1 | coverage-agent-Coverage | Target docs + requirements/ADR docs | Coverage gap analysis |
| 2 | code-implementer-Implementer | Gap analysis | Documentation updates in feature branch |
| 3 | pr-reviewer-Reviewer | Updated docs vs standards | Review report |

## Manual Mode Equivalent
CoverageAgent produces gap list. You write documentation changes manually or review code-implementer's draft diffs.
```

### 4. repo-onboarding Workflow (`plugins/plugin-github-integration/skills/autonomous-workflow/references/WF-repo-onboarding.md`)

> **Naming convention from Phase 9:** Use `WF-repo-onboarding.md`, NOT `repo-onboarding-RepoOnboarding.md`.

```markdown
# Workflow: Marketplace Repository Onboarding

Activates marketplace hooks in any repository so it can receive agent-driven work.

## Trigger Conditions
- User wants to link a repo to the marketplace (manual or auto mode)
- User says "activate marketplace on this repo" / "enable marketplace hooks"

## Agent Chain

| Step | Agent | Input | Output |
|------|-------|-------|--------|
| 1 | asset-builder | Target repo path | .marketplace-hooks.md + activation config |
| 2 | project-board-manager-ProjectBoardAgent | GH integration link | Project board sync if board exists |

## Output Artifacts (in target repo root)
- `.marketplace-hooks.md` — declares which marketplace capabilities are active
- `.agent.md` — auto-mode behavior declarations for this workspace
```

### 5. github-integration-agent Agent (`plugins/plugin-github-integration/agents/github-integration-agent.agent.md`)

Project-board-manager functionality (board ops via ProjectProvider) folds into this agent — see Phase D2.

> **Naming convention from Phase 9:** Use `project-board-manager.agent.md`, NOT `project-board-manager-ProjectBoardAgent.md`.

```markdown
## Purpose
Maintains GitHub Projects board awareness and synchronization with marketplace workflow state.

## Dual Mode Behavior

### Manual Mode
- Reads project board via GH integration layer
- Reports status of marketplace items vs board cards in chat
- User manually updates board or approves project-board-manager's suggested updates

### Auto Mode
- Syncs workflow artifact status to board cards (issues marked "in review" when PR created, etc.)
- NEVER creates or deletes board items without user confirmation
- Card moves are logged and reportable but not auto-executed in manual mode

## Safety Rules
- NEVER create/delete project board columns or workflows — only move cards within existing structure
- Board sync is read-first: project-board-manager reads state before any write operation
- Conflicts between marketplace state and board state must be reported to user, never resolved silently
```

### 6. Update marketplace.json

After creating the `plugin-github-integration` plugin (Phase 04), add it to `marketplace.json`'s `plugins` array.

## Acceptance Criteria

- [ ] issue-lifecycle through repo-onboarding defined with clear agent chains
- [ ] Each workflow declares its gate conditions between phases
- [ ] project-board-manager spec defines board sync behavior in both modes
- [ ] All workflows reference CHK-010 for safety gates
- [ ] Manual mode equivalents documented for each workflow
- [ ] No auto-merge, no silent state resolution

## Notes for Future Phases

- These workflows are most valuable when agents have been validated individually first
- project-board-manager (ProjectBoardAgent) is the simplest to build first — reads + reports board status
- repo-onboarding (RepoOnboarding) can be built independently using asset-builder's existing scaffold capability
- Consider adding a "confidence" scale to auto-mode: none, review-only, delegated-approve, full-autonomy-with-checks
