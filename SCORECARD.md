# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **149**
- Official pre-auction rows: **26**
- Fully graded official rows: **24**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 24 | 1.63 | 3.63 | +55.1% | 2.27 | +0.55 | 83.3% |
| nuclear (GW) | 24 | 2.93 | 1.83 | -59.6% | 3.25 | +2.67 | 33.3% |
| wind (GW) | 24 | 1.48 | 2.74 | +45.8% | 1.92 | -0.30 | 70.8% |
| solar (GW) | 24 | 0.55 | 0.82 | +33.6% | 0.73 | -0.24 | 58.3% |
| hydro (GW) | 24 | 0.53 | 0.63 | +15.3% | 0.71 | +0.51 | 50.0% |
| residual (GW) | 24 | 3.03 | 3.58 | +15.3% | 3.66 | -2.09 | 58.3% |
| peak price (EUR/MWh) | 24 | 102.49 | 86.03 | -19.1% | 171.45 | -102.49 | 25.0% |

## Price direction

Directional accuracy versus the D-2 reference price: **54.2%** across **24** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **24**
- 95% VaR breaches: **3**
- Observed breach rate: **12.5%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.