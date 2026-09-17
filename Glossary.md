# Glossary

- **Spikenaut-SNN**: the neuromorphic research project (spiking neural networks —
  not an LLM). The telemetry cleaned by this pipeline feeds its model training.
- **Telemetry**: workload state, GPU/CPU measurements, and serving metrics captured
  during collection runs; stored as raw JSONL by the Rust collectors and shaped
  into replayable datasets for training.
- **Theseus-Quarry** (`rmems/Theseus-Quarry`): the Rust collectors that produce
  the raw JSONL (schema v1) this pipeline ingests.
- **Spikenaut-SNN-Telemetry** (`rmems/Spikenaut-SNN-Telemetry`): the published
  dataset artifact this pipeline writes into; hosted on Hugging Face as
  `rmems/Spikenaut-SNN-Telemetry`.
- **ETL**: extract-transform-load — here, ingest -> validate -> clean -> publish.
- **Schema v1**: the raw collector JSONL shape produced by Theseus-Quarry (nested
  `{telemetry: ...}` payloads).
- **Gate**: a data-quality assertion in `validate.py` that must pass before output
  is written (see [Architecture](Architecture)).
- **Quarantine**: what happens to an unparseable timestamp — it is set aside and
  reported, never replaced with a synthesized value.
- **Dead column**: a column whose values carry no information in a given run
  (e.g. all identical). Measured per run by `find_dead_columns`; drift from what
  was expected is flagged by `report_dead_column_drift`.
- **Profile** (`--profile`): selects which JSONL shape `validate` / `clean` will
  accept — `auto` (default), `raw`, `published`, or `live-columns`.
- **Source** (`--only`): one of the five ingestable datasets:
  `neuromorphic_data`, `node_sync_harvest`, `qubic_ticks_snn`,
  `ghost_market_log`, `system_telemetry_v1`.
- **full_data/**: the published Clean* tree inside the dataset repo checkout
  (`full_data/neuromorphic_data.jsonl`, etc.).
- **v3 state tree** (`v3/state_telemetry/{train,validation,test}-00000.parquet`):
  the full v3 state schema consumed by the Spikenaut live bank / LiveStimAdapter,
  projected to `LIVE_COLUMNS`.
- **LIVE_COLUMNS**: `mem_util_pct`, `power_w`, `gpu_temp_c`, `sm_clock_mhz`,
  `mem_clock_mhz` — the sensor projection LiveStimAdapter reads (forbidden
  sensors stripped).
- **gpu_clock_mhz vs sm_clock_mhz**: `gpu_clock_mhz` is the v2 published Clean
  GPU field; `sm_clock_mhz` is its v3 STATE_BACKFILL name. Never copy one to the
  other at ingest time — the v3 builder is the only place that mapping is
  recorded.
- **Derived column (`*_derived`)**: on `qubic_ticks_snn`, `hashrate_mh`,
  `power_w`, and `gpu_temp_c` are a fixed function of `tick_rate` (16 distinct
  values across 27,430 rows), so they carry a `_derived` suffix. The independent
  signals are `tick_rate` and `qubic_tick_trace`.
- **Coin tag**: a timestamp-form identifier like `dynex:919876` or
  `qubic:204:46075040` in `node_sync_harvest.jsonl`. It is an identifier, not a
  clock — decomposed to `blockchain` / `block_height` / `chain_epoch`, and the
  row gets `timestamp: null`.
- **system_telemetry_v1**: game-agnostic hardware-sensor telemetry ingested from
  `system_telemetry_v1.jsonl` / `.parquet` or a `rmems/gaming-telemetry` checkout.
  Spikenaut stays game-blind: title identity never becomes a training column.
- **session_label**: one capture id on `system_telemetry_v1` rows, used for
  GateConfig and session splits — explicitly not a Spikenaut axon.
- **Fabricated timestamps**: perfectly uniform `base + 10s x index` sequences,
  the signature of generated time; caught by the `timestamps_not_fabricated` gate.
- **Seeds / fixtures**: test fixtures are seeded random samples (not prefixes),
  regenerable with `python tools/make_fixtures.py`; corrupt fixtures are
  byte-faithful reproductions of what shipped.
- **Axon**: TBD — used in README to mean a Spikenaut input channel; exact meaning
  TBD.
