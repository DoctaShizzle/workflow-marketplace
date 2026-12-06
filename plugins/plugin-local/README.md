# Plugin: Local

**ID:** `plugin-local`  
**Version:** 2.0.0
**Status:** Ready ✅

## Purpose

Local LLM support layer. Provides local-orchestrator skill and hidden subagents that pin skills for local context management.

## When to Install

Install this plugin **only for local LLM mode** (e.g., on your GeForce 3090). Do NOT install for cloud mode.

**Prerequisite:** Install `plugin-core` first. The local workflow reuses its brainstorming, coding, TDD and concise-handoff skills. For GitHub auto mode, also install `plugin-github-integration` and `plugin-safety-gates`; installing local alone does not supply either.

## Assets

### Skills
- local-orchestrator (scoped to local mode only)

### Thin-Layer Agents (Workflow Guides — Visible in VS Code Dropdown)
- architect-and-adrs
- implementation-planner

### Hidden Local Subagents (Pin Skills for Local LLMs)
- chunk-processor → pins chunking-strategy
- context-preservation → pins checkpoint-pattern
- design-chunker → pins chunking-strategy
- incremental-refactorer → pins diff-based-edit
- memory-librarian → pins checkpoint-pattern
- phased-planner → pins phased-planning
- refining-gate → pins design-readiness-gate

> All subagents have `usage: orchestrated` + `user-invocable: false`. They are hidden from VS Code dropdown and explicitly pin skills for local LLMs that cannot auto-detect them reliably.
