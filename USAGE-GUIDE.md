# Workflow Marketplace - Installation Guide

This guide covers installing marketplace plugins and understanding usage types.

---

## Prerequisites: Enabling the Agent Plugin Marketplace

The "Browse Agent Plugins" command requires the latest GitHub Copilot extension.

**1. Open VS Code and press `Ctrl+Shift+X` (Extensions)**

**2. Search for "GitHub Copilot"** — install/update the official Microsoft extension

**3. Verify the command is available:**
- Press `Ctrl+Shift+P` and search for "Browse Agent Plugins"
- You should see `Agent: Browse Agent Plugins` in the results

---

## Method 1: Browse & Install via VS Code Agent Plugin Marketplace

**1. Press `Ctrl+Shift+P` (Command Palette)**

**2. Search for "Browse Agent Plugins"** — select `Agent: Browse Agent Plugins`

**3. Browse plugins:**
   - `plugin-core` — Core constraint mitigation (both modes)
   - `plugin-local` — Local LLM support (local mode only)
   - `plugin-safety-gates` — Safety checklists
   - `plugin-asset-builder` — Create/update assets

> Planned: `plugin-github-integration`

**4. Click "Install"** on any plugin to install it into your workspace

**5. Verify installation:**
   - Open a new Copilot Chat session
   - Ask "what agents do you have?" — installed agents should appear

---

## Method 2: Manual Installation (Terminal)

For reproducible installs, multiple workspaces, or CI/CD.

### Local LLM Mode (GeForce 3090, etc.)

Installs plugin-core + plugin-local for full local LLM support.

```powershell
$source = "C:\path\to\workflow-marketplace"
$dest = "$PWD\.agents"

mkdir -Force $dest\agents,$dest\skills

# plugin-core (skills + thin-layer agents)
Copy-Item "$source\plugins\plugin-core\agents\*" -Destination "$dest\agents" -Recurse
Copy-Item "$source\plugins\plugin-core\skills\*" -Destination "$dest\skills" -Recurse

# plugin-local (local-orchestrator + hidden subagents)
Copy-Item "$source\plugins\plugin-local\agents\*" -Destination "$dest\agents" -Recurse
Copy-Item "$source\plugins\plugin-local\skills\*" -Destination "$dest\skills" -Recurse

# plugin-safety-gates (skills only)
Copy-Item "$source\plugins\plugin-safety-gates\skills\*" -Destination "$dest\skills" -Recurse

# plugin-asset-builder (agent only)
Copy-Item "$source\plugins\plugin-asset-builder\agents\*" -Destination "$dest\agents" -Recurse
```

### Cloud Mode

Installs plugin-core only. Skills auto-detect; no local-orchestrator or hidden subagents.

```powershell
$source = "C:\path\to\workflow-marketplace"
$dest = "$PWD\.agents"

mkdir -Force $dest\agents,$dest\skills

# plugin-core (skills + thin-layer agents)
Copy-Item "$source\plugins\plugin-core\agents\*" -Destination "$dest\agents" -Recurse
Copy-Item "$source\plugins\plugin-core\skills\*" -Destination "$dest\skills" -Recurse

# plugin-safety-gates (skills only)
Copy-Item "$source\plugins\plugin-safety-gates\skills\*" -Destination "$dest\skills" -Recurse

# plugin-asset-builder (agent only)
Copy-Item "$source\plugins\plugin-asset-builder\agents\*" -Destination "$dest\agents" -Recurse

# Optional: thin-layer agents from plugin-core are already included
# Optional: plugin-github-integration (when available)
# Copy-Item "$source\plugins\plugin-github-integration\agents\*" -Destination "$dest\agents" -Recurse
# Copy-Item "$source\plugins\plugin-github-integration\skills\*" -Destination "$dest\skills" -Recurse
```

---

## Cloud Mode Installation

**For cloud-based models (GPT, Claude Opus, GPT Solo, Luna, etc.):**

### Required Plugins
- `plugin-core` — Core constraint mitigation skills (auto-detected)

### Recommended Plugins
- `plugin-github-integration` — GitHub workflows via MCP/CLI
- `plugin-safety-gates` — CHK-010 safety checklist (auto-loads before auto-mode actions)
- `plugin-asset-builder` — Create/update marketplace assets

### ⚠️ DO NOT INSTALL for Cloud Mode
- `plugin-local` — Contains local-only subagents that are NOT needed in cloud mode

### Why This Works for Cloud
- Skills **auto-detect** based on trigger conditions (no manual selection needed)
- All skills are **environment-agnostic** (work identically in both modes)
- Thin-layer agents (issue-triage) provide workflow guidance without containing core logic
- No hidden subagents needed — cloud models reliably auto-detect skills

### Cloud Model Compatibility
| Model Tier | Plugins | Notes |
|------------|---------|-------|
| Premium (GPT-4, Opus, GPT Solo) | plugin-core (+ optional) | Full auto-detection, larger context windows |
| Standard (Claude 3, GPT-3.5) | plugin-core (+ optional) | Standard auto-detection |
| Light (Luna, Haiku) | plugin-core (+ optional) | Conservative chunking, more checkpoints |

---

## Asset Usage Types

| Usage | Meaning | Example |
|-------|---------|---------|
| **Direct** | Explicitly invoked by name | asset-builder, issue-triage |
| **Hybrid** | Auto-detected OR invokable | issue-triage |
| **Orchestrated** | Only used by other agents, hidden from dropdown | chunk-processor, phased-planner |

> Orchestrated agents have `user-invocable: false` and pin skills via `skills: []` in Dependencies.

---

## Creating New Assets

Invoke **asset-builder** directly:

```
"create a new skill for X"
"add a thin-layer agent for Y workflow"
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) and [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for conventions.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Browse Agent Plugins" not in Command Palette | Update Copilot extension (`Ctrl+Shift+X` → GitHub Copilot) |
| Copilot Chat doesn't show agents | Close all sessions and start fresh |
| Skill not auto-triggering | Verify correct path in `.agents/skills/` |
| Asset not loaded | Check plugin README for install path |

---
