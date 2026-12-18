# AI SEOBENCH

🌐 **Lingua:** [English](README.md) | Italiano

---

Dashboard interattiva (HTML + JS) per visualizzare `dati.json` con Chart.js, basata sul **metodo Mosna-Scarpetta** per il benchmarking degli LLM.

L'analisi deriva dal progetto "Clusterizza e misura" (`https://github.com/Search-Foundry/aicategorizer`).

## Requisiti

- Qualsiasi browser moderno (Chrome/Edge/Firefox/Safari)
- Opzionale: un semplice server statico locale. È utile solo se vuoi l'auto-caricamento di `dati.json` via `fetch`.

## Preview

la visualizzazione con i dati è disponibile a questa url:
https://search-foundry.github.io/AI-Seobench/



## Quick Start

1) Clona o scarica la repo.

2) Avvio rapido senza server (consigliato se vuoi solo visualizzare un JSON locale):

   - Apri il file `index.html` direttamente nel browser (doppio click).
   - Clicca su "Carica JSON" e seleziona `dati.json` (o un tuo JSON con lo stesso schema).

   Oppure, se preferisci l'auto-caricamento di `dati.json`:

   - Avvia un server statico nella cartella del progetto.
     - Con Python 3:

       ```bash
       cd dashboard_interattiva
       python3 -m http.server 8000
       ```

     - Oppure usa un'estensione tipo "Live Server" di VS Code.

   - Apri `http://localhost:8000/index.html`

3) La pagina mostra tre grafici con filtri per azienda/modello:

   - Matching (True/False) — barre orizzontali impilate
   - Potenziale vs Costo — scatter con loghi ufficiali per i principali vendor
   - Similarità media — barre orizzontali ordinate
   - Variazione Normalizzata (Std Dev) — barre flottanti centrate

## Funzionalità Interattive

- **Filtro Rapido:** Clicca su un punto (o logo) nel grafico "Potenziale vs Costo" per disabilitare istantaneamente quel modello e aggiornare tutte le viste.
- **Highlight Aziendale:** Clicca su "Highlight" accanto al nome di un'azienda o clicca su un'azienda nella legenda per far pulsare tutti i suoi modelli in tutti i grafici.
- **Loghi Ufficiali:** Le principali aziende (OpenAI, Google, Anthropic, Mistral, DeepSeek) sono rappresentate dai loro loghi ufficiali per un riconoscimento visivo immediato.
- **Dimensionamento Dinamico:** I grafici regolano automaticamente la loro altezza in base al numero di modelli selezionati per garantire che tutte le etichette siano leggibili.

## Struttura del Progetto

Il progetto è stato rifattorizzato in una struttura modulare per una migliore manutenibilità:

- `js/config.js`: Costanti di configurazione, colori e mappatura dei loghi.
- `js/state.js`: Gestione dello stato globale e riferimenti al DOM.
- `js/utils.js`: Funzioni di utilità per colori, raggruppamento e disegno su canvas.
- `js/ui.js`: Logica dell'interfaccia utente (filtri, tab, highlight).
- `js/charts.js`: Logica di Chart.js, plugin e costruzione dei grafici.
- `js/app.js`: Punto di ingresso principale e caricamento dei dati.

La dashboard rimane pienamente compatibile con l'apertura diretta del file (`file://`) poiché utilizza il caricamento standard degli script invece dei moduli ES6 per evitare le restrizioni CORS.

## Aggiornare i dati

- Sostituisci il file `dati.json` mantenendo la struttura attesa dalla pagina.
- Se l'auto-caricamento fallisce o non usi un server, usa il caricamento manuale: pulsante "Carica JSON".

## Cambio del giudice di valutazione (18/12/2026)

