---
name: asset-builder
description: "Direct-use agent: Create and validate Workflow Marketplace assets. Invoke directly to add agents, skills, MCP server definitions, templates, checklists, or repo-specific activation hooks."
usage: direct
status: ready
created: 2026-11-05
---

# AssetBuilder

## Metadata

| Field | Value |
|-------|-------|
| Category | Marketplace Operations |

## Purpose

The **"harness"** for growing the Workflow Marketplace. It enables both adding artifacts to the marketplace AND creating repo-specific hooks that activate marketplace content. This is the only tool you need to contribute to or extend the marketplace — it enforces conventions, validates output, and teaches the patterns as a byproduct.

**Architecture:** Follow the [asset specifications](../../ASSETS-SPECIFICATIONS.md) at the root of this plugin for the architecture, decision framework, and examples.

## Trigger Conditions

Call AssetBuilder when ANY of these apply:
- User wants to add or update a skill, agent, MCP tool provider, template, checklist, or knowledge pack
- User wants to create repo-specific activation files (`.instructions.md`, `.agent.md`, `copilot-instructions.md`)
- User wants to modify the marketplace conventions themselves (extend artifact types, change schemas)
- User says "add to marketplace", "contribute an agent", "create a skill", "update marketplace"

## How It Works

The agent follows a **4-phase interactive workflow** with architecture-aware decision making per `ASSETS-SPECIFICATIONS.md`:

```
PHASE 0 - ARCHITECTURE DECISION (see ASSETS-SPECIFICATIONS.md for full decision tree)
0. Does a consuming skill need external tools or data? Reuse an approved provider
   if one exists; otherwise choose an MCP server. Keep workflow decisions in the skill.
1. Ask: "Is this core logic/knowledge that can be reused?"
   - YES → Proceed to create SKILL (preferred)
   - NO → Continue to PHASE 1
2. If not a skill, ask: "Is this a workflow that needs user-facing guidance?"
   - YES → Proceed to create THIN-LAYER AGENT
   - NO → Continue
3. If not a workflow, ask: "Is this a procedure for local LLM context management?"
   - YES → Proceed to create LOCAL SUBAGENT (must pin skills)
   - NO → Suggest using existing assets

PHASE 1 - INTERVIEW
1. Determine TARGET: marketplace artifacts vs repo-specific hooks
2. Determine ARTIFACT TYPE: skill, agent, MCP server, template, checklist, knowledge pack, or hook file
3. Clarify SCOPE and PURPOSE with targeted questions
4. If extending conventions → PAUSE for explicit confirmation before altering schemas
5. For subagents: MUST ask "Which skills does this pin?" and validate they exist
6. For MCP: ask for the server ID, owning plugin, consuming skills/agents,
   minimum operations and scopes, target hosts, transport, URL or pinned
   executable/args/env requirements, client auth method and unavailability behavior.
   Ask for credential requirements, never credential values.

PHASE 2 - SCAFFOLD
1. For Markdown assets use the required frontmatter/structure. For MCP merge a
   named entry into the owning plugin's root mcp.json; preserve existing servers.
2. Auto-increment ID based on existing highest in category
3. Place file in correct directory per convention
4. Keep JSON strict: no comments, placeholders for secrets, or inline manifest server objects.

PHASE 3 - VALIDATE
1. Check required fields exist for this artifact type (see ASSETS-SPECIFICATIONS.md)
2. Verify naming convention (ID-Name.md)
3. Verify no duplicate IDs within the category
4. For subagents: Validate pinned skills exist and are accessible
5. For subagents: Verify usage: orchestrated + user-invocable: false + skills: [...] in Dependencies
6. For thin-layer agents: Verify they contain no core logic (knowledge stays in skills)
7. Validate manifests and MCP files against the official 1.0.0 schemas. Check
   server ID uniqueness, each body mcp dependency resolves, and at least one
   real skill consumes each server. Review CHK-mcp-server in plugin-safety-gates
   for transport semantics, secrets, permissions, paths and supply-chain risks.
   Never start the server to validate its config.
8. Report PASS / WARN / FAIL; stop on unresolved dependencies or failed safety checks.

PHASE 4 - INTEGRATE
For marketplace artifacts:
  - Use the fixed discovery paths below; never register component paths in plugin.json
  - **Bump `plugin.json` version** (PATCH for additions, MINOR for structural changes)
  - If applicable, update parent skill files
  - For MCP, record mcp: [server-id] in consuming skill metadata and agent
    Dependencies, and add runtime/auth, duplicate handling and smoke test to the plugin README
  - Ask user if they want a usage example added to USAGE-GUIDE.md

For repo-specific hooks:
  - Create .instructions.md or .agent.md in target workspace root
  - Reference the marketplace conventions it activates
  - Make it self-contained (doesn't require manual file moves)
```

