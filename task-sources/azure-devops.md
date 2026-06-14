# Task Source Profile — Azure DevOps

```yaml
TASK_SOURCE_TYPE: azure-devops
MCP_TOOL_GET:     "mcp_ado_wit_get_work_item"
MCP_TOOL_COMMENT: "mcp_ado_wit_add_work_item_comment"
FIELD_TITLE:      "fields.System.Title"
FIELD_DESCRIPTION:"fields.System.Description"
FIELD_CRITERIA:   "fields.Microsoft.VSTS.Common.AcceptanceCriteria"
FIELD_ATTACHMENTS:"relations[?rel=='AttachedFile']"
```

## Flusso di Input

1. Chiedi all'utente:
   - Nome del progetto Azure DevOps
   - ID/i del/dei task

2. Per ogni task ID, chiama:
   ```javascript
   mcp_ado_wit_get_work_item({ project: PROJECT_NAME, id: TASK_ID })
   ```

3. Estrai: titolo, descrizione, acceptance criteria, allegati

## Flusso di Output (commento a task completato)

```javascript
mcp_ado_wit_add_work_item_comment({
  project: PROJECT_NAME,
  id: TASK_ID,
  comment: "✅ Sviluppo completato dall'AI Orchestrator..."
})
```
