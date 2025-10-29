
# Event-Risk Call-List — Prototype (English)

## Purpose (plain language)
- This small Python prototype creates an anonymized, segment-level "call list" recommending which customer segments to contact around macro or FX events. It reads an event calendar, estimates how large the market move might be, checks whether historical surprises bias the consensus, and writes short, actionable recommendations (for example: "Call EUR exporters with exposures 20–50m around instrument X..."). The tool produces segment-level advice only and does not expose client-identifying data.

## What it does (v0)
- Loads an event calendar (use `data/events_sample.csv` or supply your own CSV).
- Estimates an Expected Move for each event (currently a simple High/Medium/Low heuristic).
- Computes a historical bias relative to consensus using `data/events_history_sample.csv` (median surprise vs. consensus).
- Produces anonymized recommendations at the segment level (no client PII).
- Writes results to `output/` as CSV and optionally XLSX.

## TODO / future enhancements
- Spot cone / probabilistic move distribution — a stub exists in `src/expmove.py`.
- Integration with market-data sources (e.g., LSEG workspace / RDP) for automatic FX history and calendar downloads.
- PDF output (e.g., weasyprint / reportlab) with a 2-page "Event Risk Radar".
- Live dashboard (e.g., Streamlit) with adjustable weights and live refresh.

## Project structure
```
project root/
  ├─ config/
  │   ├─ segments.json    # segment definitions used in anonymized recommendations
  │   └─ config.json      # global parameters (thresholds, clipping, output options)
  ├─ data/
  │   ├─ events_sample.csv         # sample upcoming events/calendar
  │   └─ events_history_sample.csv # sample historical consensus and actuals
  ├─ output/               # results saved here (.csv and .xlsx)
  ├─ src/
  │   ├─ __init__.py
  │   ├─ io_utils.py            # load/save helpers and CSV/XLSX utilities
  │   ├─ bias.py                # compute bias from historical surprises
  │   ├─ expmove.py             # expected-move logic (stub / heuristic)
  │   ├─ scoring.py             # scoring / prioritization logic
  │   └─ event_risk_calllist.py # orchestrates pipeline and creates call list
  ├─ main.py               # top-level runner / CLI wrapper
  └─ requirements.txt
```

## How to run (local)
1. Create a virtual environment and install dependencies:
```powershell
pip install -r requirements.txt
```
2. Run the program:
```powershell
python main.py
# or
python -m src.event_risk_calllist --events data/events_sample.csv --history data/events_history_sample.csv
```

## Input format (`events.csv`)
- Required columns: `Date, Time, Ccy, Event, Importance, Consensus, Prior, Prob_Event`
- `Consensus` and `Prior` may be percentages (e.g., `3.2%`). For rate decisions they can be textual (e.g., "Hold") — in that case the bias calculation is skipped for that row.
- `Prob_Event` is used for central bank meetings; if missing the program treats it as `1.0` by default.

## How bias is computed (summary)
- For each `(Ccy, Event)` pair, the code looks up historical rows in `data/events_history_sample.csv` that include numeric `Consensus` and `Actual` values.
- It computes the surprise per event as `(Actual - Consensus) / |Consensus|` and takes the median surprise across history for that pair.
- The median surprise is clipped to ±3 percentage points (configurable) and applied as a small correction to the consensus in textual recommendations.

## Files and responsibilities (what lives where)
- `main.py` — CLI entry point that parses arguments and triggers the main flow in `src/event_risk_calllist.py`.
- `src/event_risk_calllist.py` — Orchestrates the pipeline: reads inputs (via `io_utils`), computes expected moves and bias, scores events/segments, and writes outputs to `output/`.
- `src/io_utils.py` — Reading and writing CSV/XLSX files, parsing percentages and dates, and helper functions to normalize inputs.
- `src/bias.py` — Functions to compute historical surprise and return median bias per `(Ccy, Event)`; handles clipping and missing values.
- `src/expmove.py` — Expected-move logic. Currently a heuristic that assigns High/Medium/Low; planned to become probabilistic.
- `src/scoring.py` — Scoring and prioritization: combines importance, expected move, bias, and segment definitions to produce ranked recommendations.
- `config/config.json` — Global parameters: clipping thresholds, output options, and formatting.
- `config/segments.json` — Customer segment definitions used to map exposures into anonymized recommendations.
- `data/events_sample.csv` — Example event calendar (input).
- `data/events_history_sample.csv` — Example past events with `Consensus` and `Actual` for bias calculation.
- `output/` — Where generated `event_calllist.csv` and optional `.xlsx` files are saved.

## Notes and small suggestions
- The bias calculation expects numeric percentage `Consensus`/`Actual` values. If your dataset contains textual outcomes (e.g., "Hold"), add a parsing step or metadata flag to indicate non-numeric releases.
- For a faster dev loop, run `python -m src.event_risk_calllist --events data/events_sample.csv --history data/events_history_sample.csv` so the module imports work from the workspace root.
- Next small additions I can implement: unit tests for `src/bias.py` median calculation; a clearer CLI `--output` option; or a simple PDF exporter.

## Completion
- This English README replaces the original Polish version. It includes a plain-language goal, a concise feature list, where key files live, and how bias is computed. If you'd like, I can also add a separate `USAGE.md`, commit this change, or add a unit test for the bias calculation next.
