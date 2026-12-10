# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **145**
- Official pre-auction rows: **22**
- Fully graded official rows: **21**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 21 | 1.49 | 3.24 | +53.9% | 2.19 | +0.54 | 81.0% |
| nuclear (GW) | 21 | 2.83 | 1.86 | -52.4% | 3.15 | +2.54 | 38.1% |
| wind (GW) | 21 | 1.45 | 2.51 | +42.3% | 1.85 | -0.16 | 71.4% |
| solar (GW) | 21 | 0.58 | 0.88 | +33.7% | 0.77 | -0.24 | 61.9% |
| hydro (GW) | 21 | 0.53 | 0.57 | +6.5% | 0.72 | +0.51 | 47.6% |
| residual (GW) | 21 | 3.19 | 3.25 | +1.8% | 3.82 | -2.12 | 52.4% |
| peak price (EUR/MWh) | 21 | 103.31 | 96.29 | -7.3% | 179.58 | -103.31 | 28.6% |

## Price direction

Directional accuracy versus the D-2 reference price: **52.4%** across **21** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **21**
- 95% VaR breaches: **3**
- Observed breach rate: **14.3%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.