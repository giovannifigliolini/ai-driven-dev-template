# Component Implementations — Implementazioni Concrete

Questa directory contiene le implementazioni concrete delle spec astratte
per specifiche UI library.

## Quando aggiungere un'implementazione

Prima di sviluppare qualsiasi feature che richiede un componente per cui
esiste la spec astratta ma non ancora l'implementazione per l'UI kit corrente.

## Naming

```
[nome-componente].[nome-uikit].md
```

Esempi:
- `table.material.md` — Smart Table implementato con Angular Material
- `table.primeng.md` — Smart Table implementato con PrimeNG
- `dialog.material.md` — Dialog implementato con Angular Material

## Struttura del file

Il file deve contenere:
- Riferimento alla spec astratta (`component-specs/[nome].md`)
- Moduli da importare
- Pattern di utilizzo con codice di esempio
- Configurazioni disponibili
- Limitazioni rispetto alla spec astratta

## Come usare questa directory (senza Qdrant)

L'Analyst Agent legge questa directory quando `UI_KIT_KB_PROFILE == 'none'`.
Cerca file con il pattern `[nome-componente].[ui-kit].md` dove `[ui-kit]`
corrisponde all'`UI_KIT_NAME` del progetto corrente (in minuscolo, senza spazi).
