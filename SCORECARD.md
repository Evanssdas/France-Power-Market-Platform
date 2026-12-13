# France Power Forecast Scorecard

_Only forecasts marked **pre_auction** and later fully graded are included._

- Logged rows: **148**
- Official pre-auction rows: **25**
- Fully graded official rows: **23**

> **Sample warning:** fewer than 30 graded forecasts are available. The figures below are operational checks, not strong evidence of model skill.

## Model versus persistence

The persistence baseline uses the latest completed daily observation available at the 10:30 D-1 issue time (D-2).

| target | n | model MAE | baseline MAE | improvement | RMSE | bias | model wins |
|---|---:|---:|---:|---:|---:|---:|---:|
| demand (GW) | 23 | 1.57 | 3.54 | +55.6% | 2.23 | +0.70 | 82.6% |
| nuclear (GW) | 23 | 2.99 | 1.88 | -59.1% | 3.31 | +2.72 | 34.8% |
| wind (GW) | 23 | 1.38 | 2.76 | +50.1% | 1.78 | -0.15 | 73.9% |
| solar (GW) | 23 | 0.55 | 0.85 | +35.0% | 0.74 | -0.24 | 60.9% |
| hydro (GW) | 23 | 0.53 | 0.62 | +15.1% | 0.71 | +0.51 | 47.8% |
| residual (GW) | 23 | 3.12 | 3.48 | +10.3% | 3.74 | -2.14 | 56.5% |
| peak price (EUR/MWh) | 23 | 102.39 | 89.21 | -14.8% | 173.77 | -102.39 | 26.1% |

## Price direction

Directional accuracy versus the D-2 reference price: **52.2%** across **23** graded forecasts.

## Illustrative VaR backtest

- Observations with a usable risk record: **23**
- 95% VaR breaches: **3**
- Observed breach rate: **13.0%** (the model benchmark is approximately 5% over a large sample)

## Reading the table

- **Positive improvement:** the model beat persistence.
- **Negative improvement:** persistence was better; this must not be hidden.
- **Bias above zero:** the model tends to predict too high.
- **Bias below zero:** the model tends to predict too low.
- **Model wins:** percentage of individual days when the model absolute error was smaller.