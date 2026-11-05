# Plugin: Asset Builder

**ID:** `plugin-asset-builder`  
**Category:** Marketplace operations and asset generation  
**Version:** 0.1.0  
**Dependencies:** None (standalone — but used by all other plugins)  
**Install Order:** 5 (install after core plugin; provides the meta-tool for growing the marketplace)  
**Status:** Ready ✅

## Purpose

AGT-009 **MarketplaceContributor** is the harness for growing the Workflow Marketplace. It enables:

- Creating new assets (agents, skills, templates, checklists, knowledge packs)
- Extending marketplace conventions (adding new artifact types or schemas)
- Generating repo-specific activation hooks (`.instructions.md`, `.agent.md`)
- Enforcing asset creation standards via `ASSETS-SPECIFICATIONS.md`

## When to Install

Install this if you:

- Plan to create new agents, skills, or other assets for the marketplace
- Want to extend marketplace conventions beyond what exists today
- Need repo-specific activation hooks to pull in marketplace content

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| AGT-009 MarketplaceContributor | agent | `.agents/` | **Direct** — invoked to create/update marketplace assets. Not auto-detected. |
| ASSETS-SPECIFICATIONS (SPEC-001) | specification | `.agents/` | **Hybrid** — auto-loaded as context for asset creation; referenced directly when you need to understand the agent spec format. |

## Installation

```powershell
# From the repository root, run from any workspace:
$repoRoot = (Get-Location).Path # or point to your workflow-marketplace repo
Copy-Item -Recurse "$repoRoot\plugins\plugin-asset-builder\assets\*" -Destination ".agents\" -Force
```

## Usage Examples

Invoke AGT-009 directly in Copilot Chat:

```
> create a new agent spec for code review
> add a skill that detects when the user asks about performance
> extend the marketplace conventions with a new artifact type called "workflow"
```

AGT-009 will guide you through its 4-phase workflow: **Interview → Scaffold → Validate → Integrate**.

## Asset Creation Standards

`ASSETS-SPECIFICATIONS.md` defines the format for all `.agent.md` files AGT-009 generates, including:

- YAML frontmatter schema (id, name, type, usage, category, description, status)
- Required sections (Trigger Conditions → Behavior → Output Format → Safety Constraints)
- Agent categories and when to use each `usage` type
- Agent-to-agent communication protocol

AGT-009 follows these standards automatically when creating assets.
