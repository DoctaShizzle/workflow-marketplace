# Contributing to the Workflow Marketplace

All conventions are in [**ASSETS-SPECIFICATIONS.md**](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md). Read that file before creating, updating, or removing any marketplace asset.

This file is a condensed reference — point your agent here instead of duplicating content across multiple docs.

## Architecture Principles

**Three-layer model:**
1. **Skills** = Core logic/knowledge (self-contained, auto-detected, environment-agnostic)
2. **Thin-layer agents** = Workflow guides (orchestrate skills, visible in VS Code dropdown)
3. **Local subagents** = Hidden procedure wrappers (pin skills for local LLMs, `user-invocable: false`)

## Plugin Structure

Each plugin uses a Copilot manifest. Include only the components you ship:

```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
├── .mcp.json             ← Optional portable MCP server definitions
├── agents/  ← Copilot agent spec files (*.agent.md)
│   └── <agent-name>.agent.md
└── skills/              ← SKILL.md in kebab-case subfolders
    └── <skill-name>/
        ├── SKILL.md     ← Auto-discovered skill definition
        └── references/  ← Reference files only (no standalone lifecycle)
            ├── CHK-010.md      ← checklist
            ├── prompt.md         ← template/custom prompt
            ├── KP-001.md         ← knowledge pack
            └── ...               ← other reference files
```

`plugin.json` declares package metadata and explicit component paths. Marketplace sources are relative to the repository root (`./plugins/<name>`).

### Contributing an MCP server

Identify the external capability and its consuming skill. Follow the [MCP format and dependency rules](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md#mcp-servers) and complete the [server review checklist](plugins/plugin-safety-gates/skills/agent-safety-gate/references/CHK-mcp-server.md). Document setup, client-managed auth, minimum permissions, duplicate handling and a read-only smoke test in the plugin README. Do not start a server to validate JSON.

From the repository root, check catalogue parity and declared exports without fetching schemas or starting servers (PowerShell):

```powershell
if ((Get-FileHash marketplace.json).Hash -ne (Get-FileHash .github/plugin/marketplace.json).Hash) {
    throw "Marketplace mirror is stale"
}
foreach ($entry in (Get-Content marketplace.json -Raw | ConvertFrom-Json).plugins) {
    $manifest = Get-Content (Join-Path $entry.source plugin.json) -Raw -ErrorAction Stop | ConvertFrom-Json
    if ($entry.name -ne $manifest.name -or $entry.version -ne $manifest.version) {
        throw "Catalogue mismatch: $($entry.name)"
    }
    foreach ($path in @($manifest.agents, $manifest.skills, $manifest.mcpServers) | Where-Object { $_ }) {
        if (-not (Test-Path -LiteralPath (Join-Path $entry.source $path))) { throw "Missing export: $path" }
    }
}
```

Also resolve each catalog `source` from the repository root and compare the manifest name/version with the entry. A valid schema alone does not verify the transport, permissions, or client sign-in.

## Canonical Schema (Enforced by asset-builder)

### Agents — Frontmatter (VS Code-native fields only)
```yaml
---
name: kebab-case-name          # Required: matches filename
description: "..."             # Required
user-invocable: true | false  # Optional: false for hidden subagents
---
```

**Body metadata (repo-internal):** Usage (direct, hybrid or orchestrated), Status, Created, Category, Type, Complexity, VRAM Budget. List skill and provider requirements in Dependencies; these entries do not install other plugins or grant permissions.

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
| `marketplace.json` and `.github/plugin/marketplace.json` | New plugin or version change; keep byte-identical |
| `.vscode/settings.json` | Local dev path changes |

> ⚠️ **Version sync is mandatory.** Every plugin's `version` in its own `plugin.json` MUST match the version listed in `marketplace.json`. If they diverge, VS Code may fail to detect updates.

**Version bump rules:**

| Change Type | Version Bump |
|-------------|-------------|
| PATCH — Asset additions, minor docs | 0.1.0 → 0.1.1 |
| MINOR — New plugins, new asset types, structural changes | 0.1.0 → 0.2.0 |
| MAJOR — Breaking changes to install paths or conventions | 0.1.0 → 1.0.0 |

## Adding a Plugin or Asset

1. Follow the standards in [ASSETS-SPECIFICATIONS.md](plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md)
2. Use the **asset-builder** agent to scaffold new assets — it enforces the canonical schema automatically
3. Update `plugin.json` with version bump
4. Update root `marketplace.json` for both new plugins and version changes
5. **Validate against canonical schema** before committing
6. Reload VS Code or use "Plugins → Check for Updates"

> Agent `name` in frontmatter must be kebab-case and match `agents/<agent-name>.agent.md`.

## Before Creating New Assets

Ask the **asset-builder** agent:
```
"Use asset-builder to create a new skill for X"
"Use asset-builder to create a new agent for Y"
```

The asset-builder will:
1. Use an example to clarify new or ambiguous work; recommend reuse or no build when enough. Skip the interview for a precise edit.
2. Enforce canonical frontmatter schema
3. Place non-standard fields in body metadata
4. Validate visibility and skill-pinning rules
