# Delphi scaling explorer

**[Open the live notebook →](https://ahmeda14960.github.io/delphi-scaling-explorer/)**

A marimo notebook (Python in your browser via Pyodide) that recreates Will Held's [Delphi scaling-law plots](https://openathena.ai/blog/delphi/) from the raw Marin GCS data, then extends the analysis to compare Common Pile (`comma`) vs Nemotron-CC.

## What's plotted

1. **IsoFLOP parabolas** per compute budget (the left panel of every Delphi "ladder" figure)
2. **Compute-optimal power-law fit** with extrapolation (the right panel)
3. **Cross-dataset Paloma comparison** — same methodology, two data mixtures
4. **Held-out 1e21 validation** for both mixtures
5. **Gap evolution** + asymptotic gap calculation
6. **Compute-optimal (N, T) trajectories**
7. **Interactive per-bucket parabola drilldown** (dropdown)
8. **Held-out residuals table**

## How it works

- The notebook is exported as a single WebAssembly-powered HTML file (~27 MB total, dominated by the Pyodide runtime + marimo's frontend bundle)
- All scaling-law data (Nemotron IsoFLOP parquet, analysis JSONs, 27 completed-run Paloma eval files) is **embedded directly in the notebook** as a compressed base64 blob — no external fetches needed
- All Python execution happens in your browser; nothing is sent to a server

## Caveats

- Recipe is `exp2166` (intermediate), not the blog's final Delphi v5 (`completed_adamh`)
- 1 seed per held-out point (blog used 3 at 1e21 for variance)
- Common Pile ladder stops at 1e21 — "not enough compute for the bigger end on both datasets" (Will)
- Per-bucket runs are the recipe's *prescribed* compute-optimal point, not the empirical parabola minimum across the full grid

## Run locally

```bash
git clone https://github.com/ahmeda14960/delphi-scaling-explorer
cd delphi-scaling-explorer
python -m http.server 8000
# open http://localhost:8000
```

## Acknowledgements

- Delphi recipe + IsoFLOP runs by Will Held / Marin team
- Data hosted on Marin's GCS buckets (Stanford TRC)
- This notebook is an independent analysis using publicly readable data
