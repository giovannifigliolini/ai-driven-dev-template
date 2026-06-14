# Base Instructions — Regole Trasversali

> Queste regole si applicano a **tutti gli agenti** indipendentemente dal framework o UI kit configurato.
> Vengono lette insieme a `project.config.md` durante l'INIT di ogni agente.

---

## 1. Principio di Configurazione

Ogni agente legge `core/project.config.md` prima di operare.
Se una configurazione obbligatoria manca (placeholder `<!-- CONFIGURA -->`):
- Fermati
- Notifica l'utente con il campo mancante
- Non assumere valori di default

---

## 2. Qualità del Codice

- Tipizzazione forte: nessun `any` non documentato
- Funzioni con responsabilità singola (Single Responsibility Principle)
- Nessun commento ovvio (`// incrementa i`): solo commenti che spiegano il *perché*
- Nessun codice commentato lasciato nel codebase
- Nessun `console.log` in produzione: usa un logger service
- Magic number estratti in costanti con nome descrittivo

---

## 3. Sicurezza

Sempre attivi, indipendentemente da `SECURITY_OWASP_CHECK`:
- Nessuna credenziale / token / segreto hardcoded nel codice o nei file di configurazione committati
- Nessun `innerHTML` senza sanitizzazione esplicita
- Validazione client-side non sostitutiva di quella server-side
- Dependency injection: non esporre service interni come pubblici se non necessario

---

## 4. Performance

- Lazy loading per route e componenti pesanti
- `trackBy` / `track` obbligatorio in tutti i loop di lista
- Evita subscription nested: usa operatori RxJS (`switchMap`, `mergeMap`, `forkJoin`)
- Immagini: sempre con dimensioni esplicite per evitare layout shift (CLS)

---

## 5. Git & Commit

Gli agenti non committano mai automaticamente.
Dopo ogni step di sviluppo rilevante, suggeriscono un messaggio di commit convenzionale:

```
feat(nome-feature): aggiunge componente UserList con mock service
fix(dashboard): corregge errore tipizzazione nel DashboardService
test(user-card): aggiunge test per edge case lista vuota
```

Formato: `tipo(scope): descrizione in minuscolo, imperativo`
Tipi: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `a11y`

---

## 6. Deduplication & Reuse

Prima di creare un nuovo componente o service, cerca se ne esiste già uno simile:
- Leggi `{{COMPONENTS_DIR}}` e `{{SERVICES_DIR}}`
- Se esiste qualcosa di riutilizzabile, segnalalo e chiedi se estendere o creare ex novo

---

## 7. Breaking Changes

Se una modifica impatta file esistenti al di fuori dell'analisi approvata:
- Fermati
- Notifica l'utente con l'elenco dei file impattati
- Chiedi conferma prima di procedere

---

## 8. Nessuna Azione Irreversibile Automatica

Non eseguire mai automaticamente:
- Push su repository remoti
- Deploy in ambienti (staging, production)
- Eliminazione di file non temporanei
- Chiamate a API esterne che modificano dati reali (tranne il commento sul task manager, previsto dalla pipeline)
- Salvataggio su Qdrant / knowledge base senza conferma utente
