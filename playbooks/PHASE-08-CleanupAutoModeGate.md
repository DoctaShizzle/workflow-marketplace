---
description: "Remove non-functional auto-mode gate and orphaned internal details from SKILL.md. Enable auto mode by removing safety scaffolding when all auto-mode agents are defined."
usage: direct
status: ready
created: 2026-11-05
---

# Playbook: PHASE-08-CleanupAutoModeGate

## Metadata

| Field | Value |
|-------|-------|
| Phase | 8 |
| Status | Ready to execute |
| Depends On | PHASE-05 (code-implementer + pr-reviewer), PHASE-06 (coverage-agent + consistency-auditor) — all auto-mode agents must exist |
| Files Modified | `plugins/plugin-local/skills/local-orchestrator/SKILL.md` |

## Objective

Remove the non-functional auto-mode gate and the orphaned "Internal Implementation Details" section from SKILL.md, making the auto mode fully functional for the first time. This is a cleanup phase that finalizes the transition to dual-mode operation.

## Prerequisites

- architect-and-adrs, implementation-planner exist in `plugin-local`, issue-triage exists in `plugin-core`
- code-implementer, pr-reviewer exist in `plugin-github-integration` (after Phase 5)
- consistency-check, requirements-coverage skills exist in `plugin-core`
- `marketplace.json` includes all new plugins with valid paths
- All agent specs reference each other correctly (no broken cross-references)

## Artifacts to Modify

### 1. local-orchestrator/SKILL.md — Remove auto-mode gate block

Find the non-functional notice after `### MODE: Auto`:

**Remove this block:**
```markdown
> **NON-FUNCTIONAL** until playbook is implemented.
```

Path reference updated: `plugins/plugin-local/skills/local-orchestrator/SKILL.md`

## Acceptance Criteria

- [ ] No mention of "NON-FUNCTIONAL" or "preserved" in `local-orchestrator/SKILL.md`
- [ ] Auto mode is active when conditions are met (`.marketplace-hooks.md` exists, user requests it, etc.)
- [ ] No dead code, orphaned schemas, or pseudocode that doesn't map to actual behavior
- [ ] File ends at `When NOT to Activate This Skill` or similar natural endpoint

## Notes

- This phase is intentionally last because it removes safety scaffolding. Only run when you're confident all auto-mode agents are defined.
