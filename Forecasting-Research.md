# Forecasting Research

Two CLI operations added for forecasting experiments. Both need the `v3` extra
(`pyarrow`, `datasets`), write versioned manifests and quality reports through
`artifacts.py`, and on failure write evidence with `status: incomplete` and the
reason instead of a partial result. The Spikenaut experiment repository owns the
workload generator, SNN readout training, baselines and comparison report; this
repo only audits and prepares data.

## audit-v3

`spikenaut-etl audit-v3 --input <dataset checkout> --output <audit dir>`
(`audit_v3.audit_v3`, `AUDIT_VERSION = "1.0.0"`).

- Reads the historical `train` / `validation` / `test` state, outcome and action
  shards **read-only**; the output directory may not overlap the source tree.
- **Fails closed** on structural corruption: duplicate join keys, mismatched
  state/outcome joins, or an episode appearing in more than one split. An
  incomplete report and manifest are still written.
- Writes the additive `v3-forecast-eligible-v1` view. It keeps published splits,
  episode and step IDs, source row indices, null timestamps / rewards / actions,
  and source hashes.
- Required forecasting fields are `gpu_temp_c`, `power_w`, `sm_clock_mhz` and
  `mem_clock_mhz`. A missing, non-finite or suspicious zero value in any of them
  excludes every affected window. Temperature targets must sit exactly
  `HORIZON_SAMPLES = 64` original samples ahead; samples are never converted to
  seconds and index gaps are never closed.
- Other numeric sensor columns are audited (distributions, missing values)
  without treating legitimate zeros or absent sensors as corruption.
- Outputs: the eligible view, `exclusions.parquet` (every excluded source key and
  its reasons), `audit-report.json`, and `manifest.json`. The published test split
  is not rebalanced.

### Pilot result (2026-09-20)

From `docs/historical-pilot-2026-09-20.md`, run against dataset commit `74acdd0`:

| Split | Source rows | Eligible rows | Excluded rows |
|---|---:|---:|---:|
| train | 569,344 | 559,829 | 9,515 |
| validation | 118,784 | 116,928 | 1,856 |
| test | 117,653 | 103,864 | 13,789 |

All joins and split-membership checks passed (139/29/29 episodes, no overlap).
The test split has 11,997 zero-temperature readings (train has 13). Suspicious zeros
exclude the affected windows, and the audit reports this rather than rebalancing.

## prepare-anticipation

`spikenaut-etl prepare-anticipation --input <campaign.json> --output <dir>`
(`anticipation.prepare_campaign`, schema `anticipation-prepared-v1`).

The campaign JSON lists `sessions` (each with `session_id`, `split`, `seed`, and
collector-directory `path`) and a positive `min_examples_per_session`. Each
session must be a finished gaming-telemetry capture whose `session_manifest.json`
shows zero unclean restarts and zero Parquet write failures, 100 ms polling, workload class
`ai-compute`, and persisted row counts that match the declared ones.

```mermaid
flowchart TD
    C[campaign.json] --> M{"session_manifest.json checks"}
    M -- fail --> INC["status: incomplete<br/>with reasons"]
    M -- pass --> F["100 ms causal frames<br/>source age <= 200 ms"]
    F --> E["examples: history 0.5/1/2/5 s<br/>targets +1 s and +5 s"]
    E --> N["normalise on train sessions only"]
    N --> Q{"every session >= min_examples_per_session?"}
    Q -- yes --> P["prepared.json + quality-report.json + manifest.json"]
    Q -- no --> INC
```

- **Frames:** `FRAME_INTERVAL_MS = 100`; observations older than 200 ms are
  rejected, history never crosses a gap or a session, and a clock reversal fails
  the session instead of being reordered.
- **Targets:** temperature and power deltas at +1 s and +5 s, using the first real
  observation at or after the offset with at most 100 ms lateness. A missing or
  invalid future observation drops the example (`target_missing`, `target_late`,
  `target_invalid` in the rejection counts).
- **Features (`anticipation-observed-gpu-v1`):** VRAM used (MiB), GPU power (W),
  GPU temperature (C), graphics clock (MHz), memory clock (MHz). VRAM occupancy is
  not treated as utilisation and graphics clock is not treated as SM clock.
- **Normalisation:** means and standard deviations come from training sessions
  only; a constant scale is recorded and replaced with 1. The quality report
  includes rejection rates and held-out values outside the training range.

Sources: [src/spikenaut_etl/audit_v3.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/audit_v3.py), [src/spikenaut_etl/anticipation.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/anticipation.py), [src/spikenaut_etl/artifacts.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/artifacts.py), [docs/historical-pilot-2026-09-20.md](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/docs/historical-pilot-2026-09-20.md), [README.md](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/README.md)
