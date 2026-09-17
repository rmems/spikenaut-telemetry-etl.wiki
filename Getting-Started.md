# Getting Started

Prerequisites: Python 3.10+.

## 1. Install

```bash
git clone https://github.com/rmems/spikenaut-telemetry-etl.git
cd spikenaut-telemetry-etl
pip install -e ".[dev]"
```

The base install needs only `pydantic>=2.6`. The `dev` extra adds `pytest`,
`ruff`, `mypy`, plus `pyarrow` and `datasets` (also available as the `v3`
extra, used only by the v3 Parquet builder).

## 2. Validate without writing

Gates only; writes nothing. Exits 1 if any source fails:

```bash
spikenaut-etl validate --input ~/spikenaut-data-backup/2026-08-03
```

## 3. Clean into a dataset repo checkout

```bash
spikenaut-etl clean \
    --input  ~/spikenaut-data-backup/2026-08-03 \
    --output ../Spikenaut-SNN-Telemetry
```

`clean` writes directly into a checkout of the dataset repo; publishing itself is
a git push against the Hugging Face dataset remote.

## 4. Write per-file data-quality reports

```bash
spikenaut-etl report --input ~/spikenaut-data-backup/2026-08-03
```

Reports are written to `reports/` by default (override with `--reports`).

## 5. Build the v3 Parquet tree

TBD — the CLI accepts a `build-v3` command whose `--input` is the dataset repo
checkout holding `full_data/`; the v3 Parquet builder is the one consumer of
`pyarrow`. The full contract for `build-v3` is TBD.

## Scoping options

- `--only <source keys...>`: restrict to one or more sources, e.g.
  `--only node_sync_harvest` or `--only system_telemetry_v1`.
- `--profile <auto|raw|published|live-columns>`: selects which JSONL shape
  `validate` / `clean` will accept. `auto` (default) accepts nested collector
  JSONL or published Clean* `full_data`. `raw` requires nested `{telemetry: ...}`
  collector files; `published` requires already-flattened Vault `full_data`;
  `live-columns` requires explicitly prepared stripped `sm_clock_mhz`
  LIVE_COLUMNS JSONL (with `--only neuromorphic_data`); Parquet is not
  discovered in this mode.

## 6. Run the test suite

```bash
pytest
```

`tests/test_regression_shipped_defects.py` reproduces each defect that reached
production and asserts the pipeline rejects it. The corrupt fixtures under
`tests/fixtures/corrupt/` are byte-faithful reproductions of what shipped.
Real fixtures are seeded random samples, regenerable with
`python tools/make_fixtures.py --source ~/spikenaut-data-backup/2026-08-03`.
