# Knowledge Base Profile — Qdrant

```yaml
KB_TYPE:           qdrant
KB_SEARCH_TOOL:    "qdrant-find"
KB_STORE_TOOL:     "qdrant-store"
KB_COLLECTION:     "<!-- CONFIGURA: nome collection (es. CopilotRagINPS) -->"
KB_MCP_SERVER:     "mcp-server-qdrant"
KB_STORE_REQUIRES_CONFIRM: true
```

---

## Struttura della Knowledge Base

La KB è organizzata in due categorie di documenti per i componenti, distinte dal campo `type` nel metadata.

### `component-spec` — Spec astratte

Descrivono il comportamento di un componente in modo indipendente dalla UI library.
Vivono in `knowledge-base/component-specs/`.
Sono riusabili tra progetti con UI kit diversi.

Esempi: Smart Table, Dialog, Filter Bar, Paginator, Search Input.

### `component-impl` — Implementazioni concrete

Descrivono come una spec astratta viene implementata con una specifica UI library.
Vivono in `knowledge-base/component-implementations/`.
Ogni implementazione fa riferimento alla spec astratta corrispondente.

Esempi: Smart Table con Angular Material, Dialog con Bootstrap Italia.

---

## Schema di Storage

### Spec astratta

```javascript
qdrant-store({
  information: "Spec astratta del componente [NomeComponente]. " +
               "Funzionalità: [lista funzionalità principali]. " +
               "Configurazioni: [lista config objects]. " +
               "Eventi emessi: [lista eventi].",
  metadata: {
    code:      "[contenuto integrale del file .md]",
    source:    "knowledge-base/component-specs/[nome].md",
    type:      "component-spec",
    component: "[nome-componente]"
  }
})
```

### Implementazione concreta

```javascript
qdrant-store({
  information: "Implementazione del componente [NomeComponente] con [UI_KIT_NAME]. " +
               "Basata sulla spec: component-specs/[nome].md. " +
               "Moduli da importare: [lista]. " +
               "Pattern di utilizzo: [descrizione breve].",
  metadata: {
    code:      "[contenuto integrale del file .md]",
    source:    "knowledge-base/component-implementations/[nome].[uikit].md",
    type:      "component-impl",
    component: "[nome-componente]",
    uikit:     "[nome-ui-kit]",
    spec:      "knowledge-base/component-specs/[nome].md"
  }
})
```

### Documentazione UI Kit (invariato)

```javascript
qdrant-store({
  information: "Documentazione del componente [Nome] della libreria [UI_KIT_NAME]. " +
               "Categoria: [categoria]. Input principali: [lista]. " +
               "Output principali: [lista]. Import: [ModuleName].",
  metadata: {
    code:      "[contenuto integrale del file .md]",
    source:    "[path relativo del file]",
    type:      "component-doc",
    library:   "{{UI_KIT_NAME}}",
    component: "[nome componente]"
  }
})
```

---

## Come Funziona il Retrieval

| Tool | Parametri | Funzione |
|------|-----------|----------|
| `qdrant-find` | `query` (linguaggio naturale) | Converte la query in embedding, cerca per similarità coseno |
| `qdrant-store` | `information` (descrizione), `metadata` (dict) | Crea l'embedding da `information`, salva `metadata.code` come payload |

### Qualità del campo `information`

Il campo `information` è l'unico campo indicizzato per la ricerca semantica.
Deve essere una descrizione concisa e ricca di termini significativi.

- ✅ "Spec astratta Smart Table. Funzionalità: ordinamento, filtraggio globale e per colonna, selezione singola e multipla, paginazione client e server-side, espansione accordion, drag & drop."
- ❌ Dump completo del file markdown (degrada la qualità della ricerca per similarità coseno)

---

## Query per gli Agenti

### Analyst Agent — ricerca spec astratta

```javascript
qdrant-find({
  query: "spec astratta componente [tipo] funzionalità [funzionalità richieste]",
  filter: { type: "component-spec" }
})
```

### Analyst Agent — ricerca implementazione

```javascript
qdrant-find({
  query: "implementazione [NomeComponente] [UI_KIT_NAME]",
  filter: { type: "component-impl", uikit: "{{UI_KIT_NAME}}" }
})
```

### Developer Agent — ricerca documentazione UI Kit

```javascript
qdrant-find({
  query: "come usare il componente [NomeComponente] con [caso d'uso]",
  filter: { type: "component-doc" }
})
```

Query efficaci per tipo di componente:
- "tabella dati con sorting e paginazione"
- "dialog modale con reactive form e validazione"
- "datepicker con validazione date"
- "select con opzioni caricate da API"

**Se il tool restituisce risultati pertinenti**: conforma il codice agli esempi trovati.
**Se non restituisce risultati**: procedi con le best practice del framework e del UI kit.

---

## Regola di Salvataggio

> Non salvare mai automaticamente su Qdrant.
>
> Dopo aver generato una spec astratta, un'implementazione o un pattern riutilizzabile,
> chiedi sempre conferma esplicita all'utente prima di eseguire `qdrant-store`.
>
> Comunica all'utente:
> - Cosa intendi salvare (tipo: spec / implementazione / doc)
> - Il testo della `information` che useresti
> - Il sommario del `metadata.code`
>
> Attendi approvazione esplicita prima di procedere.

---

## Configurazione MCP Server

```json
{
  "mcpServers": {
    "mcp-server-qdrant": {
      "command": "uvx",
      "args": ["mcp-server-qdrant"],
      "env": {
        "QDRANT_URL": "<!-- CONFIGURA: URL del server Qdrant -->",
        "QDRANT_API_KEY": "<!-- CONFIGURA: API key (se richiesta) -->",
        "COLLECTION_NAME": "<!-- CONFIGURA: stesso valore di KB_COLLECTION -->"
      }
    }
  }
}
```
