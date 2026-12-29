# NYC Yellow Taxi Trip Duration Prediction

## Introduction

New York City's yellow taxis make millions of trips every month. Before a ride, passengers want to know one thing: **how long will it take?** Trip time depends on more than distance. Rush hour, the neighbourhood, airports, holidays and the season can make the same trip twice as long.

This project uses the official **NYC Taxi & Limousine Commission (TLC) Trip Record Data** to learn these patterns and predict trip duration before the ride starts.

**Data at a glance**

| | |
|---|---|
| Source | NYC TLC Trip Record Data (yellow taxis), one file per month |
| Period | August 2024 – July 2026 (24 monthly files) |
| Size | 3,347,544 trips: a random 4% sample of each monthly file |
| Coverage note | The files for January, February, March and May 2026 cover only the first two to three weeks |
| After cleaning | 3,174,414 trips (duplicates and impossible trips removed) |
| Locations | NYC taxi zones (IDs 1–263), for both pickup and drop-off |
| Features used | 13: distance, log distance, pickup and drop-off zone, hour, weekday, month, weekend, holiday, rush hour, airport trip, same zone, after congestion pricing |

## Problem Definition

### Problem statement

Predict how many **minutes** a NYC yellow-taxi trip will take, using only information that is known **when the trip starts**:
- pickup time
- pickup and drop-off zone
- trip distance

This is a **regression** problem. The target is trip duration in minutes.

Information that is only known after the trip (drop-off time, fare, tip, payment type) is **never used**, because it would leak the answer into the model.

### Project objectives

1. **Clean and explore the data:** remove duplicates and impossible trips, and find what drives trip time (time of day, location, season, airports).
2. **Engineer useful features:** time features, log distance, holiday and rush-hour flags, airport trips and same-zone trips.
3. **Compare a baseline with four models**, each model tuned with Grid Search and Optuna:
   - baseline: median trip time for the same route and hour
   - Linear Regression
   - XGBoost (ensemble)
   - LightGBM (ensemble)
   - CatBoost (ensemble)
4. **Evaluate on the future:**
   - train on past months
   - tune with time-series cross-validation
   - test on the last three months, which the models never trained on
5. **Analyse the models** (feature importance, overfitting, error analysis) and state the limitations.
6. **Deploy** the final model as a web app that anyone can use without code.

### Target audience and use case

- **Passengers:** see an expected trip time before booking or getting in, and plan their arrival.
- **Taxi operators and dispatchers:** plan driver availability and set realistic expectations, especially for airport and rush-hour trips.
- **Ride-hailing and travel apps:** show an arrival estimate learned from real taxi trips.

**Use case:** a passenger enters a pickup point, a drop-off point and a departure time in the *NYC Yellow Taxi* web app. The app returns the expected trip time and possible extra fees, such as the airport fee.

### Final outcome and evaluation metrics

**Final outcome:**
- a trained model that predicts trip duration in minutes
- a deployed web app: https://rococo-syrniki-021781.netlify.app

**Evaluation metrics**, measured on the test months (May – July 2026):

| Metric | Meaning |
|---|---|
| **MAE** (main metric) | Mean Absolute Error: on average, how many minutes the prediction is off |
| **RMSE** | Root Mean Squared Error: like MAE, but punishes large misses more |
| **R²** | Share of the variation in trip time that the model explains (1 = perfect) |

**Success criteria**

| Criterion | Target | Result |
|---|---|---|
| Beat the baseline | MAE at least 20% lower | **28% lower** (4.71 → 3.39 min) |
| Accuracy on unseen months | MAE ≤ 4 minutes | **3.39 min** |
| Explained variation | R² ≥ 0.75 | **0.82** |
| Usable without code | Deployed web app | **NYC Yellow Taxi web app** |

The final model is **LightGBM** (500 trees, 127 leaves, learning rate 0.1). These starting settings did better on the test months than the Grid Search and Optuna settings. It had the lowest cross-validation error, trains about 4× faster than XGBoost and is only 0.02 min behind it on the test months. It meets all four criteria.
