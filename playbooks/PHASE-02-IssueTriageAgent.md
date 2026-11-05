---
description: "Create AGT-issue-triage agent spec — classifies issues, estimates complexity, identifies dependencies, recommends workflows. Entry point for any GitHub-connected marketplace activation."
usage: orchestrated
status: ready
created: 2026-11-05
---

# Playbook: PHASE-02-IssueTriageAgent

## Metadata

| Field | Value |
|-------|-------|
| Phase | 2 |
| Status | Ready to execute |
| Patched by | Marketplace-Evolution-Roadmap review: adds MemoryLibrarian/ConsistencyAuditor to later phases |
| Depends On | PHASE-01-DualModeSystem, GH integration layer (Phase 4 can be concurrent) |

## Roadmap Alignment Notes

The attached Marketplace-Evolution-Roadmap confirms:
- Triage = issue triage capability in the roadmap's agent ecosystem
- Issue Lifecycle Workflow matches exactly: Triage → Architecture → Planning → Implementation → Review → Coverage Audit → PR Creation → Issue Update

### What to watch for during execution

When you create AGT-010, ensure it supports both:
- Manual mode: produces triage form in workspace (for your design-to-code flow)
- Auto mode: reads from GitHub, creates PRs (for autonomous operation)

The roadmap's Principle 3 (Context Is Not Memory) means this agent MUST output a persistent triage asset, not just a chat response. Store the triage as an MD file that survives session boundaries.

Create AGT-010 (IssueTriageAgent) — the agent that classifies issues, estimates complexity, identifies dependencies, and determines which workflow to run. This is the first "execution" agent because it's the entry point for any GitHub-connected marketplace activation.

## Prerequisites

- PHASE-01 validated: mode system works in SKILL-workflow-orchestrator.md
- CHK-010-AutonomySafetyChecklist exists (from Phase 1)
- GH integration abstraction layer exists (can build concurrently with Phase 4, but must exist before execution)

## Artifacts to Create/Modify

### 1. AGT-010-IssueTriage Agent Spec (`orchestration/subagents/AGT-issue-triage.agent.md`)

> **Naming convention from Phase 9:** Use `AGT-issue-triage.agent.md`, NOT `AGT-010-IssueTriage.md`. Descriptive functional names, not sequential numbers.

Dual-mode behavior:
- **Manual:** Reads issue text (copied or linked), produces triage form as MD file in workspace
- **Auto:** Reads GitHub issue via GH integration layer, fills out triage form, creates PR with changes

Key sections the agent must define:

```markdown
## Trigger Conditions
- Manual mode: "triage this issue" / user pastes an issue description
- Auto mode: issue_opened event (via GH integration)

## Triage Output Format
Each triage produces a structured form with:
- Issue Summary (1-2 sentences)
- Classification: feature, bug, refactor, docs, task, epik
- Complexity Estimate: low/smedium/high/xhigh
- Dependencies: list of affected components or other issues
- Recommended Workflow: WF-002 (IssueLifecycle), WF-003 (ADR), WF-004 (DocRefactor), etc.
- Risk Assessment: high/medium/low with justification
- Suggested Branch Strategy: feature/fix/docs/etc + naming convention

## Complexity Estimation Rules
Use existing KP-001 constraints to ground estimates:
- 1-2 files, <200 lines → low
- 3-5 files, <500 lines → medium  
- >5 files or >500 lines → high (requires chunking via chunk-processor)
```

### 2. Workflow Classification Logic

The triage agent needs a decision matrix mapping issue characteristics to workflows:

| If Issue Is | And Has | Then | Output |
|-------------|---------|------|--------|
| Feature request | Design decisions needed | WF-002 (IssueLifecycle) | Architecture → Planning → Implementation |
| Bug report | Specific error message, stack trace | Workflow-006 (Debugging) | Root cause analysis → Fix → Test |
| Documentation gap | Vague description, "how to" language | Workflow-005 (DocRefactor) | Discovery → Content plan → Write |
| Architectural change | Cross-cutting concerns | WF-003 (ADR Creation) | ADR draft → Review gate → Approval |
| Task/small fix | Single component | WF-002 (IssueLifecycle, trimmed) | Implementation → Coverage check → PR |

### 3. Update catalog.json

Add AGT-010 entry with id, type, name, packagePath, sourcePath, usage, installTo, howUsed.

## Acceptance Criteria

- [ ] AGT-010 spec declares dual-mode behavior explicitly
- [ ] Manual mode: produces triage form that a human can review and edit
- [ ] Auto mode: reads from GitHub, writes to PR/branch (never directly to main)
- [ ] Complexity estimation grounded in KP-001 constraints (not guesses)
- [ ] Workflow recommendation logic is explicit (decision matrix, not vague "depends")
- [ ] CHK-010 safety check loads before any auto-mode execution

## Notes for Future Phases

- This agent's complexity estimates feed into AGT-012 (Planner) — shared data contract needed
- Auto-mode output from triage can trigger AGT-011/AGT-012 automatically if mode is "auto" and user has confidence set to "delegate"
- The triage form itself becomes the artifact that bridges manual and auto modes
