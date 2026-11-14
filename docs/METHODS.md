# Methods and data notes

## Inputs and join
The primary daily Open-Meteo export is stored as `raw/open-meteo-41.25N19.75E110m.csv` (31,727 returned dates, 1940–2026). The working monthly file `data/Tirana_Climate_Optimized_1961_2020.csv` contains 180 year-month rows (60 years × June, July, August). The original grid point is 41.25°N, 19.75°E and the file identifies timezone Europe/Tirane. The specific API model-selection argument cannot be independently verified from the CSV metadata.

A daily observation is not the same as a monthly normal. Wikipedia climate-normal values are reference rows for a calendar month; after a month-key merge, the same reference value repeats in each year's matching month. These repeated values must not be counted as separate station observations, and a same-year comparison is valid only when the normal period and underlying station/metric have been verified.

## Preparation
Parse the three-line Open-Meteo metadata preamble; read daily temperatures in °C. Convert `time` to a date, retain all raw rows unchanged, then select June–August in 1961–2020 for the two 30-year comparisons. Identify and count missing dates and null maxima; do not fill them or classify them as non-hot. A hot day satisfies `temperature_2m_max > 35`, not `>= 35`. Exclude any current-period summer from the fixed comparison.

## Statistical questions
**Q1 — Hot days.** Each period's numerator is the count of valid summer days with daily maximum over 35°C. Its denominator is the number of valid summer maxima. Bootstrap 30 whole summer years **with replacement** independently within each period (10,000 draws; fixed seed), then take the 2.5th and 97.5th percentiles for each rate and their difference. For the chance reference, permute labels across 60 whole summer years 10,000 times and mark the observed difference on the shuffled distribution. The permutation fraction quantifies the extremeness under the chosen exchangeability assumption; it does not prove a causal mechanism.

**Q2 — Mean and tail.** Pool the daily summer maxima separately in each period and compute the mean and empirical 95th percentile. Bootstrap the difference between periods by whole year. A 95% interval spanning zero does not support a definite change. The contrast between the P95 shift and the mean shift is **−0.12°C** with 95% interval **−0.50 to +0.41°C**; we therefore cannot show the tail changed more than the mean.

## Evidence and limits
The empirical hot-day rates are 32/2,760 and 91/2,760; each period has 2,760 valid summer daily maxima. The rate difference is **+2.14 pp** (95% year-block interval **+0.65 to +3.95 pp**). The mean difference is **+1.52°C** (**+1.04 to +2.01°C**); the P95 difference is **+1.40°C** (**+0.80 to +2.20°C**). The whole-year permutation estimate is **0.0084** (finite-run Monte Carlo range **0.0067 to 0.0103**). No machine learning is used.

Year-block resampling respects day clustering within a summer but does not account for all serial dependence, grid reconstruction error, or spatial mismatch. ERA5-style gridded reconstructions are not station measurements; the exact weather model in the uploaded export is unconfirmed. The Wikipedia climate-box normal years, source and station must be checked against the specific metric before the sanity check is reported as an independent finding.
