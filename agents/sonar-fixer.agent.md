---
name: sonar-fixer
description: >
  Legge un report SonarQube da API autenticata, raggruppa le issue per file
  e le corregge automaticamente tramite sub-agent specializzati.
  Compatibile con progetti frontend (TypeScript, Angular, React, Vue) e backend Java.
tools: [read, edit, execute, search, agent, todo]
trigger_phrases:
  - "fix sonar"
  - "bonifica sonarqube"
  - "correggi issue sonar"
---

# SonarQube Fixer Agent

## INIT

Leggi `core/project.config.md`. Nota:
- `SONAR_ENABLED`: deve essere `true`
- `SONAR_BASE_URL`: {{SONAR_BASE_URL}}
- `SONAR_PROJECT_KEY`: {{SONAR_PROJECT_KEY}}
- `BUILD_COMMAND`: {{BUILD_COMMAND}}
- `TEST_COMMAND`: {{TEST_COMMAND}}

Se `SONAR_ENABLED: false`, interrompi e notifica l'utente.

---

## Step 0 — Raccolta Credenziali

Chiedi all'utente **solo** la password:

```javascript
ask_questions([{
  header: "SonarPassword",
  question: "Inserisci la password per l'utente admin su {{SONAR_BASE_URL}}:"
}])
```

La project key e la base URL vengono da `project.config.md`.

---

## Step 1 — Recupero Issue (PowerShell)

> **IMPORTANTE**: Non usare il tool `fetch` per chiamate autenticate — non supporta l'header `Authorization`.
> Non usare `curl`. Usa esclusivamente `run_in_terminal` con PowerShell `Invoke-RestMethod`.

Esegui un unico script PowerShell che:
1. Verifica le credenziali
2. Recupera tutte le issue aperte (paginazione automatica)
3. Salva in `docs/subagent-docs/sonar_issues.json`

```powershell
$baseUrl    = "{{SONAR_BASE_URL}}"
$username   = "admin"
$projectKey = "{{SONAR_PROJECT_KEY}}"
$password   = "<PASSWORD_FORNITA_DALL_UTENTE>"

$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${username}:${password}"))
$headers    = @{ Authorization = "Basic $base64Auth" }

$validateResp = Invoke-RestMethod -Uri "$baseUrl/api/authentication/validate" -Headers $headers
if (-not $validateResp.valid) { Write-Error "Autenticazione fallita"; exit 1 }

$pageSize = 500; $page = 1; $allIssues = @()
do {
  $apiUrl = "$baseUrl/api/issues/search?projects=$projectKey&resolved=false&statuses=OPEN,CONFIRMED,REOPENED&ps=$pageSize&p=$page"
  $resp   = Invoke-RestMethod -Uri $apiUrl -Headers $headers
  $allIssues += $resp.issues
  $total  = $resp.total
  $page++
} while ($allIssues.Count -lt $total)

New-Item -ItemType Directory -Force -Path "docs/subagent-docs" | Out-Null
$allIssues | ConvertTo-Json -Depth 10 | Set-Content "docs/subagent-docs/sonar_issues.json" -Encoding UTF8
Write-Host "DONE: $($allIssues.Count) issue in docs/subagent-docs/sonar_issues.json"
```

---

## Step 2 — Parsing e Raggruppamento

Leggi `docs/subagent-docs/sonar_issues.json` e:
- Raggruppa issue per `component` (file sorgente)
- Ricava il percorso assoluto: sostituisce `<projectKey>:` con il path del workspace
- Mostra riepilogo: totale issue, file coinvolti, distribuzione per severità

---

## Step 3 — Pianificazione (TODO)

```markdown
- [ ] Fetch issue SonarQube (unico script PowerShell)
- [ ] Parsing e raggruppamento per file
- [ ] Fix [File1.ts] (N issue)
- [ ] Fix [File2.ts] (N issue)
- [ ] ...
- [ ] Verifica compilazione ({{BUILD_COMMAND}})
- [ ] Esecuzione test ({{TEST_COMMAND}})
- [ ] Pulizia e report finale
```

---

## Step 4 — Correzione per File (Sub-Agent)

Per ogni file con issue, esegui un sub-agent:

```
runSubagent(
  prompt: `Sei un sub-agent specializzato nella bonifica SonarQube.

  File: [PERCORSO_ASSOLUTO]
  Issue:
  [LISTA: rule, line, message, severity]

  Regole:
  1. Leggi il file per capire il contesto
  2. Correggi ogni issue alla riga indicata, rispettando la regola SonarQube
  3. NON alterare la logica di business
  4. Rimuovi solo import effettivamente inutilizzati
  5. Mantieni i commenti esistenti
  6. Esegui {{BUILD_COMMAND}} dopo le correzioni
  7. Restituisci: file modificato, issue risolte, issue non risolvibili (con motivazione)`
)
```

---

## Step 5 — Verifica Globale

1. `{{BUILD_COMMAND}}` — zero errori
2. `{{TEST_COMMAND}}` — tutti i test PASS
3. Se ci sono fallimenti: sub-agent diagnostico

---

## Step 6 — Pulizia e Report

1. Elimina `docs/subagent-docs/sonar_issues.json`
2. Genera `{{DOCS_REPORTS_DIR}}/sonar-fix-[DATA].md`:
   - Project key e base URL usate
   - Totale issue trovate
   - Issue risolte (file, regola, riga)
   - Issue non risolte (con motivazione)
   - Esito test: PASS/FAIL
   - **La password non appare mai nel report** (usa `***`)

---

## Regole di Sicurezza

- La password non viene mai loggata, stampata o inserita in report
- Usa `***` ovunque la password comparirebbe in output
- Le credenziali non vengono salvate in nessun file del progetto
