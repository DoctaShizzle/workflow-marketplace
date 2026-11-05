# Asset Creation Standards

These are the conventions for creating **marketplace assets** that AGT-009 MarketplaceContributor follows when generating new artifacts. Every asset file goes through this standard to ensure consistency across plugins.

Supported artifact types: Agent Spec (`.agent.md`), Skill (`SKILL.md` / `SKL-*.md`). Add new sections below for each new type.

## Plugin Structure (required)

Before creating assets, understand the required plugin directory structure. Every plugin in `plugins/` MUST have:

```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
└── assets/              ← Packaged files, organized by type
    └── {subfolder}/{filename}
```

### Plugin Manifest (`plugin.json`)

Every plugin MUST have a `plugin.json` at its root. This is the ONLY file VS Code's agent plugin system reads for discovery. Without it, your plugins are invisible.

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
    "skills": [         // SKILL.md files that VS Code should load
      { "path": "assets/skills/SKL-001-Skill.md" }
    ],
    "workflows": [      // Workflow definitions
      { "path": "assets/workflows/WF-001-Skill.md" }
    ],
    "customAgents": [   // .agent.md agent specs
      { "name": "ChunkProcessor", "path": "assets/chunk-processor/AGT-001.agent.md" }
    ],
    "knowledgePacks": [ // Knowledge pack markdown files
      { "path": "assets/knowledge-packs/KP-001.md" }
    ]
  }
}
```

**Rules:**
- All `contributes` fields are arrays of paths to files within the plugin's `assets/` directory
- Include only components that actually exist — empty arrays if none
- Update this file whenever you add, remove, or change asset types
- After updating `plugin.json`, reload VS Code or run "Plugins → Check for Updates"

### Asset Types and Paths

| Artifact Type | File Pattern | Path |
|---------------|-------------|------|
| Agent Spec | `AGT-{descriptive-name}.agent.md` | Plugin's `assets/{folder}/` |
| Orchestrator Skill | `SKILL.md` | `plugins/{plugin}/assets/main-orchestrator/` |
| Reusable Skill Pack | `SKL-{descriptive-name}.md` | `plugins/{plugin}/assets/skills/` |
| Template | `TPL-{descriptive-name}` | Plugin's `templates/` directory |
| Checklist | `CHK-{descriptive-name}.md` | `plugins/plugin-safety-gates/assets/checklists/` |
| Knowledge Pack | `KP-{descriptive-name}.md` | Plugin's `assets/knowledge-packs/` |
| Workflow | `WF-NNN-{Name}.md` | Plugin's `assets/workflows/` |

> ⚠️ **Old conventions removed:** `catalog.json` and `PLUGIN.md` are no longer maintained. Each plugin manages its own assets in `plugin.json`. For internal tracking, maintain `catalog.json` separately but it is not required by VS Code.

## File Format: `.agent.md`

Every agent spec is a single Markdown file with YAML frontmatter followed by sections. The filename MUST follow: `AGT-{NNN}-{Name}.agent.md`.

### Frontmatter (required)

```yaml
---
id: AGT-NNN
name: HumanReadableName
type: agent
usage: direct | hybrid | orchestrated
created: YYYY-MM-DD
category: One of the categories listed below
description: "One-sentence summary of what this agent does."
status: draft | ready
dependencies:
  - AGT-NNN    # other agents it depends on
skills:
  - SKILL-NNN  # skills it auto-invokes
knowledgePacks:
  - KP-NNN     # knowledge packs it references
---
```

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

## Agent Categories

| Category | Purpose | Examples |
|----------|---------|----------|
| **Task Decomposition** | Split large work into manageable pieces | AGT-001 ChunkProcessor, AGT-005 DesignChunker |
| **Planning** | Create structured plans from requirements | AGT-002 PhasedPlanner, AGT-012 Planner |
| **Execution** | Perform actual work (code, review, etc.) | AGT-013 Implementer, AGT-014 Reviewer |
| **Safety** | Validation and guardrails | AGT-006 RefiningGate, CHK-010 |
| **Integration** | Connect to external systems | AGT-016 ProjectBoardAgent |
| **Harness** | Meta-agents for marketplace management | AGT-009 MarketplaceContributor |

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
> ⚠️ This agent is orchestrated only — it is invoked by AGT-XXX and should not be called directly.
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
id: AGT-NNN
name: AgentName
type: agent
usage: hybrid | direct | orchestrated
created: YYYY-MM-DD
category: Category
description: "What this agent does."
status: draft | ready
dependencies: []
skills: []
knowledgePacks: []
---

# AGT-NNN: Agent Name

## Trigger Conditions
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

## MarketplaceMaintainer Rules (AGT-009 only)

When AGT-009 creates or modifies any asset, it MUST update ALL of these files together — never just one:

| File | What to update | When |
|------|---------------|------|
| `catalog.json` | Plugin + asset entries | Every change |
| `README.md` | Install order table, status column, plugin descriptions, architecture diagram | Every structural change |
| `PLUGIN.md` (target plugin) | Asset inventory in JSON | Every change to that plugin's assets |

**CRITICAL:** A stale catalog or README breaks the marketplace discovery flow for future AGT-009 sessions. Always update all three atomically — check, create/modify, then verify.

## Dependencies Explained
- AGT-NNN: Invoked when ... is needed
- SKILL-NNN: Auto-detected for ...

---

# Skill Spec Format (SKILL-XXX / named skills)

When AGT-009 creates or updates a **skill**, it MUST follow this format. Out-of-the-box agents parse YAML frontmatter and `### Trigger Conditions` tables to discover and route to skills programmatically — no frontmatter means the skill is invisible to automation.

## Required Frontmatter (MUST be first in file)

> ⚠️ The `name` field must match the directory name exactly (kebab-case). There is no separate "human readable" name.

```yaml
---
id: SKILL-{descriptive-name}  # or SKL-NNN if numbered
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

When creating a new skill, AGT-009 MUST ask the user about these fields during intake if not provided:
1. **category** — which category does this skill belong to? (Constraints / Orchestration / Safety / Integration / Harness)
2. **usage** — should it be auto-detected (`hybrid`), manually invoked only (`direct`), or orchestrated only (`orchestrated`)?
3. **auto-detection triggers** — what conditions would cause an agent to invoke this skill? Without these, the skill cannot be auto-discovered.
4. **dependencies** — which other agents or skills does this skill depend on?

If the user provides none of these, AGT-009 MUST stop and ask before proceeding. Never guess these fields for a new skill.
