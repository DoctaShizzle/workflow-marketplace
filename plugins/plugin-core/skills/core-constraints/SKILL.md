---
name: core-constraints
description: "Reference skill: Fundamental LLM constraints that apply across all modes. Load this directly as foundational knowledge for understanding LLM limitations and mitigation strategies."
usage: reference
---

# Skill: Core Constraints

## Metadata

| Field | Value |
|-------|-------|
| Usage | reference |
| Status | ready |
| Created | 2026-11-06 |
| Category | Constraints |
| Dependencies | [] |
| Knowledge Packs | [KP-001] (in `references/KP-001.md`) |

## Purpose

Defines the fundamental constraints that all LLM-based workflows must respect, regardless of mode (cloud or local). These constraints ensure reliable, predictable behavior by working within the inherent limitations of LLM context windows and state management.

## When to Use

This skill provides the foundational knowledge that other skills and agents build upon. It is automatically referenced by:
- consistency-check (for scope validation)
- phased-planning (for dependency chain limits)
- issue-triage (for complexity estimation)

## Core Principles

### 1. Context is Finite
All LLM interactions have a limited context window. While specific sizes vary, the practical reasoning capacity is always bounded. This means:
- You cannot hold infinite information in memory
- Large tasks must be decomposed into smaller chunks
- Cross-references must be explicit and verifiable

### 2. State is Not Memory
LLMs do not maintain state across sessions or long conversations. Therefore:
- All important state must be externalized to files
- Checkpoints are mandatory, not optional
- "I'll remember this for later" never works

### 3. Complexity Compounds
The more files, dependencies, and phases involved, the higher the risk of inconsistency. This is a fundamental property of LLM-based workflows, not a configuration issue.

## Trigger Conditions

This skill is **not directly triggered** by user requests. Instead, it is referenced by other skills and agents that need to enforce constraints. However, you can explicitly reference it when:
- User asks about LLM limitations or best practices
- You need to justify why a task must be chunked or checkpointed
- You're designing a new workflow and need to respect constraints

**Keywords:** `constraints`, `context limit`, `LLM limitations`, `best practices`, `safety limits`
