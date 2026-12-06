# Plugin: Core

**ID:** `plugin-core`  
**Version:** 2.0.0
**Status:** Ready ✅

## Purpose

Core constraint mitigation and **design workflow support** for both local and cloud modes. Contains skills as core logic/knowledge and thin-layer agents for workflow guidance.

## When to Install

Install this plugin for:

- **Local Mode:** As the foundation, then add plugin-local for local-specific support
- **Cloud Mode:** As the complete solution (skills auto-detect, thin-layer agents optional)

## Assets

### Skills (Core Logic/Knowledge — Auto-Detected)

- bounded-context
- checkpoint-pattern
- chunking-strategy
- core-constraints
- consistency-check
- design-orchestration
- design-documentation
- [brainstorming-strategy](skills/brainstorming-strategy/SKILL.md) — clarify a decision, compare options and choose a next experiment
- [token-reduction](skills/token-reduction/SKILL.md) — shorten an answer without losing exact commands or caveats
- [coding-behavior](skills/coding-behavior/SKILL.md) — trace, implement and verify a scoped change
- [test-driven-development](skills/test-driven-development/SKILL.md) — turn a behavior mismatch into a regression test
- design-readiness-gate
- requirement-elicitation
- diff-based-edit
- markdown-quality-gate
- phased-planning
- requirements-coverage
- templates

### Thin-Layer Agents (Workflow Guides — Visible in VS Code Dropdown)

- issue-triage
- design-studio *(NEW - guided design workflow orchestrator)*

### Design Workflow Integration
The **Design Studio** ecosystem provides complete support for brainstorming, requirements, and design:

```
brainstorming-strategy → requirement-elicitation → design-orchestration → design-documentation
                        ↓
                   design-studio (orchestrates all)
```

### Use Cases

- Turn vague ideas into structured designs (Factorio mods, features, architectures)
- Maintain historical decision logs for all design documents
- Guided workflow via design-studio agent
- Auto-detection of design phases and transitions

> Thin-layer agents are optional for both modes. Install them if you need workflow guidance.
