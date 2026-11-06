# Contributing to the Workflow Marketplace

All conventions are in [**ASSETS-SPECIFICATIONS.md**](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md). Read that file before creating, updating, or removing any marketplace asset.

This file is a condensed reference — point your agent here instead of duplicating content across multiple docs.

## Architecture Principles

**Three-layer model:**
1. **Skills** = Core logic/knowledge (self-contained, auto-detected, environment-agnostic)
2. **Thin-layer agents** = Workflow guides (orchestrate skills, visible in VS Code dropdown)
3. **Local subagents** = Hidden procedure wrappers (pin skills for local LLMs, `user-invocable: false`)

## Plugin Structure

Every plugin in `plugins/` MUST have this flat layout. **Only agents and skills are native components** — everything else is a reference file bundled inside a skill's `references/` folder:

```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
├── agents/              ← Agent spec files (*.agent.md)
│   └── <agent-name>.agent.md
└── skills/              ← SKILL.md in kebab-case subfolders
    └── <skill-name>/
        ├── SKILL.md     ← Skill definition (registered in plugin.json)
        └── references/  ← Reference files only (no standalone lifecycle)
            ├── CHK-010.md      ← checklist
            ├── prompt.md         ← template/custom prompt
            ├── KP-001.md         ← knowledge pack
            └── ...               ← other reference files
```

> ⚠️ **Only agents and skills are native plugin components.** Checklists, prompts/templates, knowledge packs, and workflows are reference files bundled inside a skill's `references/` folder. They only exist as artifacts attached to a skill.

> ⚠️ **`plugin.json` is mandatory** — registers both agents AND skills. Without it, VS Code cannot discover or install your plugin. See the [plugin authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) for the complete schema.

## Canonical Schema (Enforced by asset-builder)

### Agents — Frontmatter (VS Code-native fields only)
```yaml
---
name: kebab-case-name          # Required: matches filename
description: "..."             # Required
usage: direct | hybrid | orchestrated  # Required
status: draft | ready          # Required
created: YYYY-MM-DD            # Required
user-invocable: true | false  # Optional: false for hidden subagents
---
```

**Body metadata (repo-internal):** Category, Type, Complexity, VRAM Budget, Dependencies, Skills, Knowledge Packs

### Skills — Frontmatter (minimal)
```yaml
---
name: kebab-case-name          # Required: matches directory name
description: "..."             # Required
---
```

**Body metadata (repo-internal):** Usage, Status, Created, Category, Dependencies, Knowledge Packs

**Rules:**
- `usage: orchestrated` ⇒ MUST also set `user-invocable: false` (enforced by asset-builder)
- Every `usage: orchestrated` agent MUST list `skills: [...]` in body Dependencies (enforced by asset-builder)

## Table of Contents

| Topic | Location in ASSETS-SPECIFICATIONS.md |
|-------|-------------------------------------|
| Plugin manifest (plugin.json) | [Plugin Manifest](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#plugin-manifest-pluginjson) |
| Asset types and paths | [Asset Types and Paths](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#asset-types-and-paths) |
| Agent frontmatter specs | [File Format: `.agent.md`](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#file-format-agentmd) |
| Skill frontmatter & format | [Skill Spec Format](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#skill-spec-format-skillxxx--named-skills) |
| Marketplace discovery | [Marketplace Discovery](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#marketplace-discovery-required-for-browsing) |
| Canonical schema | See ASSETS-SPECIFICATIONS.md above |
| Versioning & docs sync | [Version Control Rules](#version-control-rules) below |

## Version Control Rules

**Update these files together — never just one:**

| File | When to update |
|------|---------------|
| `plugin.json` | Every asset change + version bump |
| `marketplace.json` | New plugin or version change |
| `.vscode/settings.json` | Local dev path changes |

> ⚠️ **Version sync is mandatory.** Every plugin's `version` in its own `plugin.json` MUST match the version listed in `marketplace.json`. If they diverge, VS Code may fail to detect updates.

**Version bump rules:**

| Change Type | Version Bump |
|-------------|-------------|
| PATCH — Asset additions, minor docs | 0.1.0 → 0.1.1 |
| MINOR — New plugins, new asset types, structural changes | 0.1.0 → 0.2.0 |
| MAJOR — Breaking changes to install paths or conventions | 0.1.0 → 1.0.0 |

> **Note:** Current version target is **0.3.0** (MINOR) for structural changes in the optimization plan.

## Adding a Plugin or Asset

1. Follow the standards in [ASSETS-SPECIFICATIONS.md](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md)
2. Use the **asset-builder** agent to scaffold new assets — it enforces the canonical schema automatically
3. Update `plugin.json` with version bump
4. Update root `marketplace.json` if adding a new plugin entry
5. **Validate against canonical schema** before committing
6. Reload VS Code or use "Plugins → Check for Updates"

> ⚠️ Agent `name` in frontmatter must be kebab-case and match the filename pattern. Paths are relative to plugin root: `agents/<agent-name>.agent.md`.

## Before Creating New Assets

Ask the **asset-builder** agent:
```
"Use asset-builder to create a new skill for X"
"Use asset-builder to create a new agent for Y"
```

The asset-builder will:
1. Ask about category, usage type, triggers
2. Enforce canonical frontmatter schema
3. Place non-standard fields in body metadata
4. Validate visibility and skill-pinning rules
