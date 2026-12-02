# Lab 11-2 — 20201068 이지호

## Reproduce `results.json`

`src/lab11_2.py` reads `../data/eval_shards.csv` relative to itself, so put it back into the
original lab folder:

```
lab11_2_cicd_distributed/
├── data/eval_shards.csv
├── requirements.txt
├── src/lab11_2.py        <- the submitted file
└── tests/test_public.py
```

Then, from `lab11_2_cicd_distributed/` with Python 3.10:

```bash
pip install -r requirements.txt
python src/lab11_2.py          # writes results.json and artifacts/eval_run{,.manifest}.json (~7 s)
python -m pytest tests/ -q     # 6 passed
```

No network, no GPU, no other setup. The seed is 42 and is set inside `main()`.

## What should match and what should not

- **Identical on any machine:** every metric except the ones below, including
  `payload_sha256` (`1d4d6af70d1a…`), `combined_digest` (`3cf1fbbb7b32…`), `probe_shard_ids`
  (`[6, 28, 70, 163, 189]`), `tamper_detected`, `env_drift_problems` and the pipeline outcomes.
- **Different from run to run:** `seconds_*`, `speedup_*`, `efficiency_*`, `best_n_workers`,
  `runtime_seconds` (the lab's `NONDETERMINISTIC_METRICS`).
- **Different unless Python / pandas / OS match mine:** `manifest_sha256`, because the
  environment pins are part of what it hashes.

## Environment that produced the submitted `results.json`

Windows 11, 12 logical CPUs, Python 3.10.21, pandas 2.3.3, numpy 2.2.6, matplotlib 3.10.9, in a
fresh virtual environment created from `requirements.txt` only. Also run on Python 3.14.7 /
pandas 3.0.6: the same `payload_sha256` and `combined_digest`, and a different `manifest_sha256`.

## Figures

Figures 1–3 in `report.pdf` come from `notebooks/lab11_2_visualization.ipynb` (not submitted).
After the steps above, start Jupyter from inside `notebooks/` and run all cells. They write
`fig1.png`, `fig2.png` and `fig3.png` there.
