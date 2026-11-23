# Asset Creation Standards

These are the conventions for creating **marketplace assets** that asset-builder follows when generating new artifacts. Every asset file goes through this standard to ensure consistency across plugins.

This marketplace supports **agents, skills, and MCP servers** as first-class assets. Agent Plugins 1.0 standardizes two portable components (skills and MCP servers); custom agents are a Copilot client extension. Checklists, templates, workflows, and knowledge packs remain references bundled with a skill.

---

## Architecture Strategy: Skill-First with Thin-Layer Agents

**asset-builder MUST follow this architecture when creating or recommending assets.** This strategy ensures consistency across the marketplace and enables both local and cloud modes to work effectively.

### Three-Layer Model

| Layer | Purpose | Visibility | When to Use |
|-------|---------|------------|-------------|
| **Skills** | Core logic/knowledge — self-contained, environment-agnostic, auto-detected | Auto-detected in both local and cloud modes | **PREFERRED**: Always create a skill for core knowledge, reusable patterns, constraints, and algorithms |
| **Thin-Layer Agents** | Workflow guides — orchestrate skills for specific workflows | Visible in VS Code dropdown (`user-invocable: true`) | Only when a workflow needs explicit user-facing guidance (e.g., GitHub-integrated pipelines) |
| **Local Subagents** | Hidden procedure wrappers — pin skills for local LLMs | Hidden from VS Code dropdown (`user-invocable: false`, `usage: orchestrated`) | Only for local mode when local LLMs cannot auto-detect skills reliably; MUST pin skills via `skills: [...]` |

### Core Principles

**MCP = tools beneath skills**, not a fourth workflow layer. A server supplies operations or data; its consuming skill decides which capability is appropriate, when to request approval, and what to do if unavailable. Agents orchestrate that skill rather than implementing transport or authentication.

1. **Skill = Knowledge** (PRIMARY RULE)
   - Skills contain all core logic, patterns, and knowledge
   - Skills are self-contained and work identically in both local and cloud modes
   - A skill is just instructions the model reads — it auto-detects based on trigger conditions
   - **No cloud/local variants** — skills are environment-agnostic
   - Skills should have machine-parseable `### Trigger Conditions` tables for auto-detection

2. **Thin-Layer Agent = Workflow Guide**
   - Only create a thin-layer agent when a workflow needs explicit orchestration
   - Thin-layer agents **contain NO core logic** — they route to skills
   - Use `usage: direct` or `hybrid` for thin-layer agents
   - Examples: `github-integration-agent`, `asset-builder`

3. **Local Subagent = Hidden Skill Pinner**
   - Local subagents exist ONLY for local LLMs that cannot auto-detect skills reliably
   - They are **procedure wrappers** that explicitly pin one or more skills
   - MUST use `usage: orchestrated` + `user-invocable: false` (hidden from dropdown)
   - MUST list pinned skills in body `## Dependencies` section (`skills: [...]`)
   - MUST NOT contain core logic — all knowledge stays in the pinned skills
   - In cloud mode, these agents are NOT installed; the skills auto-detect on their own
   - Examples: `chunk-processor` (pins `chunking-strategy`), `phased-planner` (pins `phased-planning`)

---

## Description Format Standards (enforced by asset-builder)

**Every visible agent and skill MUST have a description that clearly communicates its usability.**

### For Agents

The `description` field in frontmatter MUST follow these patterns based on the `usage` type:

#### Usage: direct
```yaml
description: "Direct-use agent: <purpose>. Invoke directly for <use case>."
```
Example: `"Direct-use agent: The harness for growing the Workflow Marketplace. Invoke directly to add marketplace artifacts."`

#### Usage: hybrid
```yaml
description: "Thin-layer agent that <purpose>. Can be invoked directly or orchestrated by <agent-names>."
```
Example: `"Thin-layer agent that creates solution designs and ADRs. Can be invoked directly or orchestrated by issue-triage."`

#### Usage: orchestrated
```yaml
description: "Hidden subagent — <purpose>. Orchestrated only by <agent-names>. Do not invoke directly."
```
Example: `"Hidden subagent — splits large tasks into bounded chunks. Orchestrated only by chunk-processor and design-chunker. Do not invoke directly."`

### For Skills

The `description` field in frontmatter MUST follow these patterns based on the `usage` type (from body metadata):

