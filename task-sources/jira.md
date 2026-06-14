# Task Source Profile — Jira

```yaml
TASK_SOURCE_TYPE:  jira
MCP_TOOL_GET:      "mcp_jira_get_issue"
MCP_TOOL_COMMENT:  "mcp_jira_add_comment"
FIELD_TITLE:       "fields.summary"
FIELD_DESCRIPTION: "fields.description"
FIELD_CRITERIA:    "fields.acceptance_criteria"
FIELD_ATTACHMENTS: "fields.attachment"
```

## Flusso di Input

1. Chiedi all'utente:
   - Project key (es. `MYAPP`)
   - Issue key/i (es. `MYAPP-123`, `MYAPP-124`)

2. Per ogni issue, chiama:
   ```javascript
   mcp_jira_get_issue({ issueKey: ISSUE_KEY })
   ```

## Flusso di Output

```javascript
mcp_jira_add_comment({
  issueKey: ISSUE_KEY,
  body: "✅ Sviluppo completato dall'AI Orchestrator..."
})
```
