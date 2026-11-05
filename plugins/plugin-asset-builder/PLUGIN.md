# Plugin Manifest: Asset Builder

```json
{
  "id": "plugin-asset-builder",
  "name": "Asset Builder",
  "category": "Marketplace operations and asset generation",
  "version": "0.1.0",
  "status": "ready",
  "description": "AGT-009 MarketplaceContributor — the harness for growing the Workflow Marketplace. Enables adding new assets (agents, skills, templates, checklists) and creating repo-specific hooks. Also includes ASSETS-SPECIFICATIONS.md: the conventions that AGT-009 follows when generating assets.",
  "dependencies": [],
  "installOrder": 5,
  "assets": [
    {
      "id": "AGT-009",
      "type": "agent",
      "name": "MarketplaceContributor",
      "packagePath": "marketplace-contributor/AGT-009.agent.md",
      "sourcePath": "plugin-asset-builder/assets/marketplace-contributor/AGT-009.agent.md",
      "usage": "direct",
      "installTo": ".agents/",
      "howUsed": "You invoke it to create/update marketplace assets — agents, skills, templates, checklists, knowledge packs. Never auto-detected."
    },
    {
      "id": "SPEC-001",
      "type": "specification",
      "name": "AssetsSpecifications",
      "packagePath": "ASSETS-SPECIFICATIONS.md",
      "sourcePath": "plugin-asset-builder/ASSETS-SPECIFICATIONS.md",
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-loaded as context for asset creation. Referenced directly when you need to understand the agent spec format."
    }
  ]
}
```