#### Usage: direct or hybrid
```yaml
description: "Core logic skill: <purpose>. Can be loaded directly for <use case>, or orchestrated by agents like <agent-names>."
```
Example: `"Core logic skill: Define clear boundaries for what an LLM can reliably work on. Can be loaded directly for context management, or used by agents that need scope enforcement."`

#### Usage: reference
```yaml
description: "Reference skill: <purpose>. Load this directly as <knowledge type>."
```
Example: `"Reference skill: Fundamental LLM constraints that apply across all modes. Load this directly as foundational knowledge."`

#### Usage: orchestrated
```yaml
description: "Integration/Orchestration skill: <purpose>. Primarily orchestrated by <agent-names>, but can be loaded directly for <use case> if needed."
```
Example: `"Integration skill: GitHub abstraction layer with provider interfaces. Primarily orchestrated by github-integration-agent, but can be loaded directly for GitHub operations with proper authentication."`

### Validation Rules (enforced by asset-builder)

1. **agent-builder MUST validate** that all visible agents (those with `user-invocable: true` or without it defaulting to true) have descriptions matching their usage type
2. **agent-builder MUST validate** that all skills have descriptions matching their usage type (from body metadata)
3. **agent-builder MUST refuse** to create or update an asset with a non-compliant description
4. **asset-builder MUST prompt** the user with the correct format if a description doesn't match the required pattern

### Decision Tree: What Asset Type Should I Create?

```
Does a skill need an external operation/data source that existing tools cannot supply?
├── YES → Package an MCP SERVER and document it in the consuming skill
└── NO → Continue below

Is this core logic/knowledge that can be reused?
├── YES → Create a SKILL
│   ├── Can it be auto-detected? → Add Trigger Conditions table
│   └── Needs to be invoked manually? → Use usage: direct in body metadata
│
└── NO → Is this a workflow that needs user-facing guidance?
    ├── YES → Create a THIN-LAYER AGENT (usage: direct or hybrid, user-invocable: true)
    │       └── Routes to existing skills (does NOT contain core logic)
    │
    └── NO → Is this a procedure for local LLM context management?
        ├── YES → Create a LOCAL SUBAGENT (usage: orchestrated, user-invocable: false)
        │       └── MUST pin skills via skills: [...] in Dependencies
        │
        └── NO → Don't create an asset (use existing skills/agents)
```

### Mode-Specific Behavior

| Mode | Plugins | Skills | Thin-Layer Agents | Local Subagents |
|------|---------|--------|-------------------|-----------------|
| **Cloud** | plugin-core, plugin-safety-gates | All skills auto-detected | Optional (github-integration-agent, etc.) | NOT installed |
| **Local** | plugin-core + plugin-local + plugin-safety-gates | All skills installed | Optional (same as cloud) | Installed (pin skills for local model) + local-orchestrator |

### asset-builder Recommendation Engine

When a user requests to create an asset, asset-builder MUST:

1. **Start with the skill** — reuse or create a skill for the knowledge; if it lacks an external capability, add an MCP server underneath it.
2. **If not a skill, determine if it's a workflow guide** — ask: "Does this orchestrate existing skills for a specific workflow that needs user guidance?"
3. **If not a workflow guide, determine if it's a local subagent** — ask: "Is this needed only for local LLMs to pin existing skills?"
4. **If none of the above, refuse or suggest using existing assets**

**For local subagents specifically:**
- asset-builder MUST ask: "Which skills does this subagent pin?"
- asset-builder MUST validate that the pinned skills exist
- asset-builder MUST refuse to create a subagent without skill references unless explicitly confirmed

### Examples by Category

| Request | Asset Type | Rationale |
|---------|------------|-----------|
| "Give GitHub workflows access to repository data" | MCP server used by `github-integration` | The server supplies operations; the skill selects the provider |
| "Create chunking logic" | Skill: `chunking-strategy` | Core knowledge, reusable |
| "Create safe editing patterns" | Skill: `diff-based-edit` | Core knowledge, reusable |
| "Create checkpoint management" | Skill: `checkpoint-pattern` | Core knowledge, reusable |
| "Create design validation" | Skill: `design-readiness-gate` | Core knowledge, reusable |
| "Create GitHub workflow guide" | Agent: `github-integration-agent` (thin-layer) | Workflow orchestration, user-facing |
| "Create code implementation" | Agent: `code-implementer` (hidden subagent) | Local procedure, pins `diff-based-edit`, `phased-planning` |
| "Create PR review" | Agent: `pr-reviewer` (hidden subagent) | Local procedure, pins `design-readiness-gate`, `consistency-check` |
| "Create chunk processing" | Agent: `chunk-processor` (hidden subagent) | Local procedure, pins `chunking-strategy` |

