---
name: agent-safety-gate
description: "SKILLS-SPECIFICATIONS.md updated safety gate wrapper for CHK-010 autonomy checklist."
---

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Agent entering auto mode before any write operation | Loads CHK-010 from references/ to validate safety constraints |
| Manual invocation | Displays the safety checklist in a review panel |

## Purpose

Wraps the CHK-010 autonomy safety gate as a registered skill so it can be loaded by VS Code. The actual checklist file lives in `references/CHK-010.md` as a bundled reference artifact.
