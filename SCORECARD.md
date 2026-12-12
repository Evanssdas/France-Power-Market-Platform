# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **147**
- Official pre-auction rows: **24**
- Fully graded official rows: **22**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 22 | 1.49 | 3.48 | +57.3% | 2.16 | +0.58 | 81.8% |
| nuclear (GW) | 22 | 2.89 | 1.85 | -56.3% | 3.19 | +2.61 | 36.4% |
| wind (GW) | 22 | 1.41 | 2.44 | +42.3% | 1.81 | -0.12 | 72.7% |
| solar (GW) | 22 | 0.58 | 0.86 | +32.9% | 0.76 | -0.24 | 59.1% |
| hydro (GW) | 22 | 0.55 | 0.56 | +2.4% | 0.73 | +0.53 | 45.5% |
| residual (GW) | 22 | 3.21 | 3.42 | +6.0% | 3.81 | -2.19 | 54.5% |
| peak price (EUR/MWh) | 22 | 103.02 | 93.22 | -10.5% | 176.67 | -103.02 | 27.3% |

## Price direction

Directional accuracy versus the D-2 reference price: **54.5%** across **22** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **22**
- 95% VaR breaches: **3**
- Observed breach rate: **13.6%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.