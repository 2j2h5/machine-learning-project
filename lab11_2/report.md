# Lab 11-2 Report — 20201068 이지호

## 1. What I did

I filled the four TODO blocks as their docstrings specify; the one addition is that `verify_artifact` reports an unreadable or non-object manifest as a problem instead of raising. `results.json` comes from a clean Python 3.10.21 venv built only from `requirements.txt` (pandas 2.3.3); a second run on Python 3.14.7 / pandas 3.0.6 gave the same `payload_sha256` and `combined_digest`, and only `manifest_sha256` changed, because the environment pins are inside it. In Figure 3 the stages that never ran are drawn at the length the same stage took in the release run.

## 2. Results

**Table 1. What the pipeline produced and what the extra workers bought.** `digests_match = 1`: the 1-, 2- and 4-worker runs returned byte-identical output, so the timing rows compare the same job and are worth reading.

| Quantity | Value | Key in `results.json` |
|----------|-------|-----------------------|
| shards, rows | 240, 4,067,454 | `n_shards`, `total_rows` |
| release pipeline: stages run, all passed | 5 of 5, yes | `release_stages_run`, `release_ok` |
| downstream pipeline: stage it stopped at, stages skipped | `verify_artifact`, 2 | `downstream_failed_stage`, `downstream_stages_skipped` |
| payload hash | `1d4d6af70d1a…` (15,592 bytes) | `payload_sha256` |
| tampered copy detected, environment drift reported | yes (1 problem), 1 problem (pandas) | `tamper_detected`, `env_drift_problems` |
| same answer at 1, 2 and 4 workers | yes, `3cf1fbbb7b32…` | `digests_match`, `combined_digest` |
| retry check | idempotent; shards 6, 28, 70, 163, 189 | `idempotent`, `probe_shard_ids` |
| wall clock at 1, 2, 4 workers (s) | 2.292, 1.682, 1.017 | `seconds_1`, `seconds_2`, `seconds_4` |
| speedup and efficiency at 4 workers | 2.25×, 0.56 | `speedup_4`, `efficiency_4` |

## 3. Figures

<img src="../submissions/lab11_2/figures/figure1.png" class="wide">

**Figure 1. Work per shard and the partition boundaries.** At 4 workers partition 0 holds the 60 largest shards and 37.7% of all rows, three times partition 3's 12.8%, so P0 finishes last and sets the job's wall clock.

<img src="../submissions/lab11_2/figures/figure2.png" class="mid">

**Figure 2. Measured speedup against the ideal line.** The measured curve leaves y = x already at 2 workers and stays just under the heaviest-partition ceiling (1.50 at 2, 2.65 at 4 workers), at 91% and 83% of it. Values are from the notebook's own run (1.37×, 2.20×); the run behind Table 1 gave 1.36× and 2.25×.

<img src="../submissions/lab11_2/figures/figure3.png" class="wide">

**Figure 3. The two pipelines, stage by stage.** The downstream pipeline failed at `verify_artifact` after 0.37 ms because the pandas pin had drifted; `run_job` (~1,041 ms) and `smoke_test` (~0.3 ms), drawn as dashed outlines, never ran.

## 4. Interpretation

The answer is identical at 1, 2 and 4 workers (Table 1) because each fingerprint depends only on its own shard, the partitions are contiguous slices of the manifest, and `map_partitions` concatenates results in partition-index order rather than completion order. The output is the same list in the same order, so its digest is the same. The wall clock is set by the slowest partition and by process start-up, and neither touches the output.

Figure 2 leaves the ideal line already at 2 workers. The cause is visible in Figure 1: the manifest is sorted largest first, so a contiguous split gives partition 0 the biggest shards, 66.5% of the work at 2 workers and 37.7% at 4. The job cannot finish before P0 does, which caps speedup at 1/0.665 = 1.50 and 1/0.377 = 2.65. My measured 1.36× and 2.25× are 91% and 85% of those ceilings, and the ceiling accounts for about 77% of the gap to ideal at both counts (at 4 workers, 4 − 2.65 = 1.35 of 4 − 2.25 = 1.75). The rest is overhead the 1-worker baseline never pays: each worker is started with `spawn` and re-imports the module, and every partition is pickled out and back. Efficiency falls from 0.68 to 0.56 as a result.

Verifying first is what made the downstream pipeline cheap. In my release run `run_job` took 1,041 ms of the pipeline's 1,054 ms, while the downstream pipeline stopped after 0.6 ms in total (0.4 ms in `verify_artifact`). It avoided ~1,042 ms of `run_job` and `smoke_test`, over 99.9% of the release pipeline's time; at real scale that stage is the hour of compute and the check still costs milliseconds.

The manifest lets the other team check what a bare `eval_run.json` cannot: that the bytes are the ones that were built (`payload_sha256`, `n_bytes`; one flipped bit gave a "payload hash mismatch"), which dataset produced them (`dataset_sha256`, `n_shards`, `total_rows`), which pins built them (the drifted pandas gave one problem naming both versions), and that none of this was edited afterwards (`manifest_sha256` covers the five other keys). A bare output file would have loaded without complaint in every one of these cases.

## 5. Limitations

The timings are single runs on one Windows laptop (12 logical CPUs) with other programs open. Two runs of the same code gave 2.25× and 2.20× at 4 workers, so without repeated runs I cannot separate start-up cost from noise in the last 15% gap. The ceiling argument also assumes cost is proportional to rows, which holds here by construction (one SHA-256 per row) but not for a real evaluation with I/O, where read time could make a different partition the slowest.

## AI & external-code usage

| Tool / Source | Part used for | What I modified & verified myself |
|---------------|---------------|-----------------------------------|
| Claude Code (Claude Opus 5.5) | Implementing the four TODO blocks in `src/lab11_2.py`; the three plot cells in the notebook; drafting this report and `README.md` | Ran the 6 public tests on Python 3.10.21 and 3.14.7 (all pass); checked edge cases by hand (edited manifest, missing key, missing files, empty pipeline); re-ran `src/lab11_2.py` end to end; ran `check_submission.py` on the zip |
