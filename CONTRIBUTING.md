# Contributing to the Workflow Marketplace

This guide defines how **AGT-009 MarketplaceContributor** creates, updates, and maintains marketplace assets. All plugins and their assets must follow these conventions.

## Plugin Conventions

### Plugin Structure (required)

Every plugin in `plugins/` MUST have:
```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
└── assets/              ← Packaged files, organized by type
    └── {subfolder}/{filename}
```

> ⚠️ **`plugin.json` is mandatory.** Without it, VS Code cannot discover or install your plugin. See the authoring reference at https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference for the complete schema.

### plugin.json Schema (required)

Every `plugin.json` MUST follow the **Agent Plugins 1.0** schema:
```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "plugin-name",       // kebab-case, no spaces or special chars
  "version": "0.1.0",
  "description": "What this plugin does in one sentence.",
  "homepage": "https://github.com/...",
  "repository": "https://github.com/...",
  "publisher": "workflow-marketplace",
  "extensions": {
    "com.github.copilot": {
      "agents": [
        { "name": "agent-name", "path": "assets/folder/AGT-XXX.agent.md" }
      ]
    }
  }
}
```

**Key rules:**
- **`$schema` is required** — without it VS Code won't recognize the plugin format
- Use kebab-case for `name` (lowercase, hyphens only)
- Agent files go under `extensions.com.github.copilot.agents` as arrays of `{name, path}`
- No `contributes`, `engines`, or `displayName` — those are VS Code extension fields, not agent plugin fields
- All paths are relative to the plugin root's `assets/` directory
- Include only components that actually exist — use empty arrays for unused component types

### Assets Inventory (non-mandatory)

For tracking purposes, you MAY include an assets inventory in the plugin's `README.md` as a table:
```markdown| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| AGT-001 ChunkProcessor | agent | `.agents/` | Orchestrated |
```

### Plugin Naming Convention

- Use kebab-case: `plugin-{functional-domain}`
- Must reflect what the plugin does, not its technology
- Example: `plugin-software-engineering` (not `plugin-agents`)

## Asset Conventions

### Agent Specs (`.agent.md`)

Every agent spec is a single Markdown file with YAML frontmatter followed by sections. The filename MUST follow: `AGT-{NNN}-{Name}.agent.md`.

#### Standard Frontmatter (VS Code supported)

```yaml
---
description: "Required. What this agent does and when to use it."    # For agent picker and discovery
name: "Agent Name"                                                     # Optional, defaults to filename
tools: [search, web, read]                                             # Optional: tool aliases or MCP references
model: "Claude Sonnet 4"                                               # Optional: model name or array for fallback
reasoning-effort: "high"                                               # Optional: low | medium | high | xhigh | max
argument-hint: "Describe the input..."                                 # Optional: hint for user invocation
user-invocable: true                                                   # Optional: show in agent picker (default: true)
disable-model-invocation: false                                        # Optional: prevent subagent use (default: false)
---
```

> ⚠️ Only `description` is required. All other fields are optional. Non-standard fields like `id`, `type`, `usage`, `category`, `created`, `status`, `dependencies`, and `knowledgePacks` are **not recognized** by VS Code — they are internal AGT-009 conventions stored in the Markdown body, not frontmatter.

#### Required Sections (after frontmatter)
- **Trigger Conditions** — when the agent activates
- **Behavior** — step-by-step what it does
- **Output** — what files/outputs it produces
- **Safety Constraints** — limits, guardrails, pre-checks
- **Dependencies** — which other assets (agents, skills, knowledge packs) it needs

### Skills (`SKILL.md`)

Every skill MUST live in its own folder named after the skill (kebab-case), with a `SKILL.md` file inside:

```text
assets/skills/<skill-name>/
└── SKILL.md
```

The `name` field in frontmatter MUST match the folder name exactly. There is no separate "human readable" name and no alternative file naming convention.

#### Required Frontmatter (SKILL.md)

