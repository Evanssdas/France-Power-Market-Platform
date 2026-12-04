# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **141**
- Official pre-auction rows: **20**
- Fully graded official rows: **20**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 20 | 1.20 | 3.33 | +64.0% | 1.51 | +0.94 | 85.0% |
| nuclear (GW) | 20 | 2.87 | 1.91 | -50.2% | 3.20 | +2.57 | 40.0% |
| wind (GW) | 20 | 1.37 | 2.30 | +40.3% | 1.78 | -0.01 | 70.0% |
| solar (GW) | 20 | 0.61 | 0.91 | +33.4% | 0.79 | -0.26 | 60.0% |
| hydro (GW) | 20 | 0.44 | 0.46 | +4.9% | 0.50 | +0.41 | 45.0% |
| residual (GW) | 20 | 2.90 | 3.11 | +6.8% | 3.35 | -1.77 | 55.0% |
| peak price (EUR/MWh) | 20 | 103.25 | 82.19 | -25.6% | 182.52 | -103.25 | 25.0% |

## Price direction

Directional accuracy versus the D-2 reference price: **50.0%** across **20** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **20**
- 95% VaR breaches: **2**
- Observed breach rate: **10.0%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.