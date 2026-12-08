# Mozambique Cooperation Framework 2022–2026: money and evidence

An interactive dashboard on public UN INFO data for the United Nations Sustainable Development Cooperation Framework in Mozambique. It compares what the UN country team planned, funded and spent with the results data reported against the framework's indicators.

**Live page:** https://[USERNAME].github.io/[REPO]/

This is an independent analysis of public data. It is not an official United Nations product.

## Main findings

- $2.95 billion of work planned for 2022–2026, $2.70 billion funded (91.5%) and $1.71 billion spent.
- 45 of the 88 indicators have a value reported for 2025.
- None of the 29 outcome-level indicators has a 2025 value.
- Only 10 of the 88 indicators have any yearly target, so progress can't be judged year by year.

## Data

Source: UN INFO data explorer, Sub-Output and Indicator reports for Mozambique, downloaded 30 October 2026. The data is self-reported by UN entities.

| File | Contents |
|---|---|
| `data/sub_outputs.csv` | One row per piece of work (452): output code, status, agencies, and required, available and spent for each year 2022–2026 |
| `data/sub_output_details.csv` | Title, description, dates, locations, partners, SDGs and gender marker for each piece of work |
| `data/indicators.csv` | One row per indicator (88): level, output code, unit, baseline, yearly targets and reached values, responsible agencies |
| `data/outputs.csv` | The 14 outputs and the outcome each belongs to. Short names are the author's; the official wording is in `output_full` |

## Method

- The two UN INFO exports are joined on output code, the only field they share.
- Totals include every piece of work, including the 11 cancelled ones.
- Where a piece of work lists several agencies, its money is split equally between them, because the export does not say who spent what.
- An indicator counts as reported for a year when its "reached" value is filled in.
- Outcome-level indicators have no output link, so they are left out of the by-output view.
- A missing value may mean "not yet reported" or "not applicable". The export does not say which.

## Running it

The page is plain HTML and JavaScript using [d3](https://d3js.org). It reads the four CSV files in `data/`. To run it locally, serve the folder with any web server, for example `python -m http.server`, and open http://localhost:8000.

## Author

[AUTHOR NAME]. Built with d3.js and AI-assisted coding; all analysis checked by the author.
