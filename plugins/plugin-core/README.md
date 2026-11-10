# Plugin: Core

**ID:** `plugin-core`  
**Version:** 0.4.0  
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
- design-orchestration *(NEW - end-to-end design workflow)*
- design-documentation *(NEW - structured historical decision logging)*
- brainstorming-strategy *(NEW - creativity frameworks)*
- requirement-elicitation *(NEW - systematic requirement gathering)*
- diff-based-edit
- phased-planning
- requirements-coverage
- templates *(NEW template: TPL-structured-design-log.md)*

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

**Use Cases:**
- Turn vague ideas into structured designs (Factorio mods, features, architectures)
- Maintain historical decision logs for all design documents
- Guided workflow via design-studio agent
- Auto-detection of design phases and transitions

> Thin-layer agents are optional for both modes. Install them if you need workflow guidance.
