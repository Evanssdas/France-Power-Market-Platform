# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **154**
- Official pre-auction rows: **28**
- Fully graded official rows: **28**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 28 | 1.50 | 3.34 | +55.2% | 2.12 | +0.42 | 78.6% |
| nuclear (GW) | 28 | 2.96 | 1.81 | -64.2% | 3.30 | +2.74 | 32.1% |
| wind (GW) | 28 | 1.72 | 2.75 | +37.6% | 2.18 | -0.71 | 64.3% |
| solar (GW) | 28 | 0.54 | 0.78 | +31.7% | 0.72 | -0.25 | 60.7% |
| hydro (GW) | 28 | 0.59 | 0.65 | +9.8% | 0.79 | +0.57 | 46.4% |
| residual (GW) | 28 | 2.79 | 3.49 | +20.2% | 3.46 | -1.94 | 60.7% |
| peak price (EUR/MWh) | 28 | 98.03 | 77.26 | -26.9% | 161.14 | -98.03 | 21.4% |

## Price direction

Directional accuracy versus the D-2 reference price: **53.6%** across **28** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **28**
- 95% VaR breaches: **3**
- Observed breach rate: **10.7%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.