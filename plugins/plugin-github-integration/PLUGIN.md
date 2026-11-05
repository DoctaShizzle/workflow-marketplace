# Plugin Manifest: GitHub Integration

```json
{
  "id": "plugin-github-integration",
  "name": "GitHub Integration",
  "category": "GitHub bridge for all agents",
  "version": "0.1.0",
  "status": "draft",
  "description": "Abstraction layer connecting all marketplace agents to real GitHub resources. MCP primary + CLI fallback.",
  "dependencies": ["plugin-local-llm-core"],
  "installOrder": 3,
  "assets": [
    {
      "id": "GH-ABSTRACTION",
      "type": "integration-spec",
      "name": "GitHub Integration Abstraction",
      "packagePath": "specs/GH-ABSTRACTION.md",
      "sourcePath": null,
      "usage": "orchestrated",
      "installTo": "integrations/",
      "howUsed": "Referenced by ALL auto-mode agents to communicate with GitHub. Developers never use directly — it's the contract all agents follow."
    },
    {
      "id": "AGT-016",
      "type": "agent",
      "name": "ProjectBoardAgent",
      "packagePath": "project-board/AGT-016.agent.md",
      "sourcePath": null,
      "usage": "hybrid",
      "installTo": ".agents/",
      "howUsed": "Auto-detected when tracking workflow progress or updating issue status. Can be invoked directly to manage GitHub Projects boards."
    }
  ]
}
```
