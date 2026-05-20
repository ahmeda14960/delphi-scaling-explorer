# Cross-dataset scaling explorer (Cautious AdamC recipe)

**[Open the live notebook →](https://ahmeda14960.github.io/delphi-scaling-explorer/)**

> ⚠️ **Correction (2026-05-20)**: an earlier version of this README and the notebook itself implied these runs use the **Delphi** recipe. That was wrong. The runs are from the `exp2166` Cautious AdamC suite — Will Held's *first-attempt* recipe that diverged at 1e23 in the Delphi blog. The mapping is in `experiments/isoflop_sweep.py:MARIN_SCALING_SUITES`: both the `nemotron` and `common_pile_feistel` suites map to `c_adamc_heuristic`, not `completed_adamh_heuristic` (Delphi v5).

A marimo notebook (Python in your browser via Pyodide) that recreates the IsoFLOP-parabola / scaling-law methodology used in [Will Held's Delphi blog post](https://openathena.ai/blog/delphi/), applied to the raw Marin GCS data for the **Cautious AdamC** suite. Common Pile (`comma`) vs Nemotron-CC, evaluated on Paloma macro loss.

## What's plotted

1. **IsoFLOP parabolas** per compute budget
2. **Compute-optimal power-law fit** with extrapolation
3. **Cross-dataset Paloma comparison** — same recipe, two data mixtures
4. **Held-out 1e21 validation** for both mixtures
5. **Gap evolution** + asymptotic gap calculation
6. **Compute-optimal (N, T) trajectories**
7. **Interactive per-bucket parabola drilldown** (dropdown)
8. **Held-out residuals table**

## What this is (and isn't)

- ✅ **Is**: an apples-to-apples cross-dataset comparison under the same recipe (Cautious AdamC). Relative dataset gap is fair.
- ❌ **Is not**: a test of the Delphi v5 (`completed_adamh`) recipe on a new dataset. No Common Pile run on v5 exists.

## How it works

- Single WebAssembly-powered HTML (~27 MB total — Pyodide runtime + marimo + plotly + pandas)
- All scaling-law data (Nemotron IsoFLOP parquet, analysis JSONs, 27 completed-run Paloma evals) is **embedded directly in the notebook** as a 9 KB compressed base64 blob
- All Python runs in your browser; nothing leaves your machine

## Caveats

- Recipe is `exp2166` Cautious AdamC, **not** the blog's final Delphi v5 (`completed_adamh`)
- 1 seed per held-out point (blog used 3 at 1e21 for variance)
- Common Pile ladder stops at 1e21 — "I only ran one set with Comma" (Will)
- Per-bucket runs are the recipe's *prescribed* compute-optimal point, not the empirical parabola minimum

## What it would take to do the actual Delphi v5 cross-dataset comparison

A new suite registered in `experiments/isoflop_sweep.py`:

```python
"common_pile_completed_adamh": completed_adamh_heuristic.create_isoflop_sweep_steps(
    tokenized=comma_main_mixture(),
    experiment_name="adamh_scaling_v6_comma",
    ...
)
```

Then run the IsoFLOP grid + held-out validation on Common Pile under Delphi v5.

## Run locally

```bash
git clone https://github.com/ahmeda14960/delphi-scaling-explorer
cd delphi-scaling-explorer
python -m http.server 8000
# open http://localhost:8000
```

## Acknowledgements

- IsoFLOP runs by Will Held / Marin team
- Data hosted on Marin's GCS buckets (Stanford TRC)
- This notebook is an independent analysis using publicly readable data
