# Lab 11-1 — 20201068 이지호

Model deployment and inference: the delivery-delay model (StandardScaler + LogisticRegression)
shipped as one artifact and served with FastAPI.

## Reproduce

Put this `src/` folder into the lab folder, so that `data/delivery_orders.csv`, `tests/` and
`requirements.txt` sit next to it. Run everything from the lab folder:

```bash
pip install -r requirements.txt
python src/lab11_1.py            # writes artifacts/delivery_model.joblib and results.json (~5 s)
python -m pytest tests/ -q       # 6 public tests
uvicorn app:app --app-dir src --port 8000   # then open http://127.0.0.1:8000/
```

## What to know

- Seed 42 makes every metric in `results.json` deterministic **except** the latency and
  throughput fields listed in `NONDETERMINISTIC_METRICS`. Those change from run to run; between two
  of my runs, p95 latency ranged from 4.6 to 8.5 ms.
- Figures 1 and 2 in `report.pdf` come from `notebooks/lab11_1_visualization.ipynb`, which is not
  submitted. Its benchmark is a separate run from `results.json`, so the latency values on Figure 1
  differ slightly from Table 1.
- Figure 3 is a screenshot of the running service, taken with headless Microsoft Edge driven by
  Playwright. Playwright is not needed to reproduce any result.
- Tested on Windows 11 with Python 3.10.21: numpy 1.26.4, scipy 1.14.1, scikit-learn 1.7.2,
  pandas 2.3.3, fastapi 0.149.0, uvicorn 0.54.0, joblib 1.6.0.
- The only file changed is `src/lab11_1.py`, inside the TODO blocks and the student id/name lines.
  `src/app.py` is unchanged.
