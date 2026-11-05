# Plugin: Local LLM Core

**ID:** `plugin-local-llm-core`  
**Category:** Core constraint mitigation  
**Version:** 0.1.0  
**Dependencies:** None (standalone)  
**Install Order:** 1 — install this first  
**Status:** Ready ✅

## Purpose

Installs everything that fixes local LLM flaws (context overflow, lost state, dropped requirements). This is the **only plugin you need for basic workflow orchestration** with a local LLM.

## When to Install

Install this if you:
- Run a local LLM (Qwen3 6 35B, LLaMA, Mistral, etc.)
- Work on complex multi-step tasks that exceed context windows
- Switch between multiple chat threads and lose progress
- Have ever seen "I forgot the earlier requirement" or lost work across sessions

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| `SKILL-workflow-orchestrator` | skill | `.agents/skills/` | **Hybrid** — auto-detected for any multi-step task. Main entry point. |
| AGT-001 ChunkProcessor | agent | `.agents/` | Orchestrated — used by AGT-002 and AGT-007 only |
| AGT-002 PhasedPlanner | agent | `.agents/` | **Hybrid** — auto-detected + invokable for complex planning |
| AGT-003 ContextPreservation | agent | `.agents/` | Orchestrated — used during phased execution |
| AGT-004 IncrementalRefactorer | agent | `.agents/` | **Hybrid** — auto-detected + invokable for refactoring |
| AGT-005 DesignChunker | agent | `.agents/` | Orchestrated — used by AGT-011 only |
| AGT-006 RefiningGate | agent | `.agents/` | Orchestrated — validation gate before coding |
| AGT-007 WorkflowOrchestrator | agent | `.agents/` | **Hybrid** — core orchestrator logic |
| AGT-009 MarketplaceContributor | agent | `.agents/` | **Direct** — invoked to create/update marketplace assets |
| KP-001 LocalLLMConstraints | knowledge-pack | `.agents/knowledge-packs/` | Hybrid — auto-loaded for local LLM context |
| KP-002 SafeRefactoringPatterns | knowledge-pack | `.agents/knowledge-packs/` | Orchestrated — referenced by AGT-004 |
| SKL-001 ChunkingStrategy | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| SKL-002 CheckpointPattern | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| SKL-003 BoundedContext | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| SKL-004 DiffBasedEdit | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| WF-001 DesignToCode | workflow | `.agents/workflows/` | **Hybrid** — auto-detected + invokable |

## Installation

Copy the entire `assets/` directory to your workspace's `.agents/` folder:

```
.
├── .agents/
│   ├── skills/          ← from assets/skills/ and assets/main-orchestrator/
│   ├── workflows/       ← from assets/workflows/
│   └── knowledge-packs/ ← from assets/knowledge-packs/
├── AGT-001.agent.md     ← from assets/chunk-processor/
├── AGT-002.agent.md     ← from assets/phased-planner/
├── ...
```

**TL;DR:** Copy `assets/` → `.agents/`, preserving subdirectory structure. Open a new Copilot Chat session — the orchestrator loads automatically.

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "create a new agent spec") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |
