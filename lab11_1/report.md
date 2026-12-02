# Lab 11-1 Report — 20201068 이지호

## 1. What I did

I implemented the four TODO blocks as specified. Two additions go beyond the docstrings. `validate_record` rejects a record that is not a JSON object. It also tests finiteness only on float values, so a huge JSON integer (e.g. 10^400) is rejected as out of range (400) instead of overflowing `np.isfinite` (500). Checks 3–5 each run over every feature before the next check starts, so the reported error always follows the documented order. Figure 3 was captured by driving headless Microsoft Edge (Playwright) against the running `uvicorn` server.

## 2. Results

**Table 1. What the service costs and whether it agrees with the notebook.** The skew row comes first because it decides whether any other row means anything. Served and offline labels agree on all 200 replayed validation records, so the latency and throughput numbers below measure the same model the notebook evaluated.

| Quantity | Value | Key in `results.json` |
|----------|-------|-----------------------|
| validation accuracy (offline) | 0.8071 | `val_accuracy` |
| served vs. offline label mismatches | 0 / 200 | `skew_mismatches` |
| labels that flip when raw values skip the scaler | 165 / 200 | `raw_input_label_changes` |
| latency p50 / p95 / mean (ms) | 4.10 / 8.45 / 4.78 | `latency_p50_ms`, `latency_p95_ms`, `latency_mean_ms` |
| throughput, single-row / batched (records per second) | 209 / 33,271 | `single_row_rps`, `batched_rps` |
| artifact size (MiB) | 0.0020 (2.0 KiB) | `artifact_mb` |

## 3. Figures

<img src="../submissions/lab11_1/figures/figure1.png" style="width:82%">

**Figure 1. Single-row request latency.** 1,000 single-row `POST /predict` calls (5 passes over 200 records) from the notebook run. The mean (4.14 ms) sits barely above p50 (4.05 ms) and below p95 (4.56 ms). Most callers see about 4 ms, but the slowest call took 64.4 ms, about 16× the median.

<img src="../submissions/lab11_1/figures/figure2.png" style="width:52%">

**Figure 2. Shipped preprocessing against raw input.** The same 200 validation records, scored with the shipped scaler (x) and with raw values fed straight to the model (y). Every point sits near raw P = 1, above the y = x line. The broken path always errs towards "late", and 165 labels flip.

<img src="../submissions/lab11_1/figures/figure3.png" style="width:58%">

**Figure 3. The running service.** The default form record (12.5 km, 3.2 kg, 4 items, queue 12, off-peak) sent from a browser to `uvicorn` on port 8000. It came back ON TIME with P(late) = 0.110414, artifact version `lab11_1-delivery-v1`, and a 52.6 ms round trip.

## 4. Interpretation

**Latency (Figure 1, Table 1).** In Figure 1, 38.5% of requests are slower than the 4.14 ms mean. One request in 20 is slower than 4.56 ms, and 10 of the 1,000 exceed p99, with the worst at 64 ms. The mean hides that tail. The `results.json` run (Table 1) shows the same effect more strongly: p95 is 8.45 ms, twice p50, and a few slow calls pull the mean 17% above the median. A caller should budget for p95, not the mean. The browser round trip in Figure 3 (52.6 ms) is more than ten times the in-process latency, because it adds a real TCP connection and the browser's fetch.

**Skew (Figure 2).** Take the first validation record (30.5 km, 0.96 kg, 4 items, queue 9, peak hour). The artifact's scaler has distance_km mean 11.91 and scale 6.99, and the model weight on distance_km is 1.306. Served, distance contributes 1.306 × 2.66 = +3.48 to the logit (total logit 2.59, P = 0.930). Raw, it contributes 1.306 × 30.5 = **+39.82**, so it is the feature whose raw value moves the logit most. The total raw logit becomes 46.27 and P ≈ 1.000. All five weights are positive and every raw value is ≥ 0, whereas standardised values can be negative. The raw path therefore pushes every logit upward: 100% of records get raw P(late) ≥ 0.5 against 17.5% served, and all 165 flips go from on-time to late.

**Throughput (Table 1).** Single-row requests cost 1/209 s = 4.785 ms each. Batched requests cost 1/33,271 s = 0.030 ms per record. The implied fixed cost is therefore about 4.75 ms per request: HTTP, JSON, routing, the DataFrame build and the sklearn call overhead. The marginal cost of one more record is only about 0.03 ms, so batching gives about 159× the throughput.

**Bad input.** `POST /predict` with `{"records":[{"distance_km":12.5,"weight_kg":"heavy","n_items":4,"queue_len":12,"is_peak_hour":0}]}` returned **400** `{"detail":"feature 'weight_kg' must be a number, got str 'heavy'"}`. A 500 would have returned only "Internal Server Error". The caller would not learn which field was wrong, or even that the fault was theirs, and might retry a request that can never succeed. The stack trace would reach only the server log.

## 5. Limitations

All latencies were measured in one process through `TestClient` on a single Windows laptop, with no network and no concurrent callers. Two runs of the same code gave p95 values of 4.56 ms (Figure 1) and 8.45 ms (Table 1), so the tail numbers are not stable enough to set a latency budget. That would need repeated runs under real concurrent load over a network. The schema also accepts only the min–max range of the data the model was built on. A realistic 46 km delivery is rejected with 400, which is safe but would need a deliberate policy in production.

## AI & external-code usage

| Tool / Source | Part used for | What I modified & verified myself |
|---------------|---------------|-----------------------------------|
| Claude Code (Anthropic, Claude Opus 5.5) | Wrote all four TODO blocks in `src/lab11_1.py`, the two notebook plot cells, a Playwright script for Figure 3, and drafts of this report and `README.md` | Ran the 6 public tests (all pass) and `python src/lab11_1.py` (Table 1). Checked edge cases (bool, None, NaN, inf, numeric string, 3.5 for an int feature, 10^400, shuffled keys, wrong body shape): each returns 400/422 or the same prediction. |
| Playwright (Microsoft, Python package) | Headless Edge screenshot of the running service (Figure 3) | Used only as a tool; not part of the submitted code |