### When NOT to Create a New Asset

- The functionality already exists in an existing skill or agent
- The request is for a one-off procedure that doesn't need persistence
- The knowledge can be added to an existing skill's `references/` folder
- The workflow can be handled by the default agent + auto-detected skills

### Cloud vs Local Asset Installation

**Cloud Mode Installation:**
- Install `plugin-core` (all skills + thin-layer agents)
- Install `plugin-safety-gates` (optional safety layer)
- Install `plugin-github-integration` for GitHub tools on a host that supports Streamable HTTP and client-managed authentication
- NO local subagents
- NO local-orchestrator skill

**Local Mode Installation:**
- Install `plugin-core` (all skills + thin-layer agents)
- Install `plugin-local` (local-orchestrator skill + hidden subagents)
- Install `plugin-safety-gates` (optional safety layer)
- All skills auto-detected
- Local subagents (hidden, pin skills)
- local-orchestrator skill orchestrates local workflows

---

## Plugin Structure (required)

Use the [published Agent Plugins 1.0.0 specification](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) and [VS Code authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference). Include only components the plugin supplies:

```text
plugins/plugin-{name}/
├── plugin.json          ← REQUIRED by VS Code for discovery
├── README.md            ← Human-readable description, installation instructions
├── mcp.json             ← Optional portable server definitions
├── com.github.copilot/agents/  ← Optional Copilot agent specs
│   └── {functional-name}.agent.md
├── skills/              ← SKILL.md in kebab-case subfolders
│   └── <skill-name>/
│       ├── SKILL.md     ← Auto-discovered portable skill
│       └── references/  ← Reference files only (no standalone lifecycle)
│           ├── CHK-010.md      ← checklist
│           ├── prompt.md         ← template/custom prompt
│           ├── KP-001.md         ← knowledge pack
│           └── ...               ← other reference files
```

### Plugin Manifest (`plugin.json`)

Every plugin MUST have a root `plugin.json` declaring the exact 1.0.0 schema. Discovery is by convention, not by a registry of paths inside the manifest.

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "plugin-name",
  "version": "0.1.0",
  "description": "What this plugin does in one sentence.",
  "repository": "https://github.com/DoctaShizzle/workflow-marketplace"
}
```

**Key rules:**
- Use kebab-case for `name` (lowercase, hyphens only) — no underscores or capital letters
- The `name` value MUST be unique across all plugins in the marketplace — no two plugins can share the same name
- Do not emit legacy `publisher`, `agents`, `skills`, or `mcpServers` fields, even empty. Other client-specific manifest data belongs under `extensions` in the client's namespace.
- **Always bump version on every change.** Without version bumps, VS Code's update system won't detect changes:
  - PATCH (0.1.0 → 0.1.1): Asset additions, minor docs
  - MINOR (0.1.0 → 0.2.0): New plugins, new asset types, structural changes
  - MAJOR (0.1.0 → 1.0.0): Breaking changes to install paths or conventions
- After updating `plugin.json`, reload VS Code or run "Plugins → Check for Updates"

> ⚠️ **Version bumps are required, not optional.** This is the mechanism VS Code uses to know a plugin changed. Omitting it = silent failure.

### Asset Types and Paths

**Marketplace components** (paths relative to the owning plugin):

| Artifact Type | File Pattern | Path |
|---------------|-------------|------|
| Agent Spec (Copilot) | `{functional-name}.agent.md` (kebab-case) | `com.github.copilot/agents/` |
| Skill | `SKILL.md` | `skills/<skill-name>/SKILL.md` |
| MCP server | Named entry under `mcpServers` | `mcp.json` |

**Reference files** (bundled inside skill's `references/`, not independently registered):

| Artifact Type | File Pattern | Path |
|---------------|-------------|------|
| Checklist | `CHK-{descriptive-name}.md` | `skills/<skill-name>/references/` |
| Template / Prompt | `{name} prompt.md` or `TPL-{descriptive-name}` | `skills/<skill-name>/references/` |
| Knowledge Pack | `KP-{descriptive-name}.md` | `skills/<skill-name>/references/` |
| Workflow Spec | `{name}.md` or `WF-{descriptive-name}` | `skills/<skill-name>/references/` |

### MCP servers

Use the [portable MCP format](https://agent-plugins.org/plugin-authors/mcp-servers), not VS Code workspace `servers`/`inputs` or legacy `.mcp.json`. The root `mcp.json` contains **only** `$schema` (`https://agent-plugins.org/schemas/1.0.0/mcp.schema.json`) and `mcpServers`. See the [GitHub plugin](../plugin-github-integration/mcp.json) for a complete example.