The only fields VS Code recognizes in SKILL.md frontmatter are:

```yaml
---
name: skill-name        # Required. Must match folder name exactly (kebab-case)
description: "What and when to use. Max 1024 chars."
argument-hint: "Optional hint for slash invocation"
user-invocable: true    # Optional: show as / command (default: true)
disable-model-invocation: false  # Optional: prevent auto-loading (default: false)
---
```

> ⚠️ Only `name` is required. All others are optional. Non-standard fields like `id`, `type`, `usage`, `category`, `created`, `status`, `dependencies`, and `knowledgePacks` are **not recognized** by VS Code — they are internal AGT-009 conventions stored in the Markdown body, not frontmatter.

#### Required Sections (after frontmatter)

- **Title** — `# Skill: {Name}` matching the `name` field in frontmatter
- **Trigger Conditions** — explicit auto-trigger rules as a machine-parseable table
- **Behavior** — step-by-step what the skill does
- **Integration Points** — how it interacts with other agents/skills
- **Known Limitations** — when it should NOT activate

#### Naming Convention

| ❌ Deprecated | ✅ Correct |
|---|---|
| `SKL-001-Skill.md` | `assets/skills/my-skill/SKILL.md` |
| `SKILL-workflow-orchestrator` as filename | `assets/skills/workflow-orchestrator/SKILL.md` |

**All skills MUST use the `SKILL.md` convention inside a kebab-case folder.** Named `.md` files are deprecated and will be removed in a future version.

Plus:
- **Trigger Conditions** — explicit auto-trigger rules (not just "when relevant")
- **Behavior** — what the skill does
- **Integration Points** — how it interacts with other agents/skills
- **Known Limitations** — when it should NOT activate

### Knowledge Packs (`.md`)

Every knowledge pack MUST include:
```yaml
---
id: KP-NNN
name: PackName
type: knowledge-pack
scope: "What constraints/knowledge this contains"
referencedBy: ["AGT-NNN", "SKILL-NNN"]
---
```

Plus:
- **Context** — why this knowledge exists
- **Constraints** — specific limits, rules, or patterns
- **Usage Guidance** — when agents should reference it

### Templates (`.prompt.md`)

Every template MUST include:
```yaml
---
id: TPL-NNN
name: TemplateName
type: template
whenUsed: "When this template is referenced by an agent"
---
```

Plus the full template content with placeholders marked as `{{variable}}`.

### Checklists (`.md`)

Every checklist MUST include:
```yaml
---
id: CHK-NNN
name: ChecklistName
type: checklist
whenUsed: "When this is loaded by agents"
---
```

Plus:
- **Checklist Items** — each item with a clear yes/no pass/fail criterion
- **Failure Behavior** — what the agent does when a check fails
- **Context** — why this checklist exists

## Adding a New Plugin

When AGT-009 creates a new plugin:

1. Create the `plugins/plugin-{name}/` directory (kebab-case)
2. **Always create `README.md`** — strongly recommended, shown to users in the install dialog
3. Create `plugin.json` with the `$schema` field pointing to Agent Plugins 1.0 schema:
   - `"name"`: kebab-case plugin identifier (no spaces, no capitals)
   - `"version": "0.1.0"` — initial version
   - `"extensions.com.github.copilot.agents"`: array of `{name, path}` for each agent
4. Create placeholder directories in `assets/` for each asset type
5. **Update the root `marketplace.json`** to include the new plugin entry
6. Update `.vscode/settings.json` with the plugin's local path (for development)

> ⚠️ After creating a plugin, reload VS Code or use "Plugins → Check for Updates" to make it visible.

## Adding a New Asset

When AGT-009 creates a new asset:

1. Create the asset in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update that plugin's `plugin.json` manifest under `extensions.com.github.copilot.agents`
4. **Bump `plugin.json` version** — PATCH for asset additions (0.1.x → 0.1.y), MINOR for structural changes (0.x → y.0)
5. If the plugin is in your `.vscode/settings.json`, VS Code will detect it immediately on next use

