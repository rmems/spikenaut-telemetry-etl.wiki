# Architecture

Pipeline flow: **ingest -> validate -> clean -> publish**. Two research operations
(`audit-v3` and `prepare-anticipation`) sit beside it and write their own audited
artifacts; see [Forecasting Research](Forecasting-Research).

```mermaid
flowchart LR
    RAW["Collector JSONL<br/>(Theseus-Quarry, gaming-telemetry)"] --> ING[ingest.py]
    ING --> VAL{"validate.py gates"}
    VAL -- all pass --> CLN["clean.py<br/>writes full_data/"]
    VAL -- any fail --> STOP["exit 1, nothing written"]
    CLN --> DS[("Spikenaut-SNN-Telemetry<br/>checkout")]
    DS --> B3["build-v3<br/>v3_build.py"]
    B3 --> V3[("v3/ Parquet tree")]
    V3 --> AUD["audit-v3<br/>audit_v3.py"]
    AUD --> VIEW["v3-forecast-eligible-v1 view<br/>+ exclusions.parquet"]
    GT["Completed gaming-telemetry<br/>sessions + campaign JSON"] --> ANT["prepare-anticipation<br/>anticipation.py"]
    ANT --> PREP["prepared.json<br/>+ quality-report.json"]
```

The diagram follows `cli.py`: `clean` writes only after every gate passes, and
`audit-v3` / `prepare-anticipation` write through `artifacts.py`.

Source modules in `src/spikenaut_etl/` (entry point `cli.py`, `main()` exposed as
the `spikenaut-etl` console script):

| Module | Role |
|--------|------|
| `cli.py` | Argparse CLI: `validate`, `clean`, `report`, `build-v3`, `audit-v3`, `prepare-anticipation` commands; `--input`, `--output`, `--reports`, `--only`, `--profile` flags. `--output` is required for `clean`, `audit-v3` and `prepare-anticipation`. |
| `pipeline.py` | Source registry (`SOURCES`) and `run_all` orchestration |
| `ingest.py` | Reads collector JSONL / published Vault `full_data` per `--profile` |
| `schemas.py` | Declared output schemas (`pydantic`, `extra="forbid"`); exposes `OUTPUT_SCHEMA_VERSION` |
| `validate.py` | Data-quality gates; `check_all`, `assert_publishable`, `ValidationError` — the pipeline writes output only after all gates pass |
| `clean.py` | Cleaning step that writes into a dataset repo checkout |
| `report.py` | Per-file data-quality profiles written to `reports/` |
| `timestamps.py` | Timestamp parsing; real timestamps preserved, never fabricated |
| `contracts.py` | `IngestProfile` (`auto` / `raw` / `published` / `live-columns`) and related contracts |
| `v1.py`, `v2_parquet.py`, `v3_build.py` | Versioned builders. `pyarrow` (the `v3` extra) is used by the v3 builder and by `audit_v3.py`, `anticipation.py` and `artifacts.py`; `validate` / `clean` stay pyarrow-free |
| `audit_v3.py` | Read-only, fail-closed audit of historical v3 shards; writes the additive `v3-forecast-eligible-v1` view, `exclusions.parquet`, `audit-report.json` and `manifest.json` (`AUDIT_VERSION = "1.0.0"`) |
| `anticipation.py` | Prepares completed gaming-telemetry sessions from a preassigned campaign into causal 100 ms frames and examples (`anticipation-prepared-v1`); writes `prepared.json`, `quality-report.json`, `manifest.json` |
| `artifacts.py` | Exclusive artifact staging: locks the output directory (`flock`), pins it by device/inode, refuses symlinks, and stages each file before publishing so a swapped directory aborts the run |
| `system_telemetry.py` | `system_telemetry_v1` source handling |
| `teacher_policy.py` | Deterministic teacher policy for the v3 action-proposal dataset: labels historical state windows with the action the deterministic safety filter would have wanted proposed, populating `action_proposals.teacher_action`. `propose()` is a pure, versioned function of the state window (`TEACHER_POLICY_VERSION = "1.0.0"`); rules key off the NVML throttle mask, never execute anything, and emit no label when core signals are absent. |

## The gates

Each gate in `validate.py` maps to a defect that previously reached production:

