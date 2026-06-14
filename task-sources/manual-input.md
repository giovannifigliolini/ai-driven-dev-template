# Task Source Profile — Manual Input

> Usa questo profilo quando non hai un sistema di task management integrato
> o vuoi avviare la pipeline partendo da una descrizione libera.

```yaml
TASK_SOURCE_TYPE:  manual
MCP_TOOL_GET:      none
MCP_TOOL_COMMENT:  none
```

## Flusso di Input

L'orchestratore chiede all'utente direttamente nella chat:

```
1. ID/Nome del task (es. "TASK-001" o "Feature: tabella utenti")
2. Titolo
3. Descrizione dettagliata
4. Acceptance Criteria (uno per riga)
5. Note aggiuntive / mockup (incolla testo o descrivi)
```

## Flusso di Output

Nessun commento automatico. Al termine, l'orchestratore genera:
- Il report in `{{DOCS_REPORTS_DIR}}/report-[DATA].md`
- Un riepilogo testuale nella chat

## Suggerimento

Per un input strutturato, usa questo template:

```markdown
## Task: [NOME]

**Titolo**: ...
**Descrizione**: ...

**Acceptance Criteria**:
- [ ] ...
- [ ] ...

**Note**: ...
```
