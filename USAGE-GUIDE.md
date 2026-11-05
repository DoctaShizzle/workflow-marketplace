# Workflow Marketplace - Usage Guide

## How This Actually Works

You **do not manually select agents**. You just tell the orchestrator what you want to do, and it automatically chains the right sub-agents.

### The Flow (Your Actual Workflow)

**You work in multiple chat threads. The orchestrator knows this.**

Each thread = one logical chunk. You close the thread when you hit context limits or finish a logical unit. Here's how it maps:

```
THREAD 1: Auth Design Brainstorm
┌───────────────────────────────────────────────┐
│ YOU: "Brainstorm authentication architecture" │
│ Orchestrator picks:                           │
│   + KnowledgePack (your constraints)          │
│   + ChunkProcessor → splits into topics       │
│ You brainstorm, write into MD file            │
│ Thread filled up? Write MD, CLOSE THREAD.    │
└───────────────────────────────────────────────┘

THREAD 2: Data Model Design  
┌───────────────────────────────────────────────┐
│ YOU (fresh thread): "Design the data model"   │
│ Orchestrator loads checkpoint from Thread 1   │
│ to establish context anchor                    │
│ You design, write into same MD file           │
│ Thread filled up? Write MD, CLOSE THREAD.    │
└───────────────────────────────────────────────┘

THREAD 3: Refine Auth Section
┌───────────────────────────────────────────────┐
│ YOU (fresh thread): "Refine auth section"     │
│ Orchestrator loads checkpoint + MD file       │
│ You drill down, update the design             │
│ Thread filled up? Write MD, CLOSE THREAD.    │
└───────────────────────────────────────────────┘

THREAD N: Feature Implementation
┌───────────────────────────────────────────────┐
│ YOU (fresh thread): "Implement feature X"     │
│ Orchestrator reads the design from MD         │
│ You code, test, iterate in bounded chunks     │
└───────────────────────────────────────────────┘
```

**The orchestrator's job is to:**
1. **Know which checkpoint to load** when you start a new thread
2. **Tell you what to save before closing** the thread
3. **Chose the right sub-agents** for whatever chunk you're working on now
4. **Not assume everything happens in one chain** — it respects your natural chunking

### What You Actually Type (Thread-by-Thread)

| In Your Current Thread | Orchestrator Does |
|------------------------|-------------------|
| "Brainstorm auth architecture" | Loads constraints → guides brainstorm → tells you what sections to write into MD |
| I'm done with this thread, saving" | Writes checkpoint → summarizes what was accomplished (for next thread) |
| "Continue from where we left off" | Loads checkpoint → reads MD file → resumes exactly where you were |
| "Refine section X in the design doc" | DesignChunker loads only that section → works on it independently |
| "Is the design ready to implement?" | RefiningGate checks readiness criteria |
| "Implement feature Y end-to-end" | Full workflow: read design MD → plan → code → test (bounded scope) |
| "Research X online for my design" | WebResearcher conducts research → synthesizes into findings you paste into MD |

### Thread Lifecycle Protocol

```
START OF THREAD:
  1. Orchestrator checks: does an active checkpoint exist?
     YES → load it, summarize where you left off
     NO  → proceed fresh (new topic)
  
END OF THREAD (before you close it):
  2. Orchestrator triggers: "checkpoint this work"
     Saves all decisions to checkpoint
     Summarizes completed work for next thread
     Lists what's still pending
```

### How Threads Connect via Checkpoints

The key to your multi-thread workflow is that **checkpoints carry state between threads**. Each thread reads the previous checkpoint, does its chunk of work, writes back to both the MD file AND the checkpoint.

```
Thread 1: checkpoint A → "Auth design started. Sections: Overview✓, JWT Strategy (draft)"
           ↓ write to architecture.md
           
Thread 2: loads checkpoint A → continues where Thread 1 left off → checkpoint B → "JWT Strategy ✓, Refresh Tokens (draft)"
           ↓ update architecture.md  
           
Thread 3: loads checkpoint B → ...
```


### What You Actually Type

