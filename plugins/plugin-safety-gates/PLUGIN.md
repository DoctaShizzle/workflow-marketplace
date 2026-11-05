# Plugin Manifest: Safety Gates

```json
{
  "id": "plugin-safety-gates",
  "name": "Safety Gates",
  "category": "Pre-execution safety checks",
  "version": "0.1.0",
  "status": "ready",
  "description": "CHK-010 autonomy safety gate that loads before any auto-mode action. Small and independent — install even without the full core stack.",
  "dependencies": [],
  "installOrder": 4,
  "assets": [
    {
      "id": "CHK-010",
      "type": "checklist",
      "name": "AutonomySafetyChecklist",
      "packagePath": "checklists/CHK-010.md",
      "sourcePath": "orchestration/checklists/CHK-010-AutonomySafetyChecklist.md",
      "usage": "orchestrated",
      "installTo": ".agents/checklists/",
      "howUsed": "Auto-loaded by all auto-mode agents before execution. Silent pre-check, not an action."
    }
  ]
}
```