| Transport | Required configuration | Local / cloud prerequisites |
|-----------|------------------------|-----------------------------|
| `streamable-http` | `type`, `url`; optional literal `headers` | Client supports this transport, can reach the endpoint and manage auth. Non-loopback requires HTTPS. |
| `stdio` | `type`, `command`; optional `args`, `env`, `cwd` | The host running the server (not necessarily the user's PC) must permit processes and have the executable/runtime. |
| `sse` | `type`, `url`; optional literal `headers` | Legacy HTTP+SSE; use only for an existing endpoint with confirmed host support. |

- `command` is one executable, bare or plugin-relative (`./…`), never a shell command line. Use separate `args`. `${PLUGIN_ROOT}` and `${PLUGIN_DATA}` expand only in args, env values and cwd. Keep packaged paths inside the plugin; use the client-managed data directory for persistent state.
- Remote URLs must be absolute with no userinfo or fragment. No credentials in URLs, checked-in environment values or headers; there is no portable secret interpolation or OAuth configuration field in 1.0. Use the host's authentication flow.
- Choose a stable, marketplace-unique server ID and identify its consuming skill. In the skill's body metadata and each consuming agent's **Dependencies**, use `mcp: [server-id]` (body text, not manifest or frontmatter) and state the provider plugin, purpose and fallback. Resolve each ID against a packaged `mcpServers` key. Prefer capability discovery; an optional Copilot `tools` allowlist uses host-recognized names and must not accidentally exclude the documented fallback.
- Before adding or updating a server, complete the [MCP review checklist](../plugin-safety-gates/skills/agent-safety-gate/references/CHK-mcp-server.md). Document endpoint/command, permissions, auth, duplicate-server handling and a read-only smoke test in the owning README.

## Marketplace Discovery (required for browsing)

This repo uses a root [Copilot marketplace catalog](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference#marketplacejson). Agent Plugins 1.0 specifies packages, **not** a catalog schema. Example with one entry:

```json
{
  "name": "workflow-marketplace",
  "owner": { "name": "DoctaShizzle" },
  "plugins": [
    {
      "name": "plugin-core",
      "version": "1.0.0",
      "source": "./plugins/plugin-core",
      "readme": "README.md"
    }
  ]
}
```

**Rules:**
- Keep `name`, `owner`, and `plugins` at top level. Each plugin entry uses `"source": "./plugins/<name>"` relative to the **repository root**, with no `metadata.pluginRoot` prefix. Verify the source contains the matching `plugin.json`.
- Keep existing identifiers stable: `<plugin-name>@<marketplace-name>`, not the GitHub owner.
- **`readme` is required on every plugin entry** — tells VS Code which README to show when browsing or viewing the plugin's details. Use `"README.md"` to point to the plugin root's README file. Without it, VS Code cannot find or display the plugin's README.
- **Update version in both the plugin's `plugin.json` AND here** when it changes
- Add new plugin entries to `plugins[]` array

## File Format: `.agent.md`

Every agent spec is a single Markdown file with YAML frontmatter followed by sections. The filename MUST follow kebab-case convention: `{functional-name}.agent.md` (e.g., `chunk-processor.agent.md`).

**Required frontmatter** — these fields are mandatory for VS Code discovery:

```yaml
---
# DESCRIPTION FORMAT (based on usage type):
# - usage: direct → "Direct-use agent: <purpose>. Invoke directly for <use case>."
# - usage: hybrid → "Thin-layer agent that <purpose>. Can be invoked directly or orchestrated by <agent-names>."
# - usage: orchestrated → "Hidden subagent — <purpose>. Orchestrated only by <agent-names>. Do not invoke directly."
description: "Required. What this agent does and when to use it, following the format above."    # For picker and discovery
usage: hybrid | direct | orchestrated                                # Required: how the agent is invoked
status: draft | ready                                                # Required: readiness state
created: YYYY-MM-DD                                                  # Required: creation date
name: "chunk-processor"                                              # Required: kebab-case, MUST match filename AND be unique across all plugins in the marketplace
tools: [search, web, read]                                           # Optional: tool aliases or MCP references
model: "Claude Sonnet 4"                                             # Optional: model name or array for fallback
reasoning-effort: "high"                                             # Optional: low | medium | high | xhigh | max
argument-hint: "Describe the input..."                               # Optional: hint for user invocation
user-invocable: true                                      # Optional: prevent subagent use (default: false)
---
```

> ⚠️ **`name`, `description`, `usage`, `status`, and `created` are all required** — `name` MUST be kebab-case matching the filename (without `.agent.md`) AND be unique across all plugins in the marketplace. Without these fields, the agent is invisible or ambiguous in the VS Code picker. All other fields above are optional.

### Canonical Frontmatter Schema (enforced by asset-builder)

**Agents** — frontmatter carries ONLY VS Code-native fields:
- Required: `name` (kebab-case, matches filename), `description`, `usage` (direct|hybrid|orchestrated), `status` (draft|ready), `created` (YYYY-MM-DD)
- Optional: `tools`, `model`, `reasoning-effort`, `argument-hint`, `user-invocable`, `disable-model-invocation`
- **All repo-internal metadata** (`category`, `dependencies`, `skills`, `knowledgePacks`, VRAM budgets) goes in body `## Metadata` table / `## Dependencies` section

**Skills** — frontmatter carries ONLY:
- Required: `name` (kebab-case, matches directory name), `description`
- **All repo-internal metadata** (`usage`, `status`, `created`, `category`, `dependencies`, `knowledgePacks`) goes in body `## Metadata` table

### Visibility and Skill-Pinning Rules (enforced by asset-builder)

1. **Visibility rule:** `usage: orchestrated` ⇒ MUST also set `user-invocable: false`. This hides the agent from VS Code dropdown.
2. **Skill-pinning rule:** Every `usage: orchestrated` agent MUST list the skills it applies under `skills: [...]` in its body Dependencies section. asset-builder refuses to scaffold an orchestrated agent with no skill references unless explicitly confirmed.

#### Internal Fields (store in Markdown body only)

| Field | Purpose | Where to store |
|---|---|---|
| `category: Task Decomposition\|Planning\|etc.` | Agent category | Markdown body metadata table |
| `dependencies: [...]` | Other agents this agent depends on | Markdown body "Dependencies" section |
| `skills: [...]` | Skills this agent auto-invokes | Markdown body "Dependencies" section |
| `mcp: [...]` | Packaged servers used through those skills | Markdown body "Dependencies" section |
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

Use `direct` when the agent is intentionally designed for explicit invocation. **Description MUST follow:** `"Direct-use agent: <purpose>. Invoke directly for <use case>."`

Examples:
- You type its name/command to use it
- It's a meta-agent or tool (like AssetBuilder)
- It processes specific external input (like triaging a GitHub issue)

## When Usage = Hybrid

Use `hybrid` when the agent should be auto-detected AND invokable by name. **Description MUST follow:** `"Thin-layer agent that <purpose>. Can be invoked directly or orchestrated by <agent-names>."`

This is the most common category. Include BOTH:
- Clear auto-detection triggers in "Trigger Conditions"
- A named invocation method in "How to Invoke"

## When Usage = Orchestrated

Use `orchestrated` when the agent is ONLY used by other agents, never directly. **Description MUST follow:** `"Hidden subagent — <purpose>. Orchestrated only by <agent-names>. Do not invoke directly."`

It MUST be referenced by its parent agent(s) in the `dependencies` or `skills` frontmatter fields. Include a note:
```markdown
> ⚠️ This agent is orchestrated only — it is invoked by another agent and should not be called directly.
```

**Additionally:** MUST set `user-invocable: false` in frontmatter to hide from VS Code dropdown.

## Agent-to-Agent Communication Protocol

When agents call other agents, they follow this contract:

1. **Input format:** JSON or structured markdown with defined fields
2. **Output format:** File written to workspace (never in-memory only)
3. **Error handling:** If a dependency agent fails, the caller MUST log and stop (no silent fallback)
4. **Scope limits:** Each agent enforces its own bounds — never delegate scope expansion

## Example: Complete Agent Spec Template

```markdown
---
# Pick ONE description format based on usage:
# usage: direct → "Direct-use agent: <purpose>. Invoke directly for <use case>."
# usage: hybrid → "Thin-layer agent that <purpose>. Can be invoked directly or orchestrated by <agent-names>."
# usage: orchestrated → "Hidden subagent — <purpose>. Orchestrated only by <agent-names>. Do not invoke directly."
description: "Thin-layer agent that creates solution designs and ADRs. Can be invoked directly or orchestrated by issue-triage."
usage: hybrid
status: ready
created: 2026-11-05
name: "architect-and-adrs"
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
```

---

# Skill Spec Format (SKILL-XXX / named skills)

When asset-builder creates or updates a **skill**, it MUST follow this format. Out-of-the-box agents parse YAML frontmatter and `### Trigger Conditions` tables to discover and route to skills programmatically — no frontmatter means the skill is invisible to automation.

## Required Frontmatter (MUST be first in file)

> ⚠️ The `name` field must match the directory name exactly (kebab-case) AND be unique across all plugins. There is no separate "human readable" name.

**Canonical Schema:** Skills use MINIMAL frontmatter. All repo-internal metadata goes in body `## Metadata` table.

```yaml
---
# DESCRIPTION FORMAT (based on body metadata usage type):
# - usage: direct or hybrid → "Core logic skill: <purpose>. Can be loaded directly for <use case>, or orchestrated by agents like <agent-names>."
# - usage: reference → "Reference skill: <purpose>. Load this directly as <knowledge type>."
# - usage: orchestrated → "Integration/Orchestration skill: <purpose>. Primarily orchestrated by <agent-names>, but can be loaded directly for <use case> if needed."
name: matching-folder-name  # kebab-case, MUST match directory AND be unique across all plugins
description: "One-sentence summary following the format above."
---
```

**Body Metadata (repo-internal):**
- Usage: direct | hybrid | orchestrated
- Status: draft | ready
- Created: YYYY-MM-DD
- Category: Constraints | Orchestration | Safety | Integration | Harness
- Dependencies: [] (other agents or skills this skill references)
- KnowledgePacks: [] (knowledge packs this skill requires)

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

If a skill has no trigger conditions (manual activation only), record `Usage: reference` in body metadata and add:
```markdown
> ⚠️ Manual activation only — this skill is referenced by other skills/agents but not auto-detected.
```

### 3. Core Content
Purpose, workflow/methods, patterns — freeform Markdown with consistent heading structure (## for top-level sections, ### for subsections).

### Example: Complete Skill Spec Template

```markdown
---
name: chunking-strategy
description: "Core logic skill: Method for splitting large tasks, documents, or codebases into bounded chunks. Can be loaded directly for task decomposition, or orchestrated by agents like chunk-processor and design-chunker."
---

# Skill: ChunkingStrategy

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-05 |
| Category | Constraints |
| Dependencies | [] |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Task involves >500 lines of content | Apply chunking strategies |
| More than 3 files involved | Activate chunking before processing |

**Keywords:** `chunk`, `split`, `break down`, `bounded scope`, "large task", "big task"

## Purpose
The method for splitting large tasks, documents, or codebases into bounded chunks that fit within local LLM context window limits.
```

## Intake: Asking About Missing Fields

When creating a new asset, ask for the missing information relevant to its type:

### For Agents:
1. **usage** — should it be `direct`, `hybrid`, or `orchestrated`?
2. **description** — asset-builder MUST provide the correct format template based on usage type and require the user to follow it
3. **category** — which category does this agent belong to?
4. **auto-detection triggers** (if hybrid) — what conditions would cause auto-activation?
5. **dependencies** — which other agents or skills does this agent depend on?
6. **pinned skills** (if orchestrated) — which skills does this agent pin? MUST validate they exist

### For Skills:
1. **category** — which category does this skill belong to? (Constraints / Orchestration / Safety / Integration / Harness)
2. **usage** — should it be auto-detected (`hybrid`), manually invoked only (`direct`), or orchestrated only (`orchestrated`)?
3. **description** — asset-builder MUST provide the correct format template based on usage type and require the user to follow it
4. **auto-detection triggers** — what conditions would cause an agent to invoke this skill? Without these, the skill cannot be auto-discovered.
5. **dependencies** — which other agents or skills does this skill depend on?

### For MCP servers:
1. Which plugin owns the server, which skill consumes it, and what external capability is missing?
2. Which server ID, transport and command/arguments or endpoint will be used? Which hosts and runtimes are supported?
3. What permissions, client-managed authentication and behavior on unavailability does the skill require? Never ask for secret values.

### Validation Before Proceeding:
- For agents and skills, asset-builder MUST validate that the description follows the required format for the selected usage type
- asset-builder MUST provide the correct format template if the user's description doesn't match
- For MCP servers, validate the JSON schema, dependency declarations and review checklist instead of applying Markdown frontmatter rules
- If the user provides none of the required fields, asset-builder MUST stop and ask before proceeding. Never guess these fields.