| Gate | Catches |
|------|---------|
| `not_empty` | output with zero rows |
| `payload_columns_remain` | every payload field dropped as dead, leaving only an index |
| `distinct_rows` | 813,973 rows carrying one repeated payload |
| `no_constant_columns` | fields that collapsed to a single value during cleaning |
| `no_all_null_columns` | fields that vanished entirely |
| `row_count_delta` | silent row loss |
| `timestamps_ordered` | records running backwards in time (e.g. placeholder rows appended out of sequence; tolerance `max_backward_jump_seconds`) |
| `timestamps_not_fabricated` | perfectly uniform spacing — the signature of generated time |
| `schema_matches` | undeclared columns appearing, declared columns disappearing |

Structural rules:

- **Schemas are declared** (`pydantic`, `extra="forbid"`). A missing required
  field raises; an unexpected field raises. No `get(..., default)` anywhere in
  the read path.
- **Nothing is ever fabricated.** An unparseable timestamp is quarantined and
  reported, never replaced with a synthesized value.
- **Dead columns are measured, not hardcoded.** `find_dead_columns` recomputes
  per run and `report_dead_column_drift` flags divergence from what was expected.
- **Missing attribution is `None`, never `""`.** An empty string reads as a value.

## Sources

| Key | Input | Output | Notes |
|-----|-------|--------|-------|
| `neuromorphic_data` | `neuromorphic_data.jsonl` | `full_data/neuromorphic_data.jsonl` | GPU telemetry. The source carries no timestamp, so output is positional (`row_index`). |
| `node_sync_harvest` | `node_sync_harvest.jsonl` | `full_data/node_sync_harvest.jsonl` | Mining telemetry. Three timestamp forms; real ones preserved, coin tags decomposed. |
| `qubic_ticks_snn` | `qubic_ticks.jsonl` | `full_data/qubic_ticks_snn.jsonl` | Derived columns suffixed `_derived`. |
| `ghost_market_log` | `ghost_market_log.jsonl` | `full_data/ghost_market_log.jsonl` | Already healthy; validated passthrough. |
| `system_telemetry_v1` | `system_telemetry_v1.jsonl` / `.parquet`, or a `rmems/gaming-telemetry` checkout | `full_data/system_telemetry_v1.jsonl` | Game-agnostic hardware sensors. |

## Timestamp handling

`node_sync_harvest.jsonl` has three timestamp forms: plain datetimes with a space
separator (parsed, preserved), datetimes with a UTC offset (parsed, preserved), and
coin tags (`dynex:919876` -> `blockchain` + `block_height`; `qubic:204:46075040`
-> `blockchain` + `chain_epoch` + `block_height`). A coin tag is an identifier, not
a clock: those rows get `timestamp: null` rather than an invented datetime.

## Vault paths for Spikenaut consumers

ShipOfTheseus / `rmems/Spikenaut-SNN-Telemetry` checkouts have two GPU-shaped
trees; they are not interchangeable:

- `full_data/neuromorphic_data.jsonl` — published Clean GPU (`row_index` +
  sensors, `gpu_clock_mhz`, no nested `telemetry`). Dataset / ETL re-validate
  (`--profile auto` or `published`). **Not** LiveStimAdapter input.
- `v3/state_telemetry/{train,validation,test}-00000.parquet` — full v3 state
  schema; `sm_clock_mhz` is STATE_BACKFILL from v2 `gpu_clock_mhz`. This is the
  **Spikenaut live-bank / LiveStimAdapter** path, projected to `LIVE_COLUMNS` =
  `mem_util_pct`, `power_w`, `gpu_temp_c`, `sm_clock_mhz`, `mem_clock_mhz`.

Do not copy `gpu_clock_mhz` to `sm_clock_mhz` at ingest time, and do not zero-fill
missing live sensors. The v3 builder is the only place that mapping is recorded,
and LiveStimAdapter reads the parquet projection.

`system_telemetry_v1` (from `rmems/gaming-telemetry`) stays game-blind: title
identity never becomes an axon or published training column, and a play session
is never appended as a mining episode into `v3/state_telemetry`.

Sources: [src/spikenaut_etl/cli.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/cli.py), [src/spikenaut_etl/audit_v3.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/audit_v3.py), [src/spikenaut_etl/anticipation.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/anticipation.py), [src/spikenaut_etl/artifacts.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/artifacts.py)
