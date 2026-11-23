---
name: agent-safety-gate
description: "Integration/Orchestration skill: Review autonomous actions and packaged MCP server definitions. Primarily orchestrated by workflow agents, but can be loaded directly for pre-execution safety checks."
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
| Checklists | [Autonomy](references/CHK-010.md), [MCP server review](references/CHK-mcp-server.md) |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Agent entering auto mode before any write operation | Loads CHK-010 from `references/CHK-010.md` to validate safety constraints |
| Adding, enabling or changing a plugin MCP server | Review `references/CHK-mcp-server.md` before installation or startup; stop on unresolved items |
| Manual invocation | Displays the checklist in a review panel |

## Purpose

Use the checklist for the action being reviewed. Passing an MCP configuration review does not waive host approvals or the CHK-010 gate on subsequent auto-mode writes.
