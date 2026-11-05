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
| chunk-processor | agent | `.agents/` | Orchestrated — used by phased-planner and AGT-014 only |
| phased-planner | agent | `.agents/` | **Hybrid** — auto-detected + invokable for complex planning |
| context-preservation | agent | `.agents/` | Orchestrated — used during phased execution |
| incremental-refactorer | agent | `.agents/` | **Hybrid** — auto-detected + invokable for refactoring |
| design-chunker | agent | `.agents/` | Orchestrated — used by AGT-011 only |
| refining-gate | agent | `.agents/` | Orchestrated — validation gate before coding |
| chunking-strategy | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| checkpoint-pattern | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| bounded-context | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |
| diff-based-edit | skill | `.agents/skills/` | **Hybrid** — auto-detected + invokable |

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "create a new agent spec") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |
