# spikenaut-telemetry-etl

![Several hardware sensor streams merge across tidy stages into ordered data columns and a compact archive](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/spikenaut-telemetry-etl?branch=main)

Cleaning and validation pipeline for Spikenaut SNN telemetry. It sits between the
Rust collectors in `rmems/Theseus-Quarry` (which produce raw JSONL, schema v1) and
the Hugging Face dataset `rmems/Spikenaut-SNN-Telemetry` (the published artifact
consumed by `rmems/Spikenaut-SNN` model training):

```
Rust collectors -> raw JSONL (schema v1)
        |
        v
spikenaut-telemetry-etl:  ingest -> validate -> clean -> publish
        |
        v
Spikenaut-SNN-Telemetry:  published dataset artifact
        |
        v
Spikenaut-SNN:            model training
```

This repository holds **code only** — no data, no LFS.

## Why this exists

A 2026-08-03 audit of `rmems/Spikenaut-SNN-Telemetry` found that 934,287 of its
953,290 advertised records carried no information: 813,973 identical empty records
(`{"telemetry":{}}`) and 120,314 rows with every numeric field `0.0` and an empty
`blockchain` string. The collectors were fine; the cleaning step destroyed the data
and reported success while doing it. Every gate in `validate.py` maps to one of those
shipped defects, and the pipeline writes output only after all gates pass.

## Pages

- [Home](Home)
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Forecasting Research](Forecasting-Research): `audit-v3` and `prepare-anticipation`
- [Glossary](Glossary)

---

## Latest documentation refresh

- [Validation workflow](Getting-Started#validation-workflow)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/spikenaut-telemetry-etl?branch=main)
- [Repository revision reviewed](https://github.com/rmems/spikenaut-telemetry-etl/tree/f1696f2d0b85de2e6d9f396026fc9dec314c6b97)

*Wiki updates by Codex (OpenAI).*
