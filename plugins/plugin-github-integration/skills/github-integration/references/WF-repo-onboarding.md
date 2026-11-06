# Workflow: Repository Onboarding

**WF-ID:** WF-repo-onboarding  
**Status:** Ready  
**Owner:** github-integration-agent  
**Mode:** Auto + Manual

## Purpose

Onboards a new repository into the workflow marketplace system. Configures marketplace hooks, validates structure, and sets up initial workflow automation.

## Onboarding Checklist

### Phase 1: Prerequisites

- [ ] Repository cloned locally
- [ ] GitHub authentication configured (`gh auth status`)
- [ ] VS Code with GitHub Copilot extension installed
- [ ] `.vscode/` directory exists or can be created
- [ ] User has write access to repository

### Phase 2: Marketplace Hooks Setup

**Agent:** asset-builder (invoked explicitly)

**Process:**
```bash
# User runs:
"use asset-builder to onboard this repo to marketplace"

# asset-builder creates:
- .vscode/settings.json (marketplace configuration)
- .agents/ directory structure
- marketplace-hooks.md (repo-specific activation)
```

**Output Files:**

#### `.vscode/settings.json`
```json
{
  "workflowMarketplace.enabled": true,
  "workflowMarketplace.plugins": [
    "plugin-core",
    "plugin-safety-gates"
  ],
  "workflowMarketplace.mode": "cloud" // or "local"
}
```

#### `.agents/.gitkeep`
Marker file to ensure directory is tracked

#### `marketplace-hooks.md`
```markdown
# Marketplace Hooks for {repo-name}

## Activated Plugins
- plugin-core (all skills + thin agents)
- plugin-safety-gates (CHK-010)

## Mode: cloud

## Custom Triggers
// User-specific trigger overrides
```

### Phase 3: Plugin Installation

**Method 1: VS Code Marketplace (Recommended)**
1. `Ctrl+Shift+P` → "Browse Agent Plugins"
2. Install `plugin-core` (required)
3. Install `plugin-safety-gates` (recommended)
4. Install `plugin-github-integration` (if GitHub workflows needed)
5. Install `plugin-local` (if local mode needed)

**Method 2: Manual Copy**
```bash
# For cloud mode
Copy-Item "workflow-marketplace/plugins/plugin-core/skills/*" -Destination ".agents/skills" -Recurse
Copy-Item "workflow-marketplace/plugins/plugin-core/agents/*" -Destination ".agents/agents" -Recurse
Copy-Item "workflow-marketplace/plugins/plugin-safety-gates/skills/*" -Destination ".agents/skills" -Recurse

# For local mode (adds plugin-local)
Copy-Item "workflow-marketplace/plugins/plugin-local/skills/*" -Destination ".agents/skills" -Recurse
Copy-Item "workflow-marketplace/plugins/plugin-local/agents/*" -Destination ".agents/agents" -Recurse
```

### Phase 4: Validation

**Auto Mode:**
1. Open new Copilot Chat session
2. Ask "what agents do you have?"
3. Verify: plugin-core skills and agents appear
4. Test: "help me plan a feature" → local-orchestrator or implementation-planner should activate

**Manual Mode:**
1. Check `.agents/skills/` contains all expected skill directories
2. Check `.agents/agents/` contains all expected agent files
3. Verify `plugin.json` files are valid

### Phase 5: Initial Workflow Setup

**For GitHub Integration:**
```bash
# Install gh CLI if not present
winget install --id GitHub.cli

# Authenticate
gh auth login

# Test connection
gh repo view
```

**For Local Mode:**
```bash
# Verify local model can access agents
# Test with bounded task
```

## Post-Onboarding

### GitHub Webhook Setup (Optional for Auto Mode)

To enable automatic triggering on GitHub events:

1. Go to Repository Settings → Webhooks
2. Add webhook: `https://your-vscode-server/webhook`
3. Content type: `application/json`
4. Events: Issues, Pull Requests, Pushes
5. Active: ✅

### CI/CD Integration (Recommended)

Add marketplace validation to your CI:

```yaml
# .github/workflows/marketplace-validate.yml
name: Marketplace Validation
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate marketplace structure
        run: |
          # Add validation scripts here
          # Check plugin.json versions match marketplace.json
          # Check all required files exist
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agents not showing in Copilot Chat | Close all Copilot sessions, reopen |
| Missing skills | Verify `.agents/skills/` directory structure |
| GitHub auth failures | Run `gh auth login` and verify scopes |
| MCP not available | Install latest GitHub Copilot extension |
| Plugin not detected | Check `plugin.json` exists and is valid |

## Rollback

To remove marketplace integration:
```bash
# Remove marketplace files
rm -rf .agents/
rm -f .vscode/settings.json
rm -f marketplace-hooks.md

# Clear Copilot Chat cache
# Restart VS Code
```

---

**Note:** This workflow is bundled as a reference file in the `github-integration` skill. It is invoked by `github-integration-agent` when users request repository onboarding.
