# Agent Creation Standards

These are the conventions for creating **agent specs** that AGT-009 MarketplaceContributor follows when generating new agents for the marketplace. Every agent file goes through this standard to ensure consistency across plugins.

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
