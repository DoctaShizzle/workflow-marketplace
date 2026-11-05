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

Every `plugin.json` MUST follow this schema:
```json
{
  "id": "plugin-{name}",
  "name": "Display Name",
  "version": "0.1.0",
  "displayName": "Display Name",
  "description": "What this plugin does in one sentence.",
  "category": "Agent Plugins",
  "publisher": "workflow-marketplace",
  "engines": {
    "vscode": "^1.97.0"
  },
  "contributes": {
    "skills": [...],        // SKILL.md files
    "workflows": [...],     // Workflow definitions
    "customAgents": [...],  // .agent.md agent specs
    "knowledgePacks": [...] // Knowledge pack markdown files
  }
}
```

All `contributes` fields are arrays of paths to files within the plugin's `assets/` directory. Include only the components that actually exist.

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

Every agent spec MUST include these frontmatter fields:
```yaml
---
id: AGT-NNN
name: AgentName
type: agent
usage: direct | hybrid | orchestrated
created: YYYY-MM-DD
category: Task Decomposition | Planning | Execution | Safety | etc.
description: "What this agent does in 1-2 sentences."
---
```

Plus these sections after frontmatter:
- **Trigger Conditions** — when the agent activates
- **Behavior** — step-by-step what it does
- **Output** — what files/outputs it produces
- **Safety Constraints** — limits, guardrails, pre-checks
- **Dependencies** — which other assets (agents, skills, knowledge packs) it needs

### Skills (`SKILL.md`)

Every skill spec MUST include:
```yaml
---
id: SKILL-{NNN} or SKILL-{name}
name: SkillName
type: skill
autoTriggers: "description of when this loads automatically"
usage: hybrid | orchestrated
---
```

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

1. Create the `plugins/plugin-{name}/` directory
2. **Always create `README.md`** — strongly recommended, shown to users in the install dialog
3. Create `plugin.json` with contributes arrays for all packaged components (initial version 0.1.0)
4. Create placeholder directories in `assets/` for each asset type

> ⚠️ After creating a plugin, reload VS Code or use "Plugins → Check for Updates" to make it visible.

## Adding a New Asset

When AGT-009 creates a new asset:

1. Create the asset in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update that plugin's `plugin.json` manifest with the new file path in the correct `contributes` array
4. **Bump `plugin.json` version** — PATCH for asset additions (0.1.x → 0.1.y), MINOR for structural changes (0.x → y.0)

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
4. Update `plugin.json` if the type of component changed (e.g., skill → agent)
5. **Bump `plugin.json` version** — PATCH for minor changes, MINOR for structural changes
6. **Update `README.md`'s assets inventory table**

### Adding a New Asset

When AGT-009 creates a new asset:

1. Create the asset in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update `plugin.json` to include the new file path in the correct `contributes` array
4. **Bump `plugin.json` version** — PATCH for asset additions, MINOR for structural changes
5. If the asset is ready for installation, set its sourcePath from `null` to the correct path
6. **Update `README.md`'s assets inventory table** if a plugin's readiness changed

### Removing a Plugin or Asset

1. Check dependencies first — no other plugin should depend on what you're removing
2. Remove the asset file from `assets/`
3. Update `plugin.json` to remove the reference from `contributes` arrays
4. **Bump `plugin.json` version** (MINOR for asset removals)
5. Note the deprecation date and reason
6. **Update `README.md`** — remove from assets inventory table, update status

## Required Documentation Sync (AGT-009 mandates)

**CRITICAL:** Every time AGT-009 creates, updates, or removes a plugin or asset, it MUST update these files together — never just one:

| File | What to update | When |
|------|---------------|------|
| `plugin.json` | Add/remove file paths in `contributes` arrays **AND bump version** (required for VS Code update detection) | Every change |
| `README.md` | Assets inventory table, status column | Every structural change |

**Never update just one — always update both together.** A stale or un-versioned `plugin.json` breaks the marketplace discovery flow for VS Code and AGT-009 sessions.

### Version Bumping

**Version bumps are required.** Without them, VS Code's plugin update system will not detect changes.

| Change Type | Version Bump |
|-------------|-------------|
| PATCH — Asset additions, minor docs | 0.1.0 → 0.1.1 |
| MINOR — New plugins, new asset types, structural changes | 0.1.0 → 0.2.0 |
| MAJOR — Breaking changes to install paths or conventions | 0.1.0 → 1.0.0 |
