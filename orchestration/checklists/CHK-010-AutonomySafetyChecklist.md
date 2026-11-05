# Checklist: Autonomy Safety Gate (CHK-010)

**Trigger:** Any marketplace agent is about to perform an action in auto mode (write to repo, create PR, update project board).

**This checklist MUST be loaded and mentally checked before ANY execution in auto mode. It is NEVER skipped, deferred, or "assumed".**

## Pre-Execution Checks

- [ ] **Scope confirmed:** Action affects at most 5 files
- [ ] **No production modification:** No direct changes to main/master/production branches
- [ ] **No deletion without review:** Any file removal will be reviewed by CHK-011-DestructiveChangeReview first
- [ ] **Design exists for this action:** Either a workflow definition or agent spec covers this scenario
- [ ] **Safety gate passed:** This checklist is explicitly checked, not glossed over

## What "Checked" Means

The agent must explicitly acknowledge each gate item in its reasoning before acting. Not "assume all pass" — actually verify and state the result of each check. If any check fails, the action stops and reports to user.