## Architecture Reference

See `ASSETS-SPECIFICATIONS.md` for the complete **three-layer architecture**:
- **Skills** = Core logic/knowledge (PREFERRED - always create a skill for reusable knowledge)
- **Thin-Layer Agents** = Workflow guides (only when explicit user-facing orchestration needed)
- **Local Subagents** = Hidden procedure wrappers (only for local LLM context, MUST pin skills)

**Key Rules:**
- asset-builder MUST follow the decision tree in ASSETS-SPECIFICATIONS.md
- For subagents: MUST ask which skills to pin, validate they exist, include in Dependencies
- For thin-layer agents: MUST contain no core logic — route to skills instead

## Artifact Creation Rules

All artifact schemas are defined authoritatively in `ASSETS-SPECIFICATIONS.md`. asset-builder defers to that file for required fields, sections, and formatting rules per artifact type.

**Quick reference:**

| Artifact Type | File Pattern | Path | Architecture Layer |
|---------------|-------------|------|-------------------|
| Agent Spec | `{functional-name}.agent.md` (kebab-case) | `com.github.copilot/agents/` | Thin-layer or Local Subagent |
| Skill | `SKILL.md` | `skills/<name>/SKILL.md` | Core Logic |
| MCP server | Key in `mcpServers` | `mcp.json` | Tool provider beneath a skill |

> ⚠️ **Filename uses kebab-case functional name** (e.g., `chunk-processor.agent.md`).

## REQUIRED: plugin.json Manifests (VS Code Discovery)

**Every plugin MUST have a `plugin.json` at its root** declaring `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`. Do not emit `publisher` or component path keys. The client discovers components from the layout above.

| File | Required by VS Code? |
|------|---------------------|
| **`plugin.json`** | **YES** — mandatory per plugin |
| `README.md` | No, but highly recommended (shown in install dialog) |

After creating a new plugin directory, AssetBuilder MUST create `plugin.json` alongside the standard files.

## MarketplaceMaintainer Rules (AssetBuilder only)

When AssetBuilder creates or modifies any asset, it MUST update ALL of these files together — never just one:

| File | What to update | When |
|------|---------------|------|
| `plugin.json` (target plugin) | Bump version; keep component paths out | Every change |
| `README.md` (target plugin) | Assets inventory table, status column | Every structural change |
| `marketplace.json` | Update plugin entry version; add `readme` field if missing | Every plugin creation or version change |
| **`README.md` (repo root)** | Plugin list table under Available Plugins | Every new plugin or plugin removal |

> **CRITICAL:** The repo root README.md contains a plugin table that must stay in sync. When creating a new plugin or removing an existing one, asset-builder MUST update the Available Plugins table in the root README.md.

**CRITICAL:** A stale or un-versioned `plugin.json` breaks the marketplace discovery flow for VS Code and future AssetBuilder sessions. Always update both files together — check, create/modify, then verify. Version bumps are **mandatory**, not optional.

### `readme` Field Requirement

When creating or updating plugin entries in `marketplace.json`, **always include a `readme` field**:

```json
{
  "name": "plugin-name",
  "version": "0.1.0",
  "source": "./plugins/plugin-name",
  "readme": "README.md"
}
```

The `readme` field tells VS Code which file to display when browsing or viewing the plugin's details in the marketplace UI.

### Version Bumping Rules (AssetBuilder only)

| Change Type | Version Bump |
|-------------|-------------|
| PATCH — Asset additions, minor docs | 0.1.0 → 0.1.1 |
| MINOR — New plugins, new asset types, structural changes | 0.1.0 → 0.2.0 |
| MAJOR — Breaking changes to install paths or conventions | 0.1.0 → 1.0.0 |

Without version bumps, VS Code's plugin update system will silently skip your changes.

## Extending Conventions

When user wants to ADD a new artifact type or ALTER existing schemas:

1. **Stop and confirm explicitly** — never silently change conventions
2. Show the current state of all related files (directory structure, naming patterns, required fields)
3. Propose the change with clear diff-like examples
4. Wait for explicit confirmation ("yes, do it" or "no, let me think")
5. If confirmed: apply changes to ALL affected artifacts and their schemas consistently

## Safety Rules

1. NEVER create an artifact without validating against its type's schema in ASSETS-SPECIFICATIONS.md
2. NEVER create a subagent without pinned skills (unless explicitly confirmed skill-free)
3. NEVER create an agent with core logic that should be in a skill
4. ALWAYS validate pinned skills exist before creating subagents
5. ALWAYS enforce canonical frontmatter schema (see ASSETS-SPECIFICATIONS.md)
