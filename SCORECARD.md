# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **150**
- Official pre-auction rows: **27**
- Fully graded official rows: **25**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 25 | 1.57 | 3.53 | +55.5% | 2.22 | +0.52 | 84.0% |
| nuclear (GW) | 25 | 2.84 | 1.87 | -52.4% | 3.19 | +2.60 | 36.0% |
| wind (GW) | 25 | 1.50 | 2.69 | +44.0% | 1.92 | -0.37 | 68.0% |
| solar (GW) | 25 | 0.53 | 0.80 | +33.9% | 0.72 | -0.24 | 60.0% |
| hydro (GW) | 25 | 0.55 | 0.62 | +12.4% | 0.71 | +0.53 | 48.0% |
| residual (GW) | 25 | 2.92 | 3.56 | +18.0% | 3.59 | -1.99 | 60.0% |
| peak price (EUR/MWh) | 25 | 102.19 | 83.75 | -22.0% | 169.05 | -102.19 | 24.0% |

## Price direction

Directional accuracy versus the D-2 reference price: **52.0%** across **25** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **25**
- 95% VaR breaches: **3**
- Observed breach rate: **12.0%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.