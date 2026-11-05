# Plugin: Software Engineering

**ID:** `plugin-software-engineering`  
**Category:** Full software engineering pipeline  
**Version:** 0.1.0  
**Dependencies:** `plugin-local-llm-core` (install this first)  
**Install Order:** 2  
**Status:** Draft — assets created during playbook execution (Phases 2-5)

## Purpose

End-to-end processing of GitHub issues into code changes: **triage → architecture → planning → implementation → review → coverage → consistency audit → PR creation.**

This is one pipeline. All agents here form a single chain: when AGT-010 triages an issue, the output feeds AGT-011 (Architect), which feeds AGT-012 (Planner), which feeds AGT-013 (Implementer), and so on.

## When to Install

Install this if you:
- Process GitHub issues in VS Code (bug fixes, features, refactors)
- Want the full pipeline: someone reports an issue → it becomes a PR automatically
- Use local LLMs for software engineering work

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| AGT-010 IssueTriage | agent | `.agents/` | **Direct** — invoked to triage GitHub issues |
| AGT-011 Architect | agent | `.agents/` | **Hybrid** — auto-detected + invokable for architecture |
| AGT-012 Planner | agent | `.agents/` | **Hybrid** — auto-detected + invokable for planning |
| AGT-013 Implementer | agent | `.agents/` | **Hybrid** — auto-detected + invokable for implementation |
| AGT-014 Reviewer | agent | `.agents/` | **Hybrid** — auto-detected + invokable for reviews |
| AGT-015 CoverageAgent | agent | `.agents/` | Orchestrated — used by AGT-014 only |
| AGT-018 ConsistencyAuditor | agent | `.agents/` | **Hybrid** — auto-detected + invokable for audits |
| TPL-015 ADR Template | template | `.agents/templates/` | Orchestrated — referenced by AGT-011 only |

## Installation

Copy the entire `assets/` directory to your workspace's `.agents/` folder:

```
.
├── .agents/
│   ├── AGT-010.agent.md     ← from assets/issue-triage/
│   ├── AGT-011.agent.md     ← from assets/architect/
│   ├── AGT-012.agent.md     ← from assets/planner/
│   ├── AGT-013.agent.md     ← from assets/implementer/
│   ├── AGT-014.agent.md     ← from assets/reviewer/
│   ├── AGT-015.agent.md     ← from assets/coverage-agent/
│   ├── AGT-018.agent.md     ← from assets/consistency-auditor/
│   └── templates/
│       └── TPL-015-Adr.prompt.md  ← from assets/templates/
```

**TL;DR:** Copy `assets/` → `.agents/`, preserving subdirectory structure. Open a new Copilot Chat session — all agents load automatically.

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "triage this issue") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |
