# Asset Creation Standards

These are the conventions for creating **marketplace assets** that marketplace-contributor follows when generating new artifacts. Every asset file goes through this standard to ensure consistency across plugins.

Supported artifact types: **Agent Spec** (`.agent.md`), **Skill** (`SKILL.md`). Skills may bundle reference files (prompts, checklists, templates, knowledge packs) inside a `references/` subdirectory. Reference files have no standalone lifecycle — they only exist as artifacts attached to a skill.

> ⚠️ Only agents and skills are native plugin components registered in `plugin.json`. Checklists, prompts/templates, workflows, and knowledge packs are reference files bundled within a skill's `references/` folder.

## Plugin Structure (required)

Before creating assets, understand the required plugin directory structure. Every plugin in `plugins/` MUST have this flat layout:

```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
├── agents/              ← Agent spec files (*.agent.md) in kebab-case
│   └── {functional-name}.agent.md
├── skills/              ← SKILL.md in kebab-case subfolders
│   └── <skill-name>/
│       ├── SKILL.md     ← Skill definition (registered in plugin.json)
│       └── references/  ← Reference files only (no standalone lifecycle)
│           ├── CHK-010.md      ← checklist
│           ├── prompt.md         ← template/custom prompt
│           ├── KP-001.md         ← knowledge pack
│           └── ...               ← other reference files
```

> ⚠️ **Only agents and skills are native plugin components.** Everything else (checklists, prompts/templates, knowledge packs, workflows) is a reference file bundled inside a skill's `references/` folder. They only exist as artifacts attached to a skill — not independently.

### Plugin Manifest (`plugin.json`)

Every plugin MUST have a `plugin.json` at its root. This is the ONLY file VS Code's agent plugin system reads for discovery. Without it, your plugins are invisible.

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "plugin-name",       // kebab-case identifier
  "version": "0.1.0",
  "description": "What this plugin does in one sentence.",
  "homepage": "https://github.com/...",
  "repository": "https://github.com/...",
  "publisher": "workflow-marketplace",
  "extensions": {
    "com.github.copilot": {
      "agents": [
        { "name": "chunk-processor", "path": "agents/chunk-processor.agent.md" },
        { "name": "phased-planner", "path": "agents/phased-planner.agent.md" }
      ],
      "skills": [
        { "name": "skill-name", "path": "skills/skill-folder/SKILL.md" }
      ]
    }
  }
}
```

**Key rules:**
- **`$schema` is required** — without it VS Code won't recognize the plugin format as Agent Plugins 1.0
- Use kebab-case for `name` (lowercase, hyphens only) — no underscores or capital letters
- **Only two native components exist**: agents and skills — both must be registered here to be discoverable
- Agent files go under `extensions.com.github.copilot.agents` as arrays of `{name, path}` objects
- Skill entries go under `extensions.com.github.copilot.skills` as arrays of `{name, path}` objects
- **Remove** `id`, `displayName`, `category`, `engines.vscode`, and `contributes` — these are VS Code extension fields that agent plugins do NOT use
- All paths are relative to the plugin root (e.g., `agents/chunk-processor.agent.md`, NOT `assets/...`)
- Include only components that actually exist — use empty arrays for unused component types (`agents: []`)
- **Always bump version on every change.** Without version bumps, VS Code's update system won't detect changes:
  - PATCH (0.1.0 → 0.1.1): Asset additions, minor docs
  - MINOR (0.1.0 → 0.2.0): New plugins, new asset types, structural changes
  - MAJOR (0.1.0 → 1.0.0): Breaking changes to install paths or conventions
- After updating `plugin.json`, reload VS Code or run "Plugins → Check for Updates"

> ⚠️ **Version bumps are required, not optional.** This is the mechanism VS Code uses to know a plugin changed. Omitting it = silent failure.

### Asset Types and Paths

**Native components** (registered in `plugin.json`):

| Artifact Type | File Pattern | Path |
|---------------|-------------|------|
| Agent Spec | `{functional-name}.agent.md` (kebab-case) | Plugin's `agents/` |
| Skill | `SKILL.md` | `skills/<skill-name>/SKILL.md` |

**Reference files** (bundled inside skill's `references/`, not independently registered):

| Artifact Type | File Pattern | Path |
|---------------|-------------|------|
| Checklist | `CHK-{descriptive-name}.md` | `skills/<skill-name>/references/` |
| Template / Prompt | `{name} prompt.md` or `TPL-{descriptive-name}` | `skills/<skill-name>/references/` |
| Knowledge Pack | `KP-{descriptive-name}.md` | `skills/<skill-name>/references/` |
| Workflow Spec | `{name}.md` or `WF-{descriptive-name}` | `skills/<skill-name>/references/` |

## Marketplace Discovery (required for browsing)

Every marketplace repository MUST have a `marketplace.json` at its root. Without it, VS Code cannot discover plugins from this source. Place it at the repo root:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/marketplace.schema.json",
  "name": "workflow-marketplace",
  "publisher": "workflow-marketplace",
  "repository": "https://github.com/stijn/workflow-marketplace",
  "metadata": {
    "description": "Agent plugin marketplace for bounded design-to-code workflows.",
    "author": "Stijn Taelman",
    "version": "0.1.0",
    "pluginRoot": "plugins"
  },
  "plugins": [
    {
      "name": "local-llm-core",
      "version": "0.1.0",
      "source": "./plugins/plugin-local-llm-core",
      "readme": "README.md"
    }
  ]
}
```