> ⚠️ Agent `name` in `plugin.json` must be kebab-case and match the filename pattern.

## Asset Usage Types — When to Use Each

| Usage | When to use it | Example |
|-------|----------------|---------|
| **Direct** | The agent/tool you invoke by name. You decide when to use it. | AGT-009 (create new assets), AGT-010 (triage specific issues) |
| **Hybrid** | Auto-detected AND you can invoke directly. Flexible usage. | SKILL-workflow-orchestrator, AGT-002 (plan projects), AGT-013 (execute plans) |
| **Orchestrated** | Only used BY other agents — auto-detected, never invoked directly. | AGT-001 (chunking), AGT-006 (refining gate), CHK-010 (safety checks) |

## Plugin Lifecycle Status

| Status | Meaning |
|--------|---------|
| `draft` | Asset/plan exists but is not yet ready for installation. Will be updated as playbooks are executed. |
| `ready` | Fully defined, current, installable. Assets in this state can be copied to `.agents/` today. |

## Maintenance Procedures

### Updating a Plugin's Assets

1. Identify the plugin (check `README.md` for assets inventory)
2. Locate the source file in the repo (check `assets/` directory)
3. Copy/update the source into `assets/` with correct filename convention
4. Update `plugin.json` — add/remove entries under `extensions.com.github.copilot.agents`
5. **Bump `plugin.json` version** — PATCH for minor changes, MINOR for structural changes
6. **Update `README.md`'s assets inventory table**

### Adding a New Agent to an Existing Plugin

1. Create the agent file in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update `plugin.json` — add the entry under `extensions.com.github.copilot.agents` as `{ "name": "kebab-case-name", "path": "assets/folder/AGT-XXX.agent.md" }`
4. **Bump `plugin.json` version** — PATCH for asset additions, MINOR for structural changes

### Removing a Plugin or Asset

1. Check dependencies first — no other plugin should depend on what you're removing
2. Remove the asset file from `assets/`
3. Update `plugin.json` to remove the reference from `extensions.com.github.copilot.agents` array
4. **Bump `plugin.json` version** (MINOR for asset removals)
5. Note the deprecation date and reason
6. **Update `README.md`** — remove from assets inventory table, update status
7. Remove the plugin entry from `marketplace.json` at root
8. Update `.vscode/settings.json` to remove the plugin path (if no longer needed)

## Required Documentation Sync (AGT-009 mandates)

**CRITICAL:** Every time AGT-009 creates, updates, or removes a plugin or asset, it MUST update these files together — never just one:

| File | What to update | When |
|------|---------------|------|
| `plugin.json` | Update `extensions.com.github.copilot.agents` array **AND bump version** (required for VS Code update detection) | Every change |
| `README.md` | Assets inventory table, status column | Every structural change |
| `marketplace.json` | Add/remove plugin entry, **sync version** to match plugin's manifest | When adding/removing plugins or updating versions |
| `.vscode/settings.json` | Register/unregister local plugin path | For development workflows |

> ⚠️ **Version sync is mandatory.** Every plugin's `version` in its own `plugin.json` MUST match the version listed in `marketplace.json`. If they diverge, VS Code may fail to detect updates or install the wrong version. Always bump both at the same time.

**Never update just one — always update both together.** A stale or un-versioned `plugin.json` breaks the marketplace discovery flow for VS Code and AGT-009 sessions.

### Version Bumping

**Version bumps are required.** Without them, VS Code's plugin update system will not detect changes.

| Change Type | Version Bump |
|-------------|-------------|
| PATCH — Asset additions, minor docs | 0.1.0 → 0.1.1 |
| MINOR — New plugins, new asset types, structural changes | 0.1.0 → 0.2.0 |
| MAJOR — Breaking changes to install paths or conventions | 0.1.0 → 1.0.0 |
