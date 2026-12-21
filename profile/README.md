# DXZ Lighting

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

The December 19, 2026 snapshot contains 54 records across 46 models. It separates 20 laboratory records from 34 guide rows. Keep the method, voltage and date with each observation. The [current table](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/data/published-current.csv) adds a separate 20C01 bench reading to 31 rows with reported current.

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

- [Automotive Lighting Engineering Guide](https://github.com/DXZ-Lighting/automotive-lighting-engineering-guide/blob/main/README.md) covers optical selection, wiring, environmental testing and validation.
- [Automotive Lighting Calculators](https://github.com/DXZ-Lighting/automotive-lighting-calculators/blob/main/README.md) provides Python and JavaScript implementations, [assumptions for all six models](https://github.com/DXZ-Lighting/automotive-lighting-calculators/blob/main/docs/05-six-calculators-and-model-limits.md) and reproducible tests.

For product availability and project enquiries, visit [DXZ Lighting](https://dxzchina.com/).