**Rules:**
- `$schema` is required — points to the marketplace schema
- **Top-level metadata** (not flat fields): `name`, `publisher`, `repository` go at top level; `description`, `version`, `author`, and `pluginRoot` go inside a `metadata` object
- Each plugin entry uses **`source`** (not `path`) — the relative path to the plugin folder, prefixed with `./`
- Each plugin entry uses a **simple name only** (kebab-case, no `@publisher` suffix) — the qualified `<name>@<publisher>` identity is derived automatically from the marketplace context when installed
- Each plugin entry maps to a folder under `pluginRoot` (default: `plugins/`)
- **`readme` is required on every plugin entry** — tells VS Code which README to show when browsing or viewing the plugin's details. Use `"README.md"` to point to the plugin root's README file. Without it, VS Code cannot find or display the plugin's README.
- **Update version in both the plugin's `plugin.json` AND here** when it changes
- Add new plugin entries to `plugins[]` array

## File Format: `.agent.md`

Every agent spec is a single Markdown file with YAML frontmatter followed by sections. The filename MUST follow kebab-case convention: `{functional-name}.agent.md` (e.g., `chunk-processor.agent.md`).

**Required frontmatter** — these fields are mandatory for VS Code discovery:

```yaml
---
description: "Required. What this agent does and when to use it."    # For picker and discovery
usage: hybrid | direct | orchestrated                                # Required: how the agent is invoked
status: draft | ready                                                # Required: readiness state
created: YYYY-MM-DD                                                  # Required: creation date
name: "Agent Name"                                                   # Optional, defaults to filename
tools: [search, web, read]                                           # Optional: tool aliases or MCP references
model: "Claude Sonnet 4"                                             # Optional: model name or array for fallback
reasoning-effort: "high"                                             # Optional: low | medium | high | xhigh | max
argument-hint: "Describe the input..."                               # Optional: hint for user invocation
user-invocable: true                                                 # Optional: show in agent picker (default: true)
disable-model-invocation: false                                      # Optional: prevent subagent use (default: false)
---
```

> ⚠️ **`description`, `usage`, `status`, and `created` are all required** — without them, the agent is invisible or ambiguous in the VS Code picker. All other fields above are optional.

#### Internal Fields (store in Markdown body only)

| Field | Purpose | Where to store |
|---|---|---|
| `category: Task Decomposition\|Planning\|etc.` | Agent category | Markdown body metadata table |
| `dependencies: [...]` | Other agents this agent depends on | Markdown body "Dependencies" section |
| `skills: [...]` | Skills this agent auto-invokes | Markdown body "Dependencies" section |
| `knowledgePacks: [...]` | Knowledge packs required | Markdown body "Dependencies" section |

**All non-standard fields must be stored in the Markdown body** (tables, headings, or sections). They are **not** part of the YAML frontmatter because VS Code ignores them there.

### Required Sections (in order)

After the frontmatter, every agent spec MUST include these sections:

#### 1. Trigger Conditions
> When does this agent activate? Include both explicit triggers ("triage this issue") and auto-detection rules (multi-step task, design decision needed).

#### 2. Behavior
> Step-by-step what the agent does when activated. Each step should be numbered and describe:
- Input received from previous step or user
- What the agent computes/decides/produces
- Output passed to next step or returned to user

#### 3. Output Format
> Exactly what files/documents this agent produces. Include:
- File paths (relative to workspace)
- File formats (.md, .prompt.md, etc.)
- Required sections within each file
- Any template references

#### 4. Safety Constraints
> Limits and guardrails for this agent:
- Maximum scope (files, lines, steps)
- What it MUST NOT do (no deletions, no production writes, etc.)
- Pre-checks it must run before acting
- Chunking thresholds

#### 5. Dual Mode Behavior (if applicable)
If the agent has different behavior in manual vs auto mode:

