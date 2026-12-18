# AI SEOBENCH

🌐 **Language:** English | [Italiano](readme.it.md)

---

> **📝 Note — 19 May 2026:** During the last test with Gemini 3.5 Flash, I started noticing a severe slowdown of the control model (GPT-4 Mini). To accelerate the process I switched to GPT-5 Mini, but it has a problem: reasoning cannot be easily disabled. I'll probably need to modify the code to disable it parametrically. It's strange that GPT-4 Mini's speed dropped to less than 10 tokens per second anyway.

Interactive dashboard (HTML + JS) to visualize `dati.json` with Chart.js, based on the **Mosna-Scarpetta method** for LLM benchmarking.

The analysis comes from the "Clusterizza e misura" project (`https://github.com/Search-Foundry/aicategorizer`).

## Requirements

- Any modern browser (Chrome/Edge/Firefox/Safari)
- Optional: a simple local static server. Only useful if you want auto-loading of `dati.json` via `fetch`.

## Preview

The visualization with data is available at this URL:
https://search-foundry.github.io/AI-Seobench/

## Quick Start

1) Clone or download the repo.

2) Quick start without a server (recommended if you just want to view a local JSON):

   - Open the `index.html` file directly in the browser (double click).
   - Click on "Load JSON" and select `dati.json` (or your own JSON with the same schema).

   Alternatively, if you prefer auto-loading of `dati.json`:

   - Start a static server in the project folder.
     - With Python 3:

       ```bash
       cd dashboard_interattiva
       python3 -m http.server 8000
       ```

     - Or use an extension like "Live Server" in VS Code.

   - Open `http://localhost:8000/index.html`

3) The page shows three charts with filters for company/model:

   - Matching (True/False) — stacked horizontal bars
   - Potential vs Cost — scatter with official logos for top vendors
   - Average Similarity — sorted horizontal bars
   - Normalized Variation (Std Dev) — centered floating bars

## Interactive Features

- **Quick Filter:** Click on a point (or logo) in the "Potential vs Cost" chart to instantly disable that model and update all views.
- **Company Highlighting:** Click "Highlight" next to a company name or click a company in the legend to make all its models pulse across all charts.
- **Official Logos:** Top companies (OpenAI, Google, Anthropic, Mistral, DeepSeek) are represented by their official logos for better visual recognition.
- **Dynamic Sizing:** Charts automatically adjust their height based on the number of selected models to ensure all labels are readable.

## Project Structure

The project has been refactored into a modular structure for better maintainability:

- `js/config.js`: Configuration constants, colors, and logo mappings.
- `js/state.js`: Global state management and DOM references.
- `js/utils.js`: Helper functions for colors, grouping, and canvas drawing.
- `js/ui.js`: UI logic (filters, tabs, highlighting).
- `js/charts.js`: Chart.js logic, plugins, and chart building.
- `js/app.js`: Main entry point and data loading.

The dashboard remains fully compatible with direct file opening (`file://`) as it uses standard script loading instead of ES modules to avoid CORS restrictions.

## Updating the data

- Replace the `dati.json` file while keeping the expected structure.
- If auto-loading fails or you're not using a server, use manual upload: "Load JSON" button.

## Evaluation judge change (2026-12-18)

Similarity scores (`similarita_media`, `deviazione_std`, `potenziale`) are assigned by an LLM judge that rates wrong classifications against the ground truth.
`inception/mercury-2`, the judge used so far, has been retired, so **models added from 2026-12-18 on are scored by `openai/gpt-6-luna`**. Rows added before that date keep their mercury-2 scores.

Before switching, the 46 pairs previously scored by mercury-2 were re-scored by gpt-6-luna and the 7 most recent runs were recomputed: `similarita_media` moved by −0.04 to +0.23 points (+0.97 in the worst case), within the normal ~1% run-to-run fluctuation. Exact-match counts (`true`, `false`, `percent_true`) do not depend on the judge.
Caveat: differences of a few tenths of a point between models scored by different judges should not be read as a ranking.

## Verification log

History of re-checks run on versions/iterations of models already present in the dataset. These checks do **not** update `dati.json` when variations are within normal fluctuation (~1%);
the archived run is kept as the reference.

| Date | Model identifier | Reference in `dati.json` | Outcome |
|---|---|---|---|
| 2026-08-02 | `deepseek/deepseek-v4-flash-0731` | DEEPSEEK 4 FLASH | Substantially similar to the archived run, ~1% fluctuation. Data not updated. |
| 2026-12-18 | `mistralai/mistral-5-flash` (reasoning high) | MISTRAL 5 FLASH (low) | similarita_media 96.33 vs 96.05 (low); ~2.4× reasoning tokens, no gain within ~1% fluctuation. A second low run gave 96.40. Data not updated. |
| 2026-12-18 | `mistralai/mistral-5-nano` (reasoning high) | MISTRAL 5 NANO (low) | similarita_media 95.77 vs 96.18 (low); ~3.9× reasoning tokens, slightly worse (more category errors). A second low run gave 96.38. Data not updated. |

## Data format (minimum required)

The dashboard expects objects with these fields:

- `modello` — model name
- `azienda` — model vendor/company
- `costo_euro` — cost in euros (used as Y axis in scatter)
- `true` — count of correct/positive responses
- `false` — count of wrong/negative responses
- `total_query` — total number of queries
- `percent_true` — percentage of `true` over `total_query`
- `similarita_media` — average similarity (0–100)
- `deviazione_std` — standard deviation of similarity
- `potenziale` — potential score (used as X axis in scatter)

Note: extra columns are ignored. Completely empty rows are discarded.

## Quick Troubleshooting

- Opening via `file://` and not seeing data? Use "Load JSON" to select the file.
- Want to avoid manually selecting the file at each startup? Use a local server as indicated above.
- Labels not visible? Charts dynamically manage height and no longer skip ticks; make sure the container is not limited by external CSS.

## ✍️ Credits

![Search Foundry](screenshots/SearchFoundryLogo.svg)

- Conceived and curated by **Martino Mosna** & [Andrea Scarpetta](https://www.andreascarpetta.it), part of the [Search Foundry](https://www.searchfoundry.pro) collective
- The **Mosna-Scarpetta method** benchmarks LLM clustering and categorization performance for SEO applications.

## License

This project is distributed under the [MIT](LICENSE) license.

---
© 2026 Martino Mosna & Andrea Scarpetta — Search Foundry

Made with ❤️ and 🤖

This project is released for educational and experimental purposes.

If you found it useful, leave a ⭐️ on GitHub!
