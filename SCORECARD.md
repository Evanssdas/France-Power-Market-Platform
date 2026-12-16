# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **151**
- Official pre-auction rows: **28**
- Fully graded official rows: **26**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 26 | 1.54 | 3.54 | +56.4% | 2.18 | +0.47 | 84.6% |
| nuclear (GW) | 26 | 2.83 | 1.83 | -54.6% | 3.17 | +2.60 | 34.6% |
| wind (GW) | 26 | 1.54 | 2.71 | +43.1% | 1.94 | -0.45 | 69.2% |
| solar (GW) | 26 | 0.52 | 0.79 | +33.8% | 0.71 | -0.24 | 61.5% |
| hydro (GW) | 26 | 0.56 | 0.62 | +10.6% | 0.72 | +0.54 | 46.2% |
| residual (GW) | 26 | 2.86 | 3.62 | +20.8% | 3.53 | -1.97 | 61.5% |
| peak price (EUR/MWh) | 26 | 100.19 | 80.59 | -24.3% | 166.06 | -100.19 | 23.1% |

## Price direction

Directional accuracy versus the D-2 reference price: **53.8%** across **26** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **26**
- 95% VaR breaches: **3**
- Observed breach rate: **11.5%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.