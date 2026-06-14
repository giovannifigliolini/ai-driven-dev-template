# Smart Table — Specifiche Comportamentali

> Documento di specifica astratta. Non contiene riferimenti a framework o librerie UI.
> L'implementazione concreta usa i componenti del `UI_KIT_PROFILE` configurato nel progetto.

---

## Concetti fondamentali

**Dato** — un array di oggetti omogenei. Il componente non conosce né dipende dalla forma di questi oggetti: li tratta come contenitori opachi di coppie chiave-valore.

**Definizione di colonna** — un oggetto di metadati che descrive come una colonna deve apparire e comportarsi. È l'unico contratto tra chi usa il componente e il componente stesso.

**Configurazione** — un insieme di oggetti opzionali che attivano o modificano le funzionalità del componente. Se omessi, si applicano i comportamenti di default.

**Evento** — una notifica emessa dal componente verso l'esterno quando avviene qualcosa di significativo. Il componente non modifica mai i dati ricevuti: delega sempre al chiamante.

---

## Dati in ingresso

Il componente riceve due ingressi obbligatori.

**Dati** — l'array di oggetti da visualizzare. Può essere vuoto o assente: in quel caso il componente mostra lo stato vuoto.

**Colonne** — la lista ordinata delle definizioni di colonna. L'ordine determina l'ordine visivo. Questo ingresso è bidirezionale: il componente può aggiornare la visibilità delle colonne quando l'utente la modifica dal pannello di gestione.

---

## Definizione di colonna

Ogni colonna è descritta da un oggetto con le seguenti proprietà.

### Identità e visibilità

**Chiave** (obbligatoria) — identificatore univoco della colonna all'interno della tabella. I valori `select`, `expand` e `drag` sono riservati per le colonne speciali descritte più avanti.

**Etichetta** (obbligatoria) — testo mostrato nell'intestazione. Può essere una stringa diretta o una chiave del sistema di traduzione del progetto.

**Visibile** — se falso, la colonna non viene inclusa nel rendering. Default: vero.

**Gestibile** — se vero, l'utente può mostrare o nascondere questa colonna dal pannello di gestione colonne. Default: falso.

### Dimensioni

**Larghezza** — larghezza fissa della colonna, espressa come valore CSS (es. `120px`). Se assente, la colonna si distribuisce proporzionalmente allo spazio disponibile.

**Larghezza minima** — larghezza minima garantita. Utile per colonne con contenuto variabile.

### Contenuto della cella

Il valore da mostrare in ogni cella viene risolto seguendo questa priorità, dalla più specifica alla più generica:

1. Se la colonna ha un **contenuto personalizzato** (cellulare custom), viene usato quello. Riceve in ingresso la riga corrente e la definizione della colonna.
2. Se la colonna ha una **funzione di trasformazione** (`renderFn`), viene applicata alla riga e il risultato viene mostrato come testo.
3. Altrimenti viene mostrato direttamente il valore del campo corrispondente alla chiave della colonna.

### Contenuto dell'intestazione

1. Se la colonna ha un **contenuto personalizzato per l'intestazione**, viene usato quello.
2. Altrimenti viene mostrata l'etichetta della colonna.

### Stile della cella

È possibile associare classi CSS condizionali alle celle di una colonna, espresse come mappa di condizioni booleane o come stringa statica.

### Ordinamento

**Ordinabile** — se vero, l'intestazione della colonna è cliccabile per ordinare. Default: falso.

**Funzione di ordinamento** (`sortFn`) — funzione applicata alla riga per estrarre il valore usato nel confronto. Ha precedenza sulla funzione di trasformazione. Se assente, l'ordinamento usa la funzione di trasformazione se presente, altrimenti il valore diretto del campo.

### Filtraggio

**Filtrabile** — se vero, la colonna partecipa al sistema di filtri per colonna. Default: falso.

**Tipo di filtro** — può essere `text` (campo di testo libero) o `select` (lista di opzioni predefinite).

**Opzioni** — usate solo per tipo `select`. Contiene la lista degli elementi selezionabili, con indicazione opzionale di quale campo usare come etichetta e quale come valore.

**Funzione di filtraggio** (`filterFn`) — funzione applicata alla riga per estrarre il valore usato nel confronto con il filtro. Ha precedenza sulla funzione di trasformazione.

**Delegato al server** — se vero, questa colonna non viene filtrata lato client. Il suo valore viene incluso nell'evento `filterChange` emesso verso l'esterno, che si aspetta dal chiamante un aggiornamento dei dati.

---

## Configurazioni

Tutte le configurazioni sono opzionali. Se omesse si applicano i default.

### Selezione

Controlla se e come le righe possono essere selezionate.

**Modalità** — tre valori possibili:
- `none` — nessuna selezione. Nessuna colonna di controllo, nessun evento emesso. Default.
- `single` — selezione singola tramite pulsante radio. Una sola riga selezionabile alla volta.
- `multiple` — selezione multipla tramite checkbox. L'intestazione mostra un controllo "seleziona tutto" con tre stati: nessuno selezionato, alcuni selezionati (indeterminato), tutti selezionati.

**Selezione iniziale** — lista di righe pre-selezionate al momento dell'inizializzazione.

**Righe bloccate** — lista di righe sempre selezionate e non deselezionabili dall'utente. Appaiono visivamente selezionate con il controllo disabilitato.

**Funzione di confronto** — funzione che riceve due oggetti riga e restituisce vero se rappresentano la stessa entità. Usata quando i dati vengono ricaricati dal server e i riferimenti oggetto cambiano tra un caricamento e l'altro. Default: uguaglianza per riferimento.

**Mostra ordine di selezione** — in modalità multipla, mostra accanto a ogni controllo la posizione ordinale (a partire da 1) nell'ordine in cui la riga è stata selezionata. Default: falso.

**Riga disabilitata** — funzione applicata a ogni riga che restituisce vero se quella riga non può essere selezionata. Le righe disabilitate sono visivamente distinguibili da quelle selezionabili.

### Ricerca e filtraggio

Le due modalità sono mutuamente esclusive.

**Modalità** — tre valori possibili:
- `none` — nessun filtraggio. Default.
- `global` — ricerca fulltext applicata a tutti i campi di tutte le righe. Il controllo di ricerca è esterno al componente: il chiamante lo gestisce e aggiorna il valore tramite l'ingresso dedicato. Il componente emette `searchChange` a ogni variazione per consentire la sincronizzazione.
- `column` — ogni colonna marcata come filtrabile mostra il proprio controllo di filtro in una riga sotto l'intestazione.

**Valore iniziale** — valore di ricerca applicato all'inizializzazione (solo per modalità `global`).

**Chiavi escluse** — lista di chiavi da ignorare durante la ricerca ricorsiva. Utile per escludere campi di metadati tecnici che non devono influenzare i risultati.

### Paginazione

**Abilitata** — se falso, tutti i dati vengono mostrati in un'unica lista. Default: vero.

**Dimensione pagina** — numero di righe per pagina. Default: 20.

**Opzioni dimensione pagina** — lista di valori selezionabili dall'utente. Default: 5, 10, 20, 25, 100.

**Strategia** — due valori possibili:
- `client` — il componente gestisce internamente lo slice dei dati. Default.
- `server` — i dati in ingresso contengono già la pagina corrente. Il componente non fa slicing. Richiede che il numero totale di elementi sia fornito esternamente per permettere al paginatore di calcolare le pagine.

**Totale elementi** — numero totale di record esistenti nel backend. Obbligatorio con strategia `server`.

### Ordinamento

**Abilitato** — se falso, nessuna colonna è ordinabile indipendentemente dalla propria configurazione. Default: vero.

**Ciclico** — se vero, dopo l'ordinamento discendente torna allo stato "nessun ordinamento". Se falso, alterna solo tra ascendente e discendente. Default: falso.

### Espansione

**Abilitata** — se falso, nessuna riga è espandibile. Default: falso.

**Contenuto espanso** — contenuto personalizzato mostrato nella riga espansa. Riceve in ingresso la riga corrente e un booleano che indica se la riga è aperta o chiusa.

### Riordinamento righe (drag & drop)

**Abilitato** — se falso, le righe non sono trascinabili. Default: falso.

**Usa handle** — se vero, solo la colonna speciale `drag` è la zona di presa per il trascinamento. Se falso, tutta la riga è trascinabile. Default: falso.

Il componente non riordina autonomamente i dati: emette `rowReordered` e delega al chiamante.

### Gestione visibilità colonne

**Abilitata** — se vero, compare un pulsante che apre un pannello dove l'utente può mostrare o nascondere le colonne marcate come gestibili. Default: falso.

Il pannello lavora su una copia temporanea della definizione colonne. Le modifiche diventano effettive solo alla conferma esplicita. La chiusura senza conferma scarta le modifiche. Un'azione di reset ripristina tutte le colonne gestibili come visibili.

---

## Eventi emessi

Il componente non modifica mai i dati ricevuti. Notifica il chiamante tramite eventi.

**selectionChange** — emesso a ogni variazione della selezione. Contiene la lista aggiornata delle righe selezionate, depurata da eventuali valori nulli.

**pageChange** — emesso al cambio di pagina o di dimensione pagina. Contiene l'indice della pagina corrente, la dimensione della pagina e il totale degli elementi.

**rowExpanded** — emesso solo quando una riga viene aperta, non quando viene chiusa. Contiene la riga espansa.

**filterChange** — emesso quando cambia il valore di un filtro su una colonna delegata al server. Contiene la lista dei filtri attivi come coppie chiave-valore.

**searchChange** — emesso quando cambia il termine di ricerca globale. Contiene la stringa corrente.

**rowReordered** — emesso al termine di un trascinamento. Contiene la riga spostata, l'indice di partenza e l'indice di arrivo.

---

## Colonne speciali

Le chiavi `select`, `expand` e `drag` sono riservate. Queste colonne non partecipano al loop generico di rendering celle ma sono gestite separatamente dal componente.

**select** — presente quando la modalità di selezione è `single` o `multiple`. Mostra il controllo di selezione (checkbox o pulsante radio). Non mostra dati.

**expand** — presente quando l'espansione è abilitata. Mostra il pulsante per aprire o chiudere la riga espansa. È sempre posizionata come ultima colonna.

**drag** — presente quando il riordinamento è abilitato con la modalità handle. Mostra l'area di presa per il trascinamento.

---

## Ordine delle colonne nel rendering

Le colonne sono rese nel seguente ordine fisso, indipendentemente dall'ordine in cui appaiono nella definizione:

```
drag (se presente) → select (se presente) → colonne dati visibili (nell'ordine della definizione) → expand (se presente)
```

---

## Comportamenti interni

### Reattività ai dati

Quando i dati in ingresso cambiano, il componente ricostruisce il dataset interno e riapplica nell'ordine: ordinamento attivo, filtri attivi, valore di ricerca corrente, collegamento al paginatore.

### Ricerca globale

La ricerca esegue una scansione ricorsiva di ogni riga: scende negli oggetti annidati e negli array, confrontando ogni valore stringa o numerico col termine cercato (case-insensitive). Include anche i valori prodotti dalle funzioni di trasformazione delle colonne. Le chiavi indicate in `excludedKeys` vengono saltate.

### Filtraggio per colonna

I filtri attivi sono combinati in AND logico: una riga è visibile solo se soddisfa tutti i filtri contemporaneamente. Il confronto è case-insensitive. Le colonne delegate al server non contribuiscono al filtraggio client-side.

### Espansione

Un solo elemento alla volta può essere espanso. Cliccare il pulsante di una riga già aperta la chiude. L'animazione di apertura e chiusura deve essere fluida (transizione sull'altezza). L'evento `rowExpanded` viene emesso solo all'apertura.

### Selezione — casi limite

Il toggle "seleziona tutto" agisce solo sulle righe effettivamente selezionabili: esclude le righe bloccate e quelle disabilitate dalla funzione `rowDisabled`. L'array emesso da `selectionChange` è sempre pulito da valori nulli o non definiti.

---

## Testi e traduzioni

Il componente non contiene testi hardcoded. Tutti i testi visibili vengono passati dall'esterno tramite un oggetto di etichette. Se un'etichetta non viene fornita, il componente usa un valore di default neutro.

Testi da esternalizzare: messaggio stato vuoto, etichetta pulsante gestione colonne, testi dei pulsanti Applica e Reset nel pannello colonne, testo del contatore colonne visibili (con segnaposto per il numero), testi descrittivi per i controlli di selezione (usati dagli screen reader), testo descrittivo per il pulsante espandi, tutte le etichette del paginatore (prima pagina, pagina precedente, pagina successiva, ultima pagina, elementi per pagina, formato del range es. "Pagina 1 di 5").

---

## Accessibilità

I controlli di selezione e il pulsante di espansione devono avere un testo descrittivo per gli screen reader, ricavato dall'oggetto etichette. Le righe non selezionabili devono essere visivamente distinguibili. L'intestazione sticky non deve alterare l'ordine di navigazione da tastiera. Il drag handle deve essere raggiungibile da tastiera.

---

## Layout

Il componente si struttura dall'alto verso il basso nel seguente ordine:

1. **Indicatore di caricamento** — mostrato sopra la tabella senza nasconderla, visibile quando il chiamante segnala un'operazione in corso.
2. **Pulsante gestione colonne** — visibile solo se la funzionalità è abilitata. Apre il pannello di gestione.
3. **Tabella** — contiene l'intestazione sticky, la riga dei filtri (se la modalità è `column`), le righe dati con le eventuali righe espanse, e la riga di stato vuoto a larghezza piena.
4. **Footer paginatore** — visibile solo se la paginazione è abilitata. A sinistra uno spazio per contenuti aggiuntivi iniettati dal chiamante (pulsanti di esportazione, contatori, azioni bulk); a destra il paginatore.

---

## Checklist implementativa

- Il componente non conosce la forma degli oggetti ricevuti in `data`
- La definizione delle colonne è l'unico contratto con il chiamante
- Ordinamento, filtro e paginazione client-side funzionano senza configurazione aggiuntiva
- Le modalità di ricerca `global` e `column` sono mutuamente esclusive
- Il filtraggio delegato al server emette l'evento senza alterare i dati
- La funzione di confronto è personalizzabile per dataset ricaricati con riferimenti diversi
- Le righe bloccate sono visivamente selezionate con controllo disabilitato
- Il pannello gestione colonne è transazionale: le modifiche si applicano solo alla conferma
- Il riordinamento emette l'evento ma non muta i dati
- L'espansione è accordion: una sola riga aperta alla volta
- Nessun testo è hardcoded nel componente
- L'indicatore di caricamento non nasconde la tabella
- La riga di stato vuoto occupa tutta la larghezza della tabella
- L'ordine di rendering delle colonne rispetta: drag → select → dati → expand