I punteggi di similarità (`similarita_media`, `deviazione_std`, `potenziale`) sono assegnati da un LLM giudice che valuta le classificazioni errate rispetto alla ground truth.
`inception/mercury-2`, il giudice usato finora, è stato dismesso: **i modelli aggiunti dal 18/12/2026 sono valutati da `openai/gpt-6-luna`**. Le righe precedenti mantengono i punteggi di mercury-2.

Prima del cambio, le 46 coppie già valutate da mercury-2 sono state rivalutate da gpt-6-luna e le 7 run più recenti ricalcolate: `similarita_media` varia da −0,04 a +0,23 punti (+0,97 nel caso peggiore), entro la normale fluttuazione tra run (~1%). I conteggi di match esatti (`true`, `false`, `percent_true`) non dipendono dal giudice.
Avvertenza: differenze di pochi decimi tra modelli valutati da giudici diversi non vanno lette come una classifica.

## Storico dei controlli

Cronologia delle verifiche (re-check) eseguite su versioni/iterazioni di modelli già presenti nel dataset. Questi controlli **non** aggiornano `dati.json` quando le variazioni rientrano nella fluttuazione normale (~1%);
il run archiviato viene mantenuto come riferimento.

| Data | Identificativo modello | Riferimento in `dati.json` | Esito |
|---|---|---|---|
| 2026-08-02 | `deepseek/deepseek-v4-flash-0731` | DEEPSEEK 4 FLASH | Sostanzialmente simile al run archiviato, fluttuazione dell'~1%. Dati non aggiornati. |
| 2026-12-18 | `mistralai/mistral-5-flash` (reasoning high) | MISTRAL 5 FLASH (low) | similarita_media 96,33 vs 96,05 (low); ~2,4× token di reasoning, nessun guadagno oltre la fluttuazione dell'~1%. Una seconda run low ha dato 96,40. Dati non aggiornati. |
| 2026-12-18 | `mistralai/mistral-5-nano` (reasoning high) | MISTRAL 5 NANO (low) | similarita_media 95,77 vs 96,18 (low); ~3,9× token di reasoning, leggermente peggiore (più errori di categoria). Una seconda run low ha dato 96,38. Dati non aggiornati. |

## Formato dati (minimo indispensabile)

La dashboard si aspetta oggetti con questi campi:

- `modello` — nome del modello
- `azienda` — vendor/azienda del modello
- `costo_euro` — costo in euro (usato come asse Y nello scatter)
- `true` — conteggio risposte corrette/positive
- `false` — conteggio risposte errate/negative
- `total_query` — numero totale di query
- `percent_true` — percentuale di `true` su `total_query`
- `similarita_media` — similarità media (0–100)
- `deviazione_std` — deviazione standard della similarità
- `potenziale` — punteggio potenziale (usato come asse X nello scatter)

Nota: eventuali colonne extra vengono ignorate. Righe completamente vuote vengono scartate.

## Troubleshooting veloce

- Apri via `file://` e non vedi dati? Usa "Carica JSON" per selezionare il file.
- Vuoi evitare di selezionare manualmente il file ad ogni avvio? Usa un server locale come indicato sopra.
- Etichette che non si vedono? I grafici gestiscono l'altezza dinamicamente e non saltano più i tick; assicurati che il container non sia limitato da CSS esterno.

## ✍️ Crediti

![Search Foundry](screenshots/SearchFoundryLogo.svg)

- Ideato e curato da **Martino Mosna** e [Andrea Scarpetta](https://www.andreascarpetta.it), parte del collettivo [Search Foundry](https://www.searchfoundry.pro)
- Il **metodo Mosna-Scarpetta** valuta le prestazioni degli LLM nel clustering e nella categorizzazione per applicazioni SEO.

## Licenza

Questo progetto è distribuito con licenza [MIT](LICENSE).

---
© 2026 Martino Mosna e Andrea Scarpetta — Search Foundry

Made with ❤️ and 🤖

Questo progetto è rilasciato a scopo didattico e sperimentale.

Se ti è stato utile, lascia una ⭐️ su GitHub!
