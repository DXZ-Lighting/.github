# DXZ Lighting

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25481662.svg)](https://doi.org/10.5281/zenodo.25481662) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-DXZ--Lighting-yellow)](https://huggingface.co/datasets/DXZ-Lighting/automotive-led-photometry-and-reliability) [![Kaggle](https://img.shields.io/badge/Kaggle-DXZ--Lighting-blue)](https://www.kaggle.com/datasets/dxzlighting/automotive-led-photometry-reliability-dxz)

**Automotive LED Lighting R&D & Open Photometric Lab**

DXZ Lighting is the brand of **Guangdong DXZ Lighting Technology Co., Ltd.**, based in Foshan, China. DXZ develops automotive and equipment LED lighting. Its in-house laboratory uses optical measurement, environmental testing, and reliability evaluation to support product development.

The Open Photometric Lab is DXZ Lighting's public initiative for sharing automotive lighting engineering resources. Start with the published test methodology and calculators below.

## Online lighting tools

[Work light selector](https://dxzchina.com/resources/led-work-light-selector/) · [All six calculators](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/) · [Resource library](https://dxzchina.com/resources/)

| Task | Open the calculator | Check the inputs |
| --- | --- | --- |
| Estimate lux at a target | [Candela to lux](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-photo) | Intensity in the direction of the target |
| Check a DC branch | [Voltage drop](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-vd) | One-way cable length and current or power |
| Estimate steady current | [Amp draw](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-amp) | Supply voltage and input power or resistance |
| Compare beam widths | [Beam spread](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-beam) | Full angle and target distance |
| Budget light bar load | [Light bar power](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-bar) | [Published current at test voltage](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/data/published-current.csv) |
| Plan a work area | [Excavator lighting](https://dxzchina.com/resources/led-throw-distance-and-voltage-drop-calculator/#eng-exc) | [Zone worksheet and example](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/examples/field-worksheets.md#excavator-lighting-by-zone) |

## Measurement database

[Browse the database](https://dxzchina.com/resources/led-light-measurement-database/) · [Download CSV and JSON](https://dxzchina.com/resources/led-light-measurement-database/#downloads) · [Methods and evidence labels](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/docs/08-public-measurement-database.md)

**Version 1.1.0 (updated 2026-12-21)** covers **57 distinct models** with photometric rows across **22 schema.org `Dataset` distributions**:

- **v1.0.0 public snapshot (2026-12-19):** 54 photometric records across 46 models (20 laboratory + 34 guide rows), plus the [current table](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/data/published-current.csv) (32 readings across 29 models, adding a separate 20C01 bench reading to 31 rows with reported current).
- **v1.1.0 in-house laboratory addendum ([2026-12-21](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/tree/main/data/lab-reliability-and-thermal-2026-12-21)):** 14 genuine signed DXZ laboratory models (**11 new** + 3 cross-verified with v1.0.0) from EVERFINE integrating-sphere and GO-HD PDFs, **15 thermal & power-stabilization rows** (14 continuous DC power-analyzer logs + 1 h IR housing surface temperatures), a **measured 12 V vs 24 V comparison** (`DXZ-B-034-Round`: 12.993 V vs 24.060 V), and **175 environmental, aging & ingress reliability qualification records** (GB/T 10485-2025, 2026-06 to 2026-09; staff names redacted).

- **Permanent archive & public mirrors:** [Zenodo concept DOI 10.5281/zenodo.25481662](https://doi.org/10.5281/zenodo.25481662) (version DOI [10.5281/zenodo.25481663](https://doi.org/10.5281/zenodo.25481663)) · [Hugging Face dataset](https://huggingface.co/datasets/DXZ-Lighting/automotive-led-photometry-and-reliability) · [Kaggle dataset](https://www.kaggle.com/datasets/dxzlighting/automotive-led-photometry-reliability-dxz) · [Kaggle data explorer notebook](https://www.kaggle.com/code/dxzlighting/dxz-lab-data-explorer-photometry-reliability)

Keep the method, voltage, date and evidence tier with each observation. Remaining gaps (e.g. 6,000 h LM-80/TM-21 curves and 24 V sphere/GO-HD runs for other models) are labelled explicitly.

## Project forms

- [Supplier verification](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/examples/supplier-verification.csv) and [sample acceptance](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/examples/sample-acceptance.csv) for [OEM/ODM projects](https://dxzchina.com/oem-odm/).
- [Forklift projection trial log](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/examples/forklift-projection-log.csv) and [geometry examples](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/examples/field-worksheets.md#forklift-warning-projection). Record actual floor positions separately.

## Public laboratory methods and records

- [DXZ Laboratory](https://dxzchina.com/dxz-laboratory/) — optical testing, simulation and in-house laboratory information.
- [DXZ Research Library](https://dxzchina.com/dxz-laboratory/research-library/) — published research records and methodology pages, each with its own model, test-condition and scope limits.
- [Off-Road Light Test Records](https://dxzchina.com/dxz-laboratory/research-library/off-road-light-test-data/) — published integrating-sphere and directional test records. These pages are not a complete or live current database.
- [Repeat LED Measurements — batch consistency](https://dxzchina.com/dxz-laboratory/research-library/batch-consistency-test-data/) — published repeat-measurement comparisons and their stated scope limits.
- [EVERFINE GO-HD goniophotometer testing methodology](https://dxzchina.com/dxz-laboratory/research-library/goniophotometer-testing/) — how directional light distribution is measured and reported.
- [Public LED report excerpts and data dictionary](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/data/public-report-excerpts-2026-12-18/README.md) and [structured JSON excerpt](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/data/public-report-excerpts-2026-12-18/dxz-public-report-excerpts.json) — selected values already published on the laboratory pages above, with conditions and limits. They are not new measurements, raw measurement files, complete reports or a measured-current database.

## Application and wiring guides

- [How to Wire LED Work Lights](https://dxzchina.com/how-to-wire-led-work-lights/) — 12 V / 24 V relay wiring, DC voltage-drop formula, and worked benchmark.
- [LED Light Bar Wiring Harness & Relay Guide](https://dxzchina.com/led-light-bar-wiring-harness-relay-guide/) — harness sizing, fuse selection, and 20C01 / 20C02 bench readings.
- [Excavator Lights](https://dxzchina.com/excavator-lights/) — zone lighting worksheet, published lamp inputs, and worked lamp-count calculation.
- [Blue Spot vs Red Zone Forklift Lights](https://dxzchina.com/blue-spot-vs-red-zone-forklift-lights/) — projection geometry reference table and stationary trial fields.
- [In-House Testing Laboratory](https://dxzchina.com/in-house-testing-laboratory/) — overview of DXZ's 12 in-house test capabilities and open photometric links.

## Engineering repositories

- [Automotive Lighting Engineering Guide](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/README.md) ([Release v1.1.2](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/releases/tag/v1.1.2)) covers optical selection, wiring, environmental testing, OEM/ODM validation and the v1.1.0 public LED measurement database.
- [Automotive Lighting Calculators](https://github.com/DXZ-Lighting/automotive-lighting-calculators/blob/main/README.md) ([Release v2.1.3](https://github.com/DXZ-Lighting/automotive-lighting-calculators/releases/tag/v2.1.3)) provides Python and JavaScript implementations, a [themeable iframe embed widget](https://dxz-lighting.github.io/automotive-lighting-calculators/examples/embed.html?tool=voltage-drop&theme=light), a [WordPress plugin (`[dxz_calculator]`)](https://github.com/DXZ-Lighting/automotive-lighting-calculators/releases/download/v2.1.3/dxz-engineering-calculators-2.1.3.zip), [assumptions for all six models](https://github.com/DXZ-Lighting/automotive-lighting-calculators/blob/main/docs/05-six-calculators-and-model-limits.md) and reproducible tests.

For product availability and project enquiries, visit [DXZ Lighting](https://dxzchina.com/).
