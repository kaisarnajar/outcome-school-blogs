# How does the ARIMA model forecast a time series?

> **Step 1: Machine Learning Foundations** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/arima-time-series-forecasting)

## TL;DR
ARIMA is a classical statistical model that forecasts a time series from the pattern in its past values. It combines AutoRegressive (past values), Integrated (differencing to remove trend) and Moving Average (past errors) parts, configured as ARIMA(p, d, q). It is a common baseline for single series with a trend but no strong season.

## Key Concepts
- **Time series** — ordered values recorded over time (daily tea cups sold, temperature, monthly sales); order matters since yesterday affects today.
- **Forecasting** — predicting future values from past values (how many cups tomorrow), so we can plan and avoid waste.
- **AR (AutoRegressive)** — predicts the next value from past values of the same series (auto = self, regressive = predicting from other values).
- **I (Integrated)** — removes the trend via differencing.
- **MA (Moving Average)** — predicts using past errors of the model.
- **Stationary series** — behavior does not change over time; stable average, no endless rise or fall (flat road). Non-stationary has a trend (uphill road).
- **Differencing** — subtract the previous value from the current one, so we model the change.
- **Error** — gap between predicted and actual.

## How It Works

### AR part
- Customers have habits: high sales yesterday often means high today.
- Looks back at a few recent days to predict the next one; how many is set by **p**.

### I part
- ARIMA works best on stationary data; a growing trend makes it hard.
- Example: 100, 120, 138, 160 climbs, but differencing gives 20, 18, 22, which stays around 20.
- Number of differencing rounds is **d**.

### MA part
- Uses recent mistakes to correct the next prediction. Example: predicted 50, sold 56, error +6 (e.g. a nearby office meeting); the surprise adjusts the next forecast.
- Number of past errors used is **q**.

### Putting it together
1. Difference the raw series to make it stationary (I).
2. AR (past values) and MA (past errors) together predict the next change.
3. Add the predicted changes back to the last real value (undo differencing).
4. Result is the final forecast.

### p, d, q

| Value | Part | Meaning |
|---|---|---|
| p | AR | How many past values to use |
| d | I | How many times to difference |
| q | MA | How many past errors to use |

- ARIMA(2, 1, 1) = 2 past values, difference once, 1 past error.
- Choosing them is the main skill; usually try a few combinations and keep the best forecaster.

### Code (statsmodels)
```python
from statsmodels.tsa.arima.model import ARIMA

sales = [50, 55, 48, 60, 58, 62, 59, 65, 63, 70]
model = ARIMA(sales, order=(2, 1, 1))   # p=2, d=1, q=1
fitted_model = model.fit()
forecast = fitted_model.forecast(steps=3)  # next 3 days
```

### When to use
- A single numeric series over time with a clear pattern or trend but no strong repeating season.
- For strong seasonality (ice cream sales every summer) use SARIMA (Seasonal ARIMA), which adds seasons on top of ARIMA.

## Diagram(s)

### ARIMA pipeline
```mermaid
flowchart TD
    A["Raw time series with trend"] --> B["I: differencing<br/>make it stationary"]
    B --> C["AR: past values"]
    B --> D["MA: past errors"]
    C --> E["Forecast of the changes"]
    D --> E
    E --> F["Undo differencing"]
    F --> G["Final forecast"]
```

## Trade-offs & Pitfalls
- Non-stationary data (trend) is hard for ARIMA directly; differencing is needed.
- Not suited to strong repeating seasons; use SARIMA.
- Works on a single series of numbers; good as a baseline rather than a complex multi-feature model.
- Picking p, d, q requires trying combinations.

## FAQ
- Stationary series? → Behavior stays steady over time; a rising-sales series is non-stationary.
- Differencing? → Subtract previous value to model the change; count is d.
- ARIMA vs SARIMA? → SARIMA adds seasonality.
- Build in Python? → statsmodels ARIMA with `order=(p, d, q)`, `fit`, then `forecast(steps=n)`.

## Key Takeaways
- ARIMA = AR + I + MA, used for classical time series forecasting for decades (economics, sales, finance).
- AR uses past values (p), I differences the data (d), MA uses past errors (q).
- Differencing turns a trending series into a stable one.
- Forecast is made on the changes, then differencing is undone.
- ARIMA(p, d, q) tuning is the main skill.
- Use SARIMA when seasonality is strong.
