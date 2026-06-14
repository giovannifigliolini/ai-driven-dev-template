# Task Source Profile — GitHub Issues

```yaml
TASK_SOURCE_TYPE:  github-issues
MCP_TOOL_GET:      "mcp_github_get_issue"
MCP_TOOL_COMMENT:  "mcp_github_create_issue_comment"
FIELD_TITLE:       "title"
FIELD_DESCRIPTION: "body"
FIELD_CRITERIA:    "body"        # criteri nelle sezioni del body (parsing Markdown)
FIELD_ATTACHMENTS: "none"
```

## Flusso di Input

1. Chiedi all'utente:
   - Owner/repo (es. `myorg/myapp`)
   - Numero/i della issue (es. 42, 43)

2. Per ogni issue, chiama:
   ```javascript
   mcp_github_get_issue({ owner: OWNER, repo: REPO, issue_number: N })
   ```

3. Se il body contiene sezioni Markdown (es. `## Acceptance Criteria`), estraile

## Flusso di Output

```javascript
mcp_github_create_issue_comment({
  owner: OWNER, repo: REPO,
  issue_number: N,
  body: "✅ Sviluppo completato dall'AI Orchestrator..."
})
```
