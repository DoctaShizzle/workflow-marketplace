# Plugin: Safety Gates

**ID:** `plugin-safety-gates`  
**Category:** Pre-execution safety checks  
**Version:** 2.0.0
**Dependencies:** None (standalone — install anytime)  
**Install Order:** 4 (or anytime, independent of other plugins)  
**Status:** Ready ✅

## Purpose

The CHK-010 autonomy safety gate that loads **before any auto-mode action**. Checks scope limits, prevents unreviewed deletions, blocks production writes, and verifies design artifacts exist before execution.

## When to Install

Install this even without the full core stack if you:
- Use any auto-mode agents that modify files
- Want a safety guardrail against autonomous operations
- Review an MCP server before publishing, installing or updating a plugin

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| [CHK-010](skills/agent-safety-gate/references/CHK-010.md) | Skill reference | `skills/agent-safety-gate/references/` | Before auto-mode actions |
| [MCP server review](skills/agent-safety-gate/references/CHK-mcp-server.md) | Skill reference | `skills/agent-safety-gate/references/` | Review the definition and permissions before enablement or update |

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "run safety check") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |

CHK-010 is **always orchestrated**: it loads silently as a pre-flight check before any agent writes files, creates branches, or modifies code. You never need to call it manually.
