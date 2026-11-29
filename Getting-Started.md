# Getting Started

Prerequisites: Python 3.14+ (`requires-python = ">=3.14"`; CI runs 3.14 only, and ruff/mypy target 3.14).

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

`build-v3` is implemented (`v3_build.py::build_v3`; needs the `v3` extra:
`pyarrow` + `datasets`). It reads the *published v2 JSONL* in a dataset-repo
checkout (not the raw backup) and writes the additive `v3/` Parquet tree;
`--output` defaults to the same checkout as `--input`.

```bash
spikenaut-etl build-v3 --input ../Spikenaut-SNN-Telemetry
```

The builder produces, per split, the config trees
`gpu_telemetry`, `qubic_signals`, `state_telemetry`, `action_proposals`,
`safety_filter_log`, and `outcomes` (plus `encoding_params` from the train
split and the `v2_parquet/` config conversions), then writes
`v3/build_report.json` with the row counts, episode layout, embargo
episodes, the v3 schema version, and the teacher policy version. Reports
"build-v3 complete" only after the full tree is written; on failure it
prints `build-v3 failed: <reason>`.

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

## 6. Audit the historical v3 tree

```bash
spikenaut-etl audit-v3 --input ../Spikenaut-SNN-Telemetry --output artifacts/v3-audit
```

Reads the v3 state/outcome/action shards without changing them and writes the
forecast-eligible view plus its evidence into `--output` (which must not overlap
the source tree). Needs the `v3` extra. Prints
`audit-v3 complete: v3-forecast-eligible-v1; <split>=<eligible>/<source> ...`.

## 7. Prepare an anticipation campaign

```bash
spikenaut-etl prepare-anticipation --input campaign.json --output artifacts/prepared
```

Consumes a preassigned campaign JSON of completed gaming-telemetry sessions and
writes `prepared.json` only when every assigned session meets the campaign's
`min_examples_per_session`. Needs the `v3` extra. Details are on
[Forecasting Research](Forecasting-Research).

## 8. Run the test suite

```bash
pytest
```

`tests/test_regression_shipped_defects.py` reproduces each defect that reached
production and asserts the pipeline rejects it. The corrupt fixtures under
`tests/fixtures/corrupt/` are byte-faithful reproductions of what shipped.
Real fixtures are seeded random samples, regenerable with
`python tools/make_fixtures.py --source ~/spikenaut-data-backup/2026-08-03`.

## Agent and review setup

`AGENTS.md` is the guide for coding agents (layout, Python 3.14 toolchain, the CI commands). `.agents/setup` is the Amp orb setup script, `.coderabbit.yaml` configures CodeRabbit reviews, and `.deepsource.toml` enables the DeepSource Python and secrets analyzers.

Sources: [pyproject.toml](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/pyproject.toml), [.github/workflows/validate.yml](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/.github/workflows/validate.yml), [AGENTS.md](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/AGENTS.md), [src/spikenaut_etl/cli.py](https://github.com/rmems/spikenaut-telemetry-etl/blob/1c4bbb2d8ffcabaff04985b52bf7ef96024c8653/src/spikenaut_etl/cli.py)

## Validation workflow

The current validation workflow runs Python 3.14 via `actions/setup-python` v7.1.0. CI installs the package, checks lint and types, runs tests, and tests both acceptance of valid telemetry and rejection of a corrupt fixture. The workflow is the reference for the documented validation environment.

[.github/workflows/validate.yml](https://github.com/rmems/spikenaut-telemetry-etl/blob/f1696f2d0b85de2e6d9f396026fc9dec314c6b97/.github/workflows/validate.yml)
