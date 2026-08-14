# E-bike Battery Health Calculator

A self-contained browser tool for analyzing e-bike battery ride telemetry from State of Charge (SoC), pack voltage, and load/power/current measurements.

The application is a single static [`index.html`](index.html) file. It performs all calculations locally in the browser and requires no server, JavaScript dependencies, CDN, build system, cookies, analytics, or network access.

Repository: https://github.com/brozkeff/ebike-battery-health-calculator

## What it does

- parses whitespace-, TSV-, CSV-, or semicolon-separated telemetry;
- accepts `SoC V load`, watts, amps, or percentage-of-current input;
- estimates battery current and power from the configured interpretation;
- fits a robust first-order Thevenin-style model: `V_terminal = V0(SoC) - R × I`;
- calculates same-SoC load-sweep resistance estimates;
- reports RMSE, MAE, and R² for model validation;
- highlights zero-load/rest observations;
- plots raw telemetry, apparent internal resistance, inferred zero-current voltage, residuals, and terminal-voltage forecasts;
- explicitly marks extrapolation outside the measured SoC range as **GUESS**;
- estimates equivalent full cycles (EFC) from distance and Wh/km;
- calculates capacity SoH when a measured usable-energy value is provided;
- exports processed CSV, analysis JSON, and individual SVG graphs.

## Running it

No installation is required. Download `index.html` and open it directly in a modern browser, or serve it as any static web page.

For GitHub Pages, publish the repository root from the `master` branch. The expected Pages URL is:

`https://brozkeff.github.io/ebike-battery-health-calculator/`

## Input examples

The default example bundled into the page contains the author's real ride measurements (from Rockrider e-ST 100 Decathlon e-bike), see in full as txt in example/. The simplest format is:

```text
SoC V load
100 41.4 0
100 40.2 42
98 38.5 100
```

With the default settings, `load` is interpreted as percentage of the configured rated electrical-power reference. The UI can instead interpret the third column as watts, amps, or percentage of maximum current.

Supported examples include:

```text
SoC,V,watts
80,38.9,100
60,36.7,200
```

```text
SoC V amps
80 38.9 2.5
60 36.7 5.4
```

## Model

The main approximation is a first-order Thevenin-style battery model:

```text
V_terminal = V0(SoC) - R × I
```

`V0(SoC)` is fitted as a polynomial over the measured SoC domain and the coefficients are estimated using Huber iteratively reweighted least squares (IRLS). Repeated observations at exactly the same displayed SoC are additionally fitted as:

```text
V = a + b × I
V0 = a
R = -b
```

For constant-power forecasts, the analyzer solves:

```text
V² - V0 × V + R × P = 0
V = (V0 + sqrt(V0² - 4 × R × P)) / 2
```

The formulas and numerical implementation are documented directly in the page so results can be independently reproduced or validated.

## Important interpretation limits

The calculated resistance is an **apparent dynamic pack resistance**. It includes cells, interconnects, wiring, connectors, BMS components, measurement timing, polarization, and recovery effects. Its absolute value also depends on how accurately the input load maps to real battery current.

Ride-time `load=0` readings are not necessarily equilibrium open-circuit voltage. Absolute true SoC and capacity SoH cannot be derived reliably from voltage alone. Capacity SoH becomes directly calculable when a measured full usable-energy value in Wh is supplied.

Forecast values outside the measured SoC range are deliberately labelled **GUESS** in the application.

## Example dataset

The embedded example data are loaded from accumulated measurements of a 10S, nominal 36 V / 378 Wh e-bike battery. The current example spans displayed SoC from 100% down to 16% and is sorted by SoC in descending order.

One malformed token in the source data (`29 35.3 0Y`) was normalized to `29 35.3 0` so the measurement remains machine-readable.

## Privacy and offline operation

Everything runs locally in the browser. The application does not transmit telemetry or analysis results anywhere.

## License

Copyright © 2026 Martin “brozkeff” Malec.

Created using GPT 5.6-sol, initially using ChatGPT <https://chatgpt.com/c/6a7afe51-727c-83eb-aa61-99732afbb9b1>.

Licensed under the **European Union Public Licence, version 1.2 (EUPL-1.2)**.

SPDX identifier: `EUPL-1.2`