```markdown
### Manual Mode
Steps for manual interaction...

### Auto Mode
Steps for autonomous operation...
```

## When Usage = Direct

Use `direct` when the agent is intentionally designed for explicit invocation. Examples:
- You type its name/command to use it
- It's a meta-agent or tool (like MarketplaceContributor)
- It processes specific external input (like triaging a GitHub issue)

## When Usage = Hybrid

Use `hybrid` when the agent should be auto-detected AND invokable by name. This is the most common category. Include BOTH:
- Clear auto-detection triggers in "Trigger Conditions"
- A named invocation method in "How to Invoke"

## When Usage = Orchestrated

Use `orchestrated` when the agent is ONLY used by other agents, never directly. It MUST be referenced by its parent agent(s) in the `dependencies` or `skills` frontmatter fields. Include a note:
```markdown
> ⚠️ This agent is orchestrated only — it is invoked by another agent and should not be called directly.
```

## Agent-to-Agent Communication Protocol

When agents call other agents, they follow this contract:

1. **Input format:** JSON or structured markdown with defined fields
2. **Output format:** File written to workspace (never in-memory only)
3. **Error handling:** If a dependency agent fails, the caller MUST log and stop (no silent fallback)
4. **Scope limits:** Each agent enforces its own bounds — never delegate scope expansion

## Example: Complete Agent Spec Template

```markdown
---
description: "One-line purpose visible in agent picker."
usage: hybrid | direct | orchestrated
status: draft | ready
created: YYYY-MM-DD
---

# {Functional Name}

## Metadata

| Field | Value |
|-------|-------|
| Category | Task Decomposition\|Planning\|etc. |
| Status | draft | ready |

## Purpose
What this agent does and when to use it.
- Explicit: "..."
- Auto-detect: when ... is needed or ... condition matches

## Behavior
1. Receive input from ...
2. Analyze ...
3. Produce output by ...

## Output Format
- `path/to/output.md`: Contains sections A, B, C
- Returns status to caller

## Safety Constraints
- Maximum N files
- No deletions without review
- Must run CHK-NNN before execution (if orchestrated)

### Manual Mode
[manual-specific behavior]

### Auto Mode
[auto-specific behavior]

## Dependencies Explained
- <agent-name>: Invoked when ... is needed
- <skill-name>: Auto-detected for ...

---

# Skill Spec Format (SKILL-XXX / named skills)

When marketplace-contributor creates or updates a **skill**, it MUST follow this format. Out-of-the-box agents parse YAML frontmatter and `### Trigger Conditions` tables to discover and route to skills programmatically — no frontmatter means the skill is invisible to automation.

## Required Frontmatter (MUST be first in file)

> ⚠️ The `name` field must match the directory name exactly (kebab-case). There is no separate "human readable" name.

```yaml
---
id: SKILL-{descriptive-name}
name: matching-folder-name  # kebab-case, MUST match directory name
type: skill
usage: direct | hybrid | orchestrated
category: Constraints | Orchestration | Safety | Integration | Harness
created: YYYY-MM-DD
status: draft | ready
description: "One-sentence summary of what this skill does."
dependencies: []  # other agents or skills this skill references
knowledgePacks: []  # knowledge packs this skill requires
---
```

## Required Sections (in order, after frontmatter)

### 1. Title
`# Skill: {Name}` — matches the `name` field in frontmatter

### 2. Trigger Conditions (machine-parseable)

```markdown
### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| ...       | ...      |
```

- **Auto-detection rules:** Table of `Condition → Behavior` pairs that agents parse programmatically
- **Keywords line:** `**Keywords:** \`keyword1\`, \`keyword2\`, ...` for fuzzy matching by agents

If a skill has no trigger conditions (manual activation only), set `status: reference` in frontmatter and add:
```markdown
> ⚠️ Manual activation only — this skill is referenced by other skills/agents but not auto-detected.
```

### 3. Core Content
Purpose, workflow/methods, patterns — freeform Markdown with consistent heading structure (## for top-level sections, ### for subsections).

## Intake: Asking About Missing Fields

When creating a new skill, marketplace-contributor MUST ask the user about these fields during intake if not provided:
1. **category** — which category does this skill belong to? (Constraints / Orchestration / Safety / Integration / Harness)
2. **usage** — should it be auto-detected (`hybrid`), manually invoked only (`direct`), or orchestrated only (`orchestrated`)?
3. **auto-detection triggers** — what conditions would cause an agent to invoke this skill? Without these, the skill cannot be auto-discovered.
4. **dependencies** — which other agents or skills does this skill depend on?

If the user provides none of these, marketplace-contributor MUST stop and ask before proceeding. Never guess these fields for a new skill.
