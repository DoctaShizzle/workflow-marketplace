---
description: "Define reusable workflows (WF-issue-lifecycle + WF-adr-lifecycle + WF-doc-refactor + WF-repo-onboarding) that chain agents together. Project-board-manager functionality folds into github-integration-agent per Phase D2. Self-improvement protocol added."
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

Define reusable workflows that chain agents together. This is where individual agents become an "engineering organization" that processes issues end-to-end. Note: project-board-manager functionality folds into github-integration-agent per Phase D2 classification.

## Prerequisites

- PHASE-04 validated: GH integration layer fully working (plugin-github-integration)
- All agent specs from Phases exist and tested in manual mode first
- CHK-010-AutonomySafetyChecklist exists

## Artifacts to Create/Modify

### 1. issue-lifecycle Workflow (`plugins/plugin-github-integration/skills/github-integration/references/WF-issue-lifecycle.md`)

> **Naming convention:** kebab-case functional names (`WF-issue-lifecycle.md`).

**Actual location:** Bundled as reference file in github-integration skill.

**Agent Chain:**
1. **issue-triage** agent — Triages GitHub issue
2. **architect-and-adrs** agent — Creates design doc + ADRs
3. **implementation-planner** agent — Creates implementation plan
4. **code-implementer** agent — Executes plan, creates code in feature branch + PR
5. **pr-reviewer** agent — Reviews PR against design
6. **requirements-coverage** skill — Validates requirement coverage
7. **github-integration-agent** — Coordinates all steps

**Safety Gates:**
- No auto-merge under any circumstances
- All changes go through PRs (never direct commits to protected branches)
- CHK-010 loaded before step 4+ (code-implementer)
- If agent encounters unexpected state → stop and report, do not guess

### 2. adr-lifecycle Workflow (`plugins/plugin-github-integration/skills/github-integration/references/WF-adr-lifecycle.md`)

> **Naming convention:** `WF-adr-lifecycle.md`.

**Actual location:** Bundled as reference file in github-integration skill.

**Agent Chain:**
1. **architect-and-adrs** agent — Creates ADR draft (using TPL-adr.md template)
2. **pr-reviewer** agent — Reviews ADR for decision quality
3. **architect-and-adrs** agent — Revises ADR if needed
4. **github-integration-agent** — Commits approved ADR to repo

**Safety Gates:**
- ADR status must be "proposed" until human approves
- No automatic status changes — humans set status to accepted/deferred/rejected

### 3. doc-refactor Workflow (`plugins/plugin-github-integration/skills/github-integration/references/WF-doc-refactor.md`)

> **Naming convention:** Use `WF-doc-refactor.md`.

**Actual location:** Bundled as reference file in github-integration skill.

**Process:**
1. **requirements-coverage** skill — Identifies documentation gaps
2. **code-implementer** agent — Suggests documentation updates
3. **pr-reviewer** agent — Validates documentation changes
4. **github-integration-agent** — Coordinates workflow

**Manual Mode:** User reviews gap analysis and applies documentation changes manually.

### 4. repo-onboarding Workflow (`plugins/plugin-github-integration/skills/github-integration/references/WF-repo-onboarding.md`)

> **Naming convention:** Use `WF-repo-onboarding.md`.

**Actual location:** Bundled as reference file in github-integration skill.

**Trigger Conditions:**
- User wants to link a repo to the marketplace
- User says "activate marketplace on this repo" / "enable marketplace hooks"

**Agent Chain:**
1. **asset-builder** agent — Creates `.marketplace-hooks.md` + activation config
2. **github-integration-agent** — Handles GH integration link

**Output Artifacts (in target repo root):**
- `.marketplace-hooks.md` — declares which marketplace capabilities are active
- `.agent.md` — auto-mode behavior declarations for this workspace

### 5. Project Board Management

**Note:** Per Phase D2 classification, project-board-manager functionality **folds into github-integration-agent** — no separate agent created.

**Agent:** github-integration-agent (`plugins/plugin-github-integration/agents/github-integration-agent.agent.md`)

**Purpose:** Maintains GitHub Projects board awareness and synchronization with marketplace workflow state.

**Dual Mode Behavior:**
- **Manual Mode:** Reads project board via GH integration layer, reports status in chat
- **Auto Mode:** Syncs workflow artifact status to board cards (issues marked "in review" when PR created, etc.)

**Safety Rules:**
- NEVER create/delete project board columns or workflows — only move cards within existing structure
- Board sync is read-first: reads state before any write operation
- Conflicts between marketplace state and board state must be reported to user, never resolved silently
- NEVER auto-executes card moves in manual mode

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
