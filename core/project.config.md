# project.config.md
# ⚙️ Configurazione Progetto — Unica fonte di verità
# Tutti gli agenti leggono questo file prima di operare.

---

## 1. Identità del Progetto

```yaml
PROJECT_NAME:      "ai-first"
PROJECT_LANGUAGE:  "it"
PROJECT_REPO:      "<!-- da configurare quando disponibile -->"
```

---

## 2. Framework Profile

```yaml
FRAMEWORK_PROFILE: "framework-profiles/angular/angular-18-plus.md"
# Il profilo 18+ copre esplicitamente "18 e versioni successive" → valido per Angular 22
```

Profili disponibili:
- `framework-profiles/angular/angular-16.md`
- `framework-profiles/angular/angular-17.md`
- `framework-profiles/angular/angular-18-plus.md`
- `framework-profiles/react/react-18.md`
- `framework-profiles/vue/vue-3.md`

---

## 3. UI Kit Profile

```yaml
UI_KIT_PROFILE:    "ui-kit-profiles/material.md"
UI_KIT_NAME:       "Angular Material"

UI_KIT_DOCS_PATH:  "none"

UI_KIT_KB_PROFILE: "none"
```

Profili disponibili:
- `ui-kit-profiles/material.md`
- `ui-kit-profiles/tailwind.md`
- `ui-kit-profiles/primeng.md`
- `ui-kit-profiles/custom-library.md`

---

## 4. Task Source

```yaml
TASK_SOURCE: "task-sources/manual-input.md"
```

Profili disponibili:
- `task-sources/azure-devops.md`
- `task-sources/jira.md`
- `task-sources/github-issues.md`
- `task-sources/manual-input.md`

---

## 5. Qualità & Standard

```yaml
# Test
TEST_FRAMEWORK:        "jasmine-karma"
TEST_COVERAGE_MIN:     "80"

# Linting & Build
BUILD_COMMAND:         "npm run build"
TEST_COMMAND:          "npm run test"
LINT_COMMAND:          "npm run lint"

# SonarQube (disabilitato)
SONAR_ENABLED:         "false"
SONAR_BASE_URL:        "none"
SONAR_PROJECT_KEY:     "none"
```

---

## 6. Internazionalizzazione (i18n)

```yaml
I18N_ENABLED:          "true"
I18N_DEFAULT_LOCALE:   "it"
I18N_KEYS_PATH:        "src/assets/i18n/it.json"
I18N_PIPE:             "translate"
```

**Regola globale (se I18N_ENABLED: true):**
- MAI stringhe hardcoded nei template o nel codice TypeScript
- Ogni testo visibile usa `{{ 'CHIAVE' | translate }}`
- Per attributi nativi: `[attr.aria-label]="'CHIAVE' | translate"`

---

## 7. Accessibilità

```yaml
A11Y_LEVEL:            "AA"
A11Y_SKIP_LINKS:       "true"
A11Y_ARIA_BINDING:     "attr"
```

**Regola globale:**
- Tutti gli elementi interattivi devono avere stato di focus visibile
- `aria-label` / `aria-labelledby` obbligatori dove mancano etichette visive
- Usa `[attr.aria-label]` (binding su attributo, non property binding)

---

## 8. Strategia Mock / API Reale

```yaml
MOCK_STRATEGY_ENABLED: "true"
MOCK_ENV_FLAG:         "environment.mock"
MOCK_ENV_FILE:         "src/environments/environment.ts"
```

**Regola globale (se MOCK_STRATEGY_ENABLED: true):**
- Per ogni service API esiste un corrispondente mock service con la stessa interfaccia pubblica
- Il componente usa DI condizionale: `useClass: environment.mock ? NomeServiceMock : NomeService`
- Nei test unitari: MAI service reali, sempre `jasmine.createSpyObj`

---

## 9. Struttura Cartelle

Struttura **feature-based**. Per convenzioni dettagliate vedi `core/folder-structure.md`.

```yaml
SRC_ROOT:              "src/app"
PAGES_DIR:             "src/app/features/<feature>/pages"
COMPONENTS_DIR:        "src/app/features/<feature>/components"
MODELS_DIR:            "src/app/features/<feature>/models"
SERVICES_DIR:          "src/app/features/<feature>/services"
```

> **Nota per gli agenti**: sostituisci `<feature>` con il nome della feature corrente (es. `users`, `orders`).
> Elementi condivisi tra feature vanno in `src/app/shared/`.
> Singleton services, guards e interceptors vanno in `src/app/core/`.

---

## 10. Pipeline Agenti (Orchestratore)

```yaml
PIPELINE_ANALYST:              "true"
PIPELINE_DEVELOPER:            "true"
PIPELINE_REVIEWER:             "true"
PIPELINE_TESTER:               "true"
PIPELINE_DOCUMENTER:           "true"

PIPELINE_ANALYST_CHECKPOINT:   "true"

PIPELINE_PARALLEL_TASKS:       "false"

PIPELINE_MAX_RETRIES:          "2"
```

---

## 11. Output & Documentazione

```yaml
DOCS_ANALYSIS_DIR:     "docs/analysis"
DOCS_REPORTS_DIR:      "docs/reports"
DOCS_MANUAL_DIR:       "docs/user-manual"
DOCS_MANUAL_ENABLED:   "true"
```

---

## 12. Sicurezza

```yaml
SECURITY_OWASP_CHECK:  "true"
# I seguenti sono sempre attivi indipendentemente dalla configurazione:
# - Nessuna credenziale/segreto hardcoded nel codice
# - Sanitizzazione input utente
# - Nessun any non giustificato in TypeScript
```

---

## Checklist di Configurazione

Prima di usare gli agenti, verifica di aver compilato:

- [x] PROJECT_NAME
- [x] FRAMEWORK_PROFILE (path valido)
- [x] UI_KIT_PROFILE (path valido)
- [x] TASK_SOURCE (path valido)
- [x] TEST_FRAMEWORK e TEST_COVERAGE_MIN
- [x] BUILD_COMMAND e TEST_COMMAND
- [x] I18N_ENABLED e I18N_KEYS_PATH
- [x] MOCK_STRATEGY_ENABLED e MOCK_ENV_FLAG
- [x] SRC_ROOT, PAGES_DIR, COMPONENTS_DIR, MODELS_DIR, SERVICES_DIR
