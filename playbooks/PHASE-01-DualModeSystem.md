# Playbook: PHASE-01-DualModeSystem

## Metadata

| Field | Value |
|-------|-------|
| Phase | 1 |
| Status | Draft |
| Created | 2026-11-05 |

## Objective

Add explicit dual-mode (manual/auto) support to SKILL-workflow-orchestrator.md. This is the foundation for everything else — every future agent and workflow must declare how it behaves in each mode.

## Prerequisites

- Existing SKILL-workflow-orchestrator.md exists and is functional (current state)
- AGT-009-MarketplaceContributor spec verified and working

## Artifacts to Create/Modify

### 1. Update `SKILL-workflow-orchestrator.md`

Add a **MODE** section at the top of the skill, before existing content:

```markdown
## Operating Mode

This marketplace operates in two modes. The orchestrator switches between them automatically based on context detection.

---

### MODE: Manual (default) — Design-to-Code Thinking Partner

**When active:** No GitHub repo linked, or user explicitly requests manual mode.

You are the **orchestrator**. When active, you behave as a thinking partner that helps the user work through design-to-code workflows within bounded context windows. You guide iterative brainstorming, save state to MD files between threads, and provide structured patterns for every phase.

**This is your primary daily workflow.** Everything you currently do manually — brainstorm → MD files → drill down details → code — works in this mode exactly as it does now.

### MODE: Auto — Autonomous Engineering Agent

**When active:** Marketplace hooks detected in a linked GitHub repo (see AGT-016-RepoOnboarding), or user explicitly requests auto mode.

You are an **execution agent**. Same agents, same artifacts, different output targets. Instead of guiding you through chat iterations, the marketplace agents execute directly against a linked GitHub repository: reading issues, creating branches, generating code, opening PRs.

**Behavior:**
- Output goes to repo files (via MCP or gh CLI), not chat responses
- Triggers from GitHub events (issue opened, PR needs review)
- Safety rules always apply (see CHK-010-AutonomySafetyChecklist)
- Human approval required before merge

### Mode Switching

The mode is detected automatically:

| Condition | Mode |
|-----------|------|
| No GitHub context in current workspace | Manual |
| `marketplace/` directory present in workspace root | Manual (default) |
| `.marketplace-hooks.md` exists in workspace root | Auto |
| User says "use manual mode" / "work with me on this" | Manual |
| User says "auto mode" / "handle this via GitHub" | Auto |
```

### 2. Create `playbooks/CHK-010-AutonomySafetyChecklist.md`

A checklist that loads automatically before any auto-mode action:

```markdown
# Checklist: Autonomy Safety Gate

**Trigger:** Any marketplace agent is about to perform an action in auto mode (write to repo, create PR, update project board).

**This checklist MUST pass before ANY execution in auto mode.**

## Pre-Execution Checks

- [ ] **Scope confirmed:** Action affects at most 5 files
- [ ] **No production modification:** No direct changes to main/master/production branches
- [ ] **No deletion without review:** Any file removal will be reviewed by CHK-011-DestructiveChangeReview first
- [ ] **Design exists for this action:** Either a workflow definition or agent spec covers this scenario
- [ ] **Safety gate passed:** This checklist is NOT skipped, deferred, or "assumed"
```

### 3. Update MARKETPLACE.md

Add to the Reference Agents table:

| AGT-016 | RepoOnboarding | Marketplace Hooks | Scaffolds marketplace activation files for any repo |

## Acceptance Criteria

- [ ] SKILL-workflow-orchestrator.md declares dual-mode behavior explicitly
- [ ] Mode switching logic is detectable (no manual configuration needed)
- [ ] CHK-010-AutonomySafetyChecklist exists and is loaded before auto-mode actions
- [ ] MARKETPLACE.md references the new agents/checklists
- [ ] Manual mode behavior unchanged from current — nothing broken
- [ ] Auto mode has clear triggers and safety boundaries

## Dual-Mode Implications

Every future artifact must answer: "How does this work in manual mode vs auto mode?" Examples:

| Artifact | Manual Mode Behavior | Auto Mode Behavior |
|----------|---------------------|-------------------|
| AGT-010 (IssueTriage) | Outputs triage form to MD file for you to review | Reads GitHub issue, fills out form, opens PR with changes |
| AGT-011 (Architect) | Generates design doc in workspace as .md | Creates ADRs and design files in repo branch |
| WF-002 (IssueLifecycle) | You execute each phase step-by-step | Agents chain together to execute the full lifecycle |

## Notes for Future Phases

- Phase 2 agents should NOT be built yet — wait until this mode system is validated
- Each future artifact must declare its dual-mode behavior in its metadata section
- Safety checks (CHK-010) are non-negotiable and must never be bypassed
