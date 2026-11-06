---
name: agent-safety-gate
description: "Safety skill: Wrapper for CHK-010 autonomy checklist. Primarily orchestrated by github-integration-agent and other agents requiring safety validation, but can be loaded directly for safety checks before auto-mode operations."
usage: orchestrated
---

# Skill: Agent Safety Gate

## Metadata

| Field | Value |
|-------|-------|
| Usage | orchestrated |
| Status | ready |
| Created | 2026-11-05 |
| Category | Safety |
| Dependencies | [] |
| Knowledge Packs | [CHK-010] (checklist file in `references/CHK-010.md`) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Agent entering auto mode before any write operation | Loads CHK-010 from `references/CHK-010.md` to validate safety constraints |
| Manual invocation | Displays the checklist in a review panel |

## Purpose

Wraps the CHK-010 autonomy safety gate as a registered skill so it can be loaded by VS Code. The actual checklist file lives in `references/CHK-010.md` as a bundled reference artifact.
