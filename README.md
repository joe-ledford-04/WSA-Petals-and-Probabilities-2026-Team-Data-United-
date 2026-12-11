
# WSA Petals and Probabilities 2026 — Team Data United

## Overview

This repository contains Team Data United's submission to the 2026 George Mason University Cherry Blossom Prediction Competition.

The official [GMU Cherry Blossom Competition repository](https://github.com/GMU-CherryBlossomCompetition/peak-bloom-prediction/blob/main/data/README.md) contains the competition rules and initial datasets.

Additional temperature data for 2025 was collected through the NOAA API, while forecasted spring temperatures for 2026 were obtained from AccuWeather.

## 2026 Predictions

| Location | Predicted Peak Bloom | Day of Year (DOY) |
|---|---|---:|
| Washington, DC | April 3 | 93 |
| Kyoto | April 2 | 92 |
| Liestal | April 7 | 97 |
| New York City | March 29 | 88 |
| Vancouver | April 8 | 98 |

## Modeling

### Quetelet Model

Our initial model was based on Quetelet's Law of Flowering Plants, which proposes that plants bloom after exposure to a predetermined accumulation of heat. This accumulation is calculated by summing squared mean daily temperatures (°C²) following the last frost.

However, historical flowering patterns may not adequately represent changing seasonal temperature conditions. Climate change continues to influence seasonal temperature patterns and flowering times.

To better capture these changes in our 2026 predictions, we transitioned to a Growing Degree Days (GDD) approach.

### Growing Degree Days (GDD) Model

Our initial GDD model regressed observed bloom dates on cumulative Growing Degree Days calculated up to the observed bloom date.

However, this introduced a data leakage problem because GDD accumulation was defined using the target variable itself: the observed bloom date.

This limitation motivated the development of a threshold-based phenology model that simulates bloom timing without directly relying on the observed bloom date during prediction.

### Thermal Threshold Phenology Model

This relatively simple heuristic phenology model performed particularly well during our modeling process.

The model captures the two-stage dormancy process associated with cherry blossom development:

1. Winter chilling
2. Spring heat accumulation

We use a simulation function to represent the chilling requirement and the subsequent Growing Degree Days required for flowering. The forcing requirement is estimated using historical observations.

However, modeling chilling and heat accumulation sequentially introduces a restrictive assumption. For example, this approach may overestimate bloom delays following unusually warm winters.

Phenological research suggests that heat accumulation can occur during late dormancy, allowing chilling and heat exposure to interact dynamically.

### Parallel Threshold Dormancy Model

The Parallel Threshold Dormancy Model builds upon the previous approach by attempting to capture the dynamic interaction between chilling and heat accumulation throughout the season.

Unlike the sequential model, this approach accounts for early-season warmth by allowing chilling and forcing processes to overlap.

Given changing climate conditions and the trend toward earlier flowering observed in recent years, capturing early-season warmth is an important consideration for accurate bloom prediction.

This approach aims to improve model robustness, better represent biological processes, and reduce the risk of overfitting historical observations.

