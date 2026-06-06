# 🌬️ CO₂ Emissions, Renewable Energy & Cross-Border Electricity Trade in Denmark
### An Instrumental Variable and GMM Analysis of DK1 and DK2 Bidding Zones (2020–2024)

---

## 🗂️ Table of Contents

- [Overview](#overview)
- [Research Question](#research-question)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [References](#references)

---

## Overview

This project investigates the relationship between **renewable energy production**, **cross-border electricity trade**, and **CO₂ emissions** in Denmark's two main electricity bidding zones — **DK1** (western Denmark) and **DK2** (eastern Denmark) — using hourly data from 2020 to 2024.

The core question is whether periods of **low domestic renewable generation** force Denmark to import more carbon-intensive electricity from neighboring countries — particularly Germany — and whether this offsets Denmark's domestic emissions savings from wind and solar.

The analysis applies **Ordinary Least Squares (OLS)**, **Instrumental Variable (IV) estimation**, and **Generalized Method of Moments (GMM)** to address endogeneity issues present in energy demand and electricity trade variables.

---

## Research Question

> *Does Denmark's reliance on cross-border electricity imports during low renewable output periods increase CO₂ emissions intensity — and does the carbon profile of the source country matter?*

---

## Dataset

All data is **publicly available** from official European energy platforms.

| Variable | Source | Granularity |
|---|---|---|
| Electricity consumption (load) | [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/) | Hourly |
| Wind & solar generation forecast | [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/) | Hourly |
| Electricity spot prices (€/MWh) | [EnergiDataService](https://www.energidataservice.dk/) | Hourly |
| CO₂ emissions intensity (g/kWh) | [EnergiDataService](https://www.energidataservice.dk/) | Hourly |
| Cross-border electricity exchange | [EnergiDataService](https://www.energidataservice.dk/) | Hourly |

**Coverage:** January 1, 2020 — December 31, 2024  
**Regions:** DK1 (western Denmark), DK2 (eastern Denmark)  
**Trading partners:** Germany, Sweden, Norway (DK1 only — DK2 has no direct interconnector with Norway)

### Key Variables

| Variable | Description |
|---|---|
| `CO2PerkWh` | CO₂ emissions per consumed kWh — the dependent variable |
| `LoadActual` | Total electricity consumption |
| `WindForecast` | Forecasted wind power generation (onshore + offshore) |
| `SolarForecast` | Forecasted solar power generation |
| `NetImport_DE` | Net electricity trade balance with Germany |
| `NetImport_SE` | Net electricity trade balance with Sweden |
| `NetImport_NO` | Net electricity trade balance with Norway (DK1 only) |

> Net import values are **positive** when imports exceed exports and **negative** when Denmark is a net exporter.

---

## Methodology

### Why Not Just OLS?

OLS assumes all explanatory variables are exogenous. In energy systems, this assumption breaks down:

- **Electricity demand (LoadActual)** — consumers may reduce usage when CO₂ intensity is high (demand response), creating reverse causality. Unobserved factors like temperature simultaneously affect both demand and emissions.
- **Net imports** — when domestic renewables are low and CO₂ is rising, Denmark imports more. But importing also affects CO₂. The direction of causality runs both ways.

The **Wu-Hausman test** confirms endogeneity is present in both DK1 and DK2, making OLS estimates biased.

### Instrumental Variable (IV) Estimation

Lagged values of `LoadActual` and `NetImport` are used as instruments:
- **Relevance:** Strong autocorrelation in both series ensures lagged values are strongly correlated with current values (confirmed by high first-stage F-statistics)
- **Exclusion restriction:** Lagged values affect current CO₂ emissions only through current demand and trade — not directly

### Generalized Method of Moments (GMM)

Two-step GMM with a **HAC (Heteroskedasticity and Autocorrelation Consistent)** variance-covariance matrix is applied to:
- Handle **heteroskedasticity** from wind and solar fluctuations
- Address **autocorrelation** in hourly time series data
- Improve efficiency over IV when multiple instruments are available

### Model Specification

```
log(CO₂PerkWh) ~ WindForecast + SolarForecast + LoadActual + 
                  NetImport_DE + NetImport_SE + NetImport_NO +
                  Hour + Weekday + Month
```

Time fixed effects (hour of day, day of week, month) capture daily, weekly, and seasonal patterns in emissions.

### Stationarity

The **Augmented Dickey-Fuller (ADF) test** confirms both CO₂ emissions and net exchange series are stationary, supporting the use of standard regression models without differencing.

---

## Key Findings

### DK1 (Western Denmark)

| Factor | Effect on CO₂ Intensity |
|---|---|
| ↑ Wind generation | ✅ Significant reduction |
| ↑ Solar generation | ✅ Reduction |
| ↑ Electricity load | ❌ Significant increase |
| ↑ Imports from Germany | ❌ Increase (carbon-intensive grid) |
| ↑ Imports from Sweden | ✅ Reduction (hydro-heavy grid) |
| ↑ Imports from Norway | ✅ Reduction (hydro-heavy grid) |

### DK2 (Eastern Denmark)

| Factor | Effect on CO₂ Intensity |
|---|---|
| ↑ Wind generation | ✅ Significant reduction |
| ↑ Solar generation | ➖ Inconsistent / not significant |
| ↑ Electricity load | ❌ Significant increase |
| ↑ Imports from Germany | ❌ Significant increase |
| ↑ Imports from Sweden | ✅ Reduction |

### Model Comparison

| Model | DK1 Adj. R² | Notes |
|---|---|---|
| OLS | Lower | Biased due to endogeneity |
| IV | 0.356 | Wu-Hausman confirms IV preferred over OLS |
| GMM | Similar to IV | More efficient; HAC-robust standard errors |

### Core Conclusion

> Wind energy is Denmark's most powerful lever for reducing CO₂ emissions. However, during periods of low renewable output, Denmark becomes vulnerable to importing carbon-intensive electricity — particularly from Germany — which can partially offset domestic emissions savings. This underscores the need for **grid flexibility, energy storage, and regional coordination** as Denmark pursues its climate targets.

---

## Repository Structure

```
denmark-energy-co2-analysis/
│
├── README.md
│
└── R/
    ├── data_preprocessing.R      # Data loading, merging, cleaning
    ├── descriptive_analysis.R    # ACF plots, ADF tests, summary stats
    ├── ols_model.R               # OLS regression (baseline)
    ├── iv_model.R                # Instrumental Variable estimation
    └── gmm_model.R               # GMM estimation with HAC errors
```

---

## How to Run

### Requirements

```r
install.packages(c(
  "tidyverse",    # data manipulation
  "lubridate",    # timestamp handling
  "AER",          # IV regression (ivreg)
  "gmm",          # GMM estimation
  "lmtest",       # Wu-Hausman test
  "sandwich",     # HAC standard errors
  "tseries",      # ADF stationarity test
  "corrplot",     # correlation matrix
  "ggplot2"       # visualization
))
```

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/promotosh/denmark-energy-co2-analysis.git
   cd denmark-energy-co2-analysis
   ```

2. **Download the data** (free, no registration needed)
   - Electricity load & wind/solar: [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/)
   - Prices, CO₂, exchange: [EnergiDataService](https://www.energidataservice.dk/datasets)
   - Save all CSV files in a `/data` folder

3. **Run scripts in order**
   ```r
   source("R/data_preprocessing.R")
   source("R/descriptive_analysis.R")
   source("R/ols_model.R")
   source("R/iv_model.R")
   source("R/gmm_model.R")
   ```

---

## References

- Bugge, C. B. (2022). Denmark continues to uphold its position as a global leader within renewable energy integrations.
- Energinet. (2016). *The Danish Electricity Retail Market*. https://en.energinet.dk
- Johansen, K. (2021). Blowing in the wind: A brief history of wind energy and wind power technologies in Denmark. *Energy Policy, 152*, 112139.
- Lee, C.-C., & Chiu, Y.-B. (2011). Electricity demand elasticities and temperature. *Energy Economics, 33*(5), 896–902.
- Rüdiger, M. (2019). From import dependence to self-sufficiency in Denmark, 1945–2000. *Energy Policy, 125*, 82–89.

---

**Data Sources:**
- 🔗 [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/)
- 🔗 [EnergiDataService — Energinet](https://www.energidataservice.dk/datasets)

---

<p align="center">
  Made at <strong>NHH Norwegian School of Economics</strong> · ENE434 Energy Industry Analytics · Spring 2025
</p>
