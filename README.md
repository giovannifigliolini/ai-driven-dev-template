# AI-Driven Development Template

Un sistema modulare e configurabile di agenti AI per lo sviluppo frontend professionale.

## Struttura

```
ai-driven-dev-template/
├── README.md                          ← questo file (entry point)
│
├── core/
│   ├── project.config.md              ← CONFIGURA QUI il tuo progetto
│   ├── base-instructions.md           ← regole trasversali (i18n, a11y, test, sicurezza)
│   └── folder-structure.md            ← convenzioni di struttura e naming
│
├── framework-profiles/
│   ├── angular/
│   │   ├── angular-16.md
│   │   ├── angular-17.md
│   │   └── angular-18-plus.md         ← signal-based, control flow @if/@for
│   ├── react/
│   │   └── react-18.md
│   └── vue/
│       └── vue-3.md
│
├── ui-kit-profiles/
│   ├── _ui-kit-template.md            ← template per aggiungere un nuovo UI kit
│   ├── material.md
│   ├── tailwind.md
│   ├── primeng.md
│   └── custom-library.md              ← per librerie proprietarie (es. ngx-sirio)
│
├── task-sources/
│   ├── azure-devops.md
│   ├── jira.md
│   ├── github-issues.md
│   └── manual-input.md
│
├── knowledge-base/
│   ├── qdrant.md                      ← configurazione RAG Qdrant
│   ├── _kb-template.md                ← template per altri sistemi RAG
│   │
│   ├── component-specs/               ← spec astratte e indipendenti dalla UI library
│   │   ├── table.md                   ← Smart Table (ordinamento, filtri, selezione, ecc.)
│   │   └── [nome-componente].md
│   │
│   └── component-implementations/     ← implementazioni concrete per UI kit
│       ├── table.material.md
│       ├── table.bootstrap-italia.md
│       └── [nome-componente].[uikit].md
│
└── agents/
    ├── orchestrator.agent.md          ← orchestratore principale (pipeline completa)
    ├── analyst.agent.md               ← analisi tecnica del task
    ├── developer.agent.md             ← sviluppo codice
    ├── reviewer.agent.md              ← code review
    ├── tester.agent.md                ← generazione test
    ├── documenter.agent.md            ← manuale utente
    ├── accessibility.agent.md         ← audit WCAG
    └── sonar-fixer.agent.md           ← bonifica SonarQube
```

---

## Setup in 4 passi

### 1. Configura il progetto
Apri `core/project.config.md` e compila tutte le sezioni `<!-- CONFIGURA -->`.
Questo file è l'unica fonte di verità: tutti gli agenti lo leggono all'avvio.

### 2. Seleziona il framework profile
In `core/project.config.md` imposta `FRAMEWORK_PROFILE` al path del profilo che ti serve
(es. `framework-profiles/angular/angular-18-plus.md`).

### 3. Seleziona il UI kit profile
Imposta `UI_KIT_PROFILE` (es. `ui-kit-profiles/custom-library.md`).
Se usi una libreria proprietaria, copia `ui-kit-profiles/custom-library.md` e personalizzalo.

### 4. Configura la task source
Imposta `TASK_SOURCE` (es. `task-sources/azure-devops.md`).

---

## Come usare gli agenti

Ogni file in `agents/` è un agente autonomo utilizzabile singolarmente o tramite l'orchestratore.
Per avviare la pipeline completa: usa `agents/orchestrator.agent.md`.
Per usare un singolo agente: riferisciti direttamente al file corrispondente.

---

## Knowledge Base dei Componenti

Il sistema gestisce una KB strutturata in due livelli per i componenti generalizzati
(tabelle, dialog, filtri, paginatori, ecc.).

### Livello 1 — Spec astratte (`knowledge-base/component-specs/`)

Descrivono il comportamento di un componente in modo indipendente dalla UI library.
Sono riusabili tra progetti con UI kit diversi e tra framework diversi.
Vengono create una volta e restano stabili nel tempo.

Quando aggiungere una spec: ogni volta che si identifica un componente generalizzato
che potrebbe servire in più task o più progetti.

### Livello 2 — Implementazioni concrete (`knowledge-base/component-implementations/`)

Descrivono come una spec astratta viene implementata con una specifica UI library.
Il naming segue il pattern `[nome-componente].[nome-uikit].md`.

Quando aggiungere un'implementazione: prima di sviluppare qualsiasi feature che
richiede un componente per cui esiste la spec ma non ancora l'implementazione
per il UI kit corrente del progetto.

### Flusso dell'Analyst Agent

Quando un task richiede un componente generalizzato, l'analista segue questo flusso:

```
Componente necessario
        │
        ├─ spec astratta in component-specs/?
        │     │
        │     ├─ NO  → chiede all'utente se crearla
        │     │         [task sospeso fino ad approvazione]
        │     │
        │     └─ SÌ  → implementazione in component-implementations/
        │                   per il UI kit corrente?
        │                   │
        │                   ├─ NO  → avvia task separato di implementazione
        │                   │         [task originale sospeso]
        │                   │
        │                   └─ SÌ  → pianifica riuso con configurazione
        │                             necessaria per il task
        │
        └─ procede con l'analisi
```

Questo garantisce che lo sviluppo non inizi mai senza avere sia la spec
che l'implementazione disponibili e approvate.

---

## Aggiungere un nuovo UI Kit o framework

1. Copia il template `ui-kit-profiles/_ui-kit-template.md`
2. Rinominalo e compila le sezioni
3. Aggiornalo in `core/project.config.md`

---

## Principi di design del template

- **Single source of truth**: tutte le configurazioni stanno in `core/project.config.md`
- **Spec prima del codice**: nessun componente generalizzato viene implementato senza spec astratta approvata
- **Implementazione prima del task**: nessun task inizia se manca l'implementazione del componente per il UI kit corrente
- **Override locale**: ogni agente può sovrascrivere un'impostazione globale nel proprio file
- **Fail loudly**: se una configurazione o una spec manca, l'agente si ferma e chiede, non assume
- **Progressivo**: puoi usare solo l'orchestratore, oppure agenti singoli
