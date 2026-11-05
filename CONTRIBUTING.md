# Contributing to the Workflow Marketplace

This guide defines how **AGT-009 MarketplaceContributor** creates, updates, and maintains marketplace assets. All plugins and their assets must follow these conventions.

## Plugin Conventions

### Plugin Structure (required)

Every plugin in `plugins/` MUST have:
```
plugins/plugin-{name}/
├── PLUGIN.md              ← JSON manifest of all packaged assets
├── README.md              ← Human-readable description, installation instructions
└── assets/                ← Packaged files, organized by type
    └── {subfolder}/{filename}
```

### PLUGIN.md Schema

Every `PLUGIN.md` MUST follow this schema:
```json
{
  "id": "plugin-{name}",
  "name": "Display Name",
  "category": "One of: Core, Engineering, Integration, Safety",
  "version": "0.1.0",
  "status": "ready | draft",
  "description": "What this plugin does in one sentence.",
  "dependencies": ["plugin-{name}"],
  "installOrder": 1,
  "assets": [
    {
      "id": "AGT-NNN or SKILL-NNN or KP-NNN",
      "type": "agent | skill | knowledge-pack | workflow | template | checklist | integration-spec",
      "name": "Agent/Skill Name",
      "packagePath": "assets/{subfolder}/{filename}",
      "sourcePath": "path/to/source/in/repo | null (if not yet created)",
      "usage": "direct | hybrid | orchestrated",
      "installTo": ".agents/ | .agents/skills/ | .agents/knowledge-packs/ etc.",
      "howUsed": "Short description of how this asset is invoked."
    }
  ]
}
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
2. Create `PLUGIN.md` with all asset inventory (even if assets don't exist yet)
3. Create placeholder directories in `assets/` for each asset type
4. Create `README.md` describing what the plugin does and how to install it
5. Update `catalog.json` with the new plugin entry
6. Add the plugin to `README.md`'s "Available Plugins" section

## Adding a New Asset

When AGT-009 creates a new asset:

1. Create the asset in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update that plugin's `PLUGIN.md` manifest with the new asset entry
4. Update `catalog.json`
5. If the asset is ready for installation, set its sourcePath from `null` to the correct path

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

1. Identify the plugin (check `PLUGIN.md` for asset inventory)
2. Locate the source file in the repo (check `sourcePath` in `PLUGIN.md`)
3. Copy/update the source into `assets/` with correct filename convention
4. Update `PLUGIN.md` if asset metadata changed
5. **Update `catalog.json`**
6. **Update `README.md`'s "Available Plugins" section** — add new plugin to install order table, or update status column

### Adding a New Asset

When AGT-009 creates a new asset:

1. Create the asset in the correct plugin's `assets/` directory
2. Format according to the conventions above (frontmatter, sections)
3. Update that plugin's `PLUGIN.md` manifest with the new asset entry
4. **Update `catalog.json`** with the new asset entry
5. If the asset is ready for installation, set its sourcePath from `null` to the correct path
6. **Update `README.md`'s status table** if a plugin's readiness changed

### Removing a Plugin or Asset

1. Check dependencies first — no other plugin should depend on what you're removing
2. Comment out the entry in `PLUGIN.md` and `catalog.json` (do NOT delete)
3. Add a `deprecated: true` field to both manifests
4. Note the deprecation date and reason
5. **Update `README.md`** — remove from install order table, update status

## Required Documentation Sync (AGT-009 mandates)

**CRITICAL:** Every time AGT-009 creates, updates, or removes a plugin or asset, it MUST keep these three files in sync:

| File | What to update | When |
|------|---------------|------|
| `catalog.json` | Plugin entry + all asset entries (add/remove/modify) | Every change |
| `README.md` | Install order table, status column, plugin descriptions, architecture diagram | Every structural change |
| `PLUGIN.md` (per plugin) | Asset inventory list in JSON format | Every change to that plugin's assets |

**Never update just one — always update all three together.** This is not optional. A stale catalog or README breaks the marketplace discovery flow for other AGT-009 sessions and users.

### Version Bumping

- **PATCH** (0.1.0 → 0.1.1): Asset additions, documentation updates
- **MINOR** (0.1.0 → 0.2.0): New plugins, new asset types, structural changes
- **MAJOR** (0.1.0 → 1.0.0): Breaking changes to install paths or conventions
