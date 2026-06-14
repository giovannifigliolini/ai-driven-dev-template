# Component Specs — Spec Astratte

Questa directory contiene le spec astratte dei componenti generalizzati,
indipendenti dalla UI library e dal framework.

## Quando aggiungere una spec

Ogni volta che si identifica un componente generalizzato che potrebbe servire
in più task o più progetti (tabelle, dialog, filtri, paginatori, form complessi, ecc.).

## Formato del file

Il file deve descrivere:
- Comportamento del componente (funzionalità, stati, eventi)
- Input/Output attesi (indipendenti dall'implementazione)
- Casi d'uso tipici
- Comportamenti da escludere

## Naming

```
[nome-componente].md
```

Esempi:
- `table.md` — Smart Table con ordinamento, filtri, paginazione
- `dialog.md` — Dialog modale con form e validazione
- `filter-bar.md` — Barra filtri con chip e reset

## Come usare questa directory (senza Qdrant)

L'Analyst Agent legge questa directory quando `UI_KIT_KB_PROFILE == 'none'`.
Aggiunge un file qui ogni volta che una nuova spec viene approvata dall'utente.
