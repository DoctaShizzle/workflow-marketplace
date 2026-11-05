# Plugin: Safety Gates

**ID:** `plugin-safety-gates`  
**Category:** Pre-execution safety checks  
**Version:** 0.1.0  
**Dependencies:** None (standalone — install anytime)  
**Install Order:** 4 (or anytime, independent of other plugins)  
**Status:** Ready ✅

## Purpose

The CHK-010 autonomy safety gate that loads **before any auto-mode action**. Checks scope limits, prevents unreviewed deletions, blocks production writes, and verifies design artifacts exist before execution.

## When to Install

Install this even without the full core stack if you:
- Use any auto-mode agents that modify files
- Want a safety guardrail against autonomous operations
- Prefer a lightweight standalone plugin (just 1 agent spec)

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| CHK-010 AutonomySafetyChecklist | checklist | `.agents/checklists/` | Orchestrated — auto-loaded before every auto-mode action |

## Installation

```
.
├── .agents/
│   └── checklists/
│       └── CHK-010.md         ← from assets/checklists/
```

**TL;DR:** Copy `assets/checklists/CHK-010.md` → `.agents/checklists/CHK-010.md`. No other files needed.

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "run safety check") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |

CHK-010 is **always orchestrated**: it loads silently as a pre-flight check before any agent writes files, creates branches, or modifies code. You never need to call it manually.