| You Say | Orchestrator Auto-Picks |
|---------|------------------------|
| "Brainstorm architecture for X" | DesignChunker + PhasedPlanner |
| "Drill down on section Y" | DesignChunker (focused mode) |
| "This design is ready, let's code" | RefiningGate → then coding agents |
| "Search the web for opinions on Z" | WebResearcher agent |
| "Review this doc before I proceed" | DocumentationDriller + QualityChecker |
| "I'm refactoring X across Y files" | IncrementalRefactorer |
| "Save my work, I'll continue later" | ContextPreservation (checkpoint) |
| Any large task | ChunkProcessor (automatic guard) |

### Checkpoints: Your Safety Net

Whenever you say "stop", "save", "continue later", or switch sessions:
- **ContextPreservation** automatically writes a checkpoint file
- When you return, the checkpoint is loaded and summarised for you
- You never lose your place

## File Structure

```
workflow-marketplace/
├── MARKETPLACE.md          ← Agent/skill/workflow index
├── USAGE-GUIDE.md          ← This file
│
├── agents/                 ← Reusable specialist agents (the "workers")
│   ├── AGT-001-ChunkProcessor.md
│   ├── AGT-002-PhasedPlanner.md
│   ├── AGT-003-ContextPreservation.md
│   ├── AGT-004-IncrementalRefactorer.md
│   ├── AGT-005-DesignChunker.md        ← Your #1 most-used agent
│   ├── AGT-006-RefiningGate.md         ← Gate before coding
│   ├── AGT-007-WorkflowOrchestrator.md  ← Always runs first
│   └── ... (market research, documentation agents)
│
├── skills/                 ← Methods and patterns (HOW to do things)
│   ├── SKL-001-ChunkingStrategy.md
│   ├── SKL-002-CheckpointPattern.md
│   ├── SKL-003-BoundedContext.md
│   └── SKL-004-DiffBasedEdit.md
│
├── workflows/              ← Named sequences of agents (the "pipelines")
│   ├── WF-001-DesignToCode.md          ← Your primary workflow
│   ├── WF-002-MarketResearch.md
│   ├── WF-003-LargeRefactor.md
│   └── ...
│
├── templates/              ← Fill-in-the-blank formats
│   ├── TPL-001-TaskPlan.md
│   ├── TPL-002-ADR.md
│   ├── TPL-003-CoverageReport.md
│   └── TPL-004-PhaseCheckpoint.md
│
├── knowledge-packs/        ← Domain knowledge (your constraints, patterns)
│   ├── KP-001-LocalLLMConstraints.md    ← Your hardware limits
│   ├── KP-002-SafeRefactoringPatterns.md
│   └── ...
```

## Quick Reference: Which Agent Fixes Which Problem

| Problem You Face | Agent That Fixes It | How to Trigger |
|-----------------|---------------------|---------------|
| "Context cuts off / I lose the thread" | **ChunkProcessor** (auto) + **DesignChunker** | Any large request — auto-triggers. Or: "chunk this first" |
| "I forgot what we decided earlier" | **ContextPreservation** | "save my state" or "checkpoint" before stopping |
| "This design doc is too big to work on" | **DesignChunker** | "drill down on section X" — auto-picks |
| "Is this design ready for coding?" | **RefiningGate** | "is this ready?" or "let's code this" |
| "Web research on product opinions" | **WebResearcher** | "research X online" or "what do people say about Y" |
| "Review my doc before I proceed" | **DocumentationDriller** + **QualityChecker** | "review this" |
| "I need to refactor 10 files safely" | **IncrementalRefactorer** | "refactor X across Y files" — auto-picks |
| "Plan this out in phases" | **PhasedPlanner** | "plan this step by step" or "phase it out" |

## The Orchestrator (AGT-007) - Your Entry Point

**Every request flows through the orchestrator first.** It does:

1. **Intent classification** — what kind of work is this?
2. **Marketplace search** — which existing agents/skills apply?
3. **Dependency resolution** — what order do they run in?
4. **Plan generation** — structured sequence of agent calls
5. **Execution** — runs the plan, reports results

You never need to think about which agent to use. Just describe what you want.

### Orchestrator Input/Output

```yaml
# What orchestrator receives (from you)
request:
  natural_language: string
  known_context: object  # optional: current state, prior decisions
  
# What orchestrator returns
plan:
  intent: string              # e.g., "architecture_design", "market_research"
  agents_chained: [string]    # e.g., ["AGT-001", "AGT-005", "AGT-002"]
  workflow_used: string       # e.g., "WF-001-DesignToCode"
  expected_output: object     # what to expect when complete
  checkpoints: [object]       # where state will be saved
```
