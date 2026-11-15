# Has Summer Actually Gotten Hotter?

**Tirana · Group C · How sure are you?**

[**Live website**](https://elonaelon000.github.io/is-tirana-hotter-over-the-years/) · [Analysis notebook](notebooks/01_how_sure_are_you.ipynb) · [Merged monthly dataset](data/Tirana_Climate_Optimized_1961_2020.csv) · [Methods](docs/METHODS.md)

![Tirana and Mount Dajti website artwork](site/img/dajti-concept.webp)

*Homepage illustration of Tirana and Mount Dajti; it is not a weather observation.*

## The question

Have summers in Tirana changed, and how much confidence should we place in the difference? We compare two 30-year periods—**1961–1990** and **1991–2020**—using June, July and August. A hot day is one whose daily maximum temperature is **strictly above 35°C**.

We split this into two questions:

- **Q1 — Hot days:** Did the probability of a day above 35°C change between the two periods?
- **Q2 — Mean vs. tail:** Did the typical summer day get hotter, did the hottest days get hotter, and did the tail change more than the mean?

We estimate the conditional probability `P(hot day | summer, period)`, not the probability that any random calendar day is hot.

## What the data shows

| Measure | 1961–1990 | 1991–2020 |
|---|---:|---:|
| Days above 35°C | 32 of 2,760 | 91 of 2,760 |
| Hot-day rate, 95% bootstrap range | 1.16% (0.65–1.70%) | 3.30% (1.92–5.04%) |
| Mean summer daily maximum | 28.11°C | 29.63°C |
| 95th percentile of daily maxima | 33.20°C | 34.60°C |

The hot-day rate difference is **+2.14 percentage points** (95% year-block bootstrap range **+0.65 to +3.95 pp**). The mean shifted by **+1.52°C** (+1.04 to +2.01°C), and the 95th percentile by **+1.40°C** (+0.80 to +2.20°C). The ranges support increases in this grid-cell series; they do **not** establish that the tail increased more than the mean.

![Observed hot-day rates and bootstrap ranges](assets/hot-days.svg)

![Annual summer maximum temperatures](assets/summer-years.svg)

## Data and method

The primary source is an [Open-Meteo historical-weather CSV](https://open-meteo.com/en/docs/historical-weather-api), recorded at the returned grid point **41.25°N, 19.75°E**. The [merged 1961–2020 table](data/Tirana_Climate_Optimized_1961_2020.csv) contains monthly Open-Meteo summaries alongside published [Tirana climate normals on Wikipedia](https://en.wikipedia.org/wiki/Tirana#Climate). Wikipedia's monthly reference values are repeated by month; they are **not** 180 independent yearly observations.

We use observed proportions, **10,000 whole-year bootstrap resamples**, and **10,000 year-label permutations** to show sampling variability. The permutation extreme-tail estimate is **0.0084** (Monte Carlo range 0.0067–0.0103), which is a test reference—not a forecast. [Read the methods and limitations](docs/METHODS.md).

The returned grid point is not a station in central Tirana, and the original CSV does not confirm the exact weather model requested. Wikipedia normals also require a same-period, same-metric source check before being used as validation of the gridded series.

The sections below describe each step in detail.

---

## Decisions fixed before the analysis

All definitions were fixed **before** looking at the results, so thresholds could not be adjusted afterwards to produce a more striking outcome.

| Decision | Choice | Rationale |
|---|---|---|
| Summer | June, July, August (92 days per year) | Standard climatological summer (JJA) |
| Hot day | Daily maximum **strictly greater than 35°C** (`> 35`, not `>= 35`) | Fixed threshold. The boundary matters: 3 days in 1961–1990 and 8 days in 1991–2020 reached exactly 35.0°C and are **not** counted |
| Periods compared | 1961–1990 vs. 1991–2020 | Two standard 30-year climate normal periods, following the WMO convention |
| Current year | Excluded | The current summer may be incomplete |
| Sampling unit | One **whole summer**, not one day | Days within the same summer are not independent |
| Resamples | 10,000 for every bootstrap and permutation | Stable percentile estimates |
| Random seeds | Fixed for each analysis | Identical results on every run |

## Data sources

**Open-Meteo historical weather (ERA5 reanalysis): primary source**

- File: [`raw/open-meteo-41.25N19.75E110m.csv`](raw/open-meteo-41.25N19.75E110m.csv)
- Grid point 41.25°N, 19.75°E, elevation 110 m, timezone `Europe/Tirane`
- 31,727 daily rows (1940–2026): daily maximum and minimum 2 m temperature (°C) and precipitation (mm)
- Used for all tests and uncertainty ranges

**Wikipedia climate normals for Tirana: sanity check only**

- Monthly reference values from the [Tirana climate box](https://en.wikipedia.org/wiki/Tirana#Climate), never used as evidence

**Merged monthly table**

- [`data/Tirana_Climate_Optimized_1961_2020.csv`](data/Tirana_Climate_Optimized_1961_2020.csv): 180 rows (60 years × June/July/August)
- Monthly ERA5 summaries (mean and absolute maximum, minimum, apparent temperature, humidity, precipitation, wind, sunshine, radiation, days above 35°C, monthly P95) next to the Wikipedia normals and their differences

## Data cleaning and preparation

The core principle: **missing data are never filled in (no imputation).** A missing value stays missing and is counted and reported.

| Step | What we do | Why |
|---|---|---|
| 1. Parse metadata | Read the three-line Open-Meteo preamble (coordinates, elevation, timezone) separately from the daily table | Keeps provenance with the data |
| 2. Validate structure | Reject duplicate dates, misaligned arrays, unexpected units (must be °C and mm) and unexpected timezones | Errors stop the pipeline instead of passing silently |
| 3. Convert types | `time` → datetime; temperatures → numeric; invalid values → `NaN` | Correct types and no hidden text values |
| 4. Keep raw data untouched | The raw file is never modified; all work happens on derived tables | Anyone can audit the original |
| 5. Audit coverage | Count missing dates and null maxima separately | Shows exactly where data are missing |
| 6. Filter | Keep June–August of 1961–2020 and label each year with its period | Defines the study window |
| 7. Nullable hot-day flag | `is_hot = temperature_2m_max > 35`; a missing maximum gives **NA**, never `False` | A missing day must not be counted as a cool day |
| 8. One row per summer year | `summer_year_table` reserves a row for every year, even incomplete ones | Missing years stay visible |
| 9. Document every field | [`data_contract.csv`](data_contract.csv) records type, unit, source and known gaps for each column | Transparency and reuse |

**Coverage:** the full archive has 5 null daily maxima, but none fall in the study summers. Each period has **2,760 valid summer days out of 2,760 expected** (30 years × 92 days).

## Statistical methods

Three descriptive, resampling-based methods. **No machine learning, no regression model and no forecasting.**

### 1. Base rate (empirical probability)

$$
\hat{p} = \frac{\text{hot days}}{\text{valid summer days}}
$$

Each rate is reported with its numerator and denominator, not only as a percentage.

### 2. Year-block bootstrap (uncertainty ranges)

1. Within each period, draw 30 whole summers with replacement.
2. Recompute the statistic (hot-day rate, mean, or 95th percentile).
3. Repeat 10,000 times.
4. The 95% range is given by the 2.5th and 97.5th percentiles of the 10,000 values (percentile bootstrap).
5. For differences, the two periods are resampled independently and subtracted draw by draw.

**Why whole years rather than days?** Days within a summer are correlated: heatwaves last several days, and a hot summer raises all of its days. Resampling 2,760 individual days would treat them as independent and give artificially narrow intervals, overstating our confidence. The summer is the natural independent unit.

### 3. Permutation test (chance reference)

1. Pool all 60 summers.
2. Shuffle the period labels at random, giving 30 summers to "early" and 30 to "late".
3. Recompute the hot-day rate difference.
4. Repeat 10,000 times. This simulates a world where the period has **no effect** (the null hypothesis of exchangeability).
5. Count how often a shuffled difference is at least as large in absolute value as the observed one (two-sided).

The add-one estimate **(k + 1) / (N + 1)** is conservative and never returns exactly zero. A **Wilson interval** reports the Monte Carlo error of this fraction, meaning how much it would vary with a different seed; it is not a climate uncertainty interval. The permutation result measures how unusual the observed difference is. It does not establish a cause and is not a simulation of future climate.

### 4. Annual anomaly stripes (descriptive only)

For each year, the website shows the summer mean daily maximum relative to the 1961–1990 baseline (28.11°C). For example, 2003 is +3.83°C, 2017 is +3.70°C and 2012 is +3.56°C. The stripes are a visual summary, not a trend test.

## Detailed results

**Q1: Hot days (> 35°C)**

| Period | Hot days | Valid days | Rate | 95% bootstrap range |
|---|---:|---:|---:|---|
| 1961–1990 | 32 | 2,760 | 1.16% | 0.65% – 1.70% |
| 1991–2020 | 91 | 2,760 | 3.30% | 1.92% – 5.04% |
| **Difference** (late − early) | | | **+2.14 pp** | **+0.65 to +3.95 pp** |

Permutation test: **0.0084** (Monte Carlo range 0.0067–0.0103). Under random shuffling of year labels, only about 84 in 10,000 arrangements produced a difference this large.

**Q2: Mean vs. tail**

| Measure | 1961–1990 | 1991–2020 | Change | 95% bootstrap range |
|---|---:|---:|---:|---|
| Mean summer daily maximum | 28.11°C | 29.63°C | **+1.52°C** | +1.04 to +2.01°C |
| 95th percentile of daily maxima | 33.20°C | 34.60°C | **+1.40°C** | +0.80 to +2.20°C |
| Tail shift minus mean shift | | | **−0.12°C** | −0.50 to +0.41°C |

## Decision rules: how we reach conclusions

The rule was fixed in advance:

> **A change is supported only if the whole 95% range lies above zero (or below zero). If the range includes zero, the answer is "we cannot tell."**

| Question | 95% range | Includes zero? | Conclusion |
|---|---|:---:|---|
| Did the hot-day rate change? | +0.65 to +3.95 pp | No | ✅ Hot days became more frequent. The permutation test (0.0084) independently agrees. |
| Did the mean daily maximum change? | +1.04 to +2.01°C | No | ✅ The typical summer day got hotter. |
| Did the hottest days (P95) change? | +0.80 to +2.20°C | No | ✅ The hot tail got hotter. |
| Did the tail warm more than the mean? | −0.50 to +0.41°C | **Yes** | ❓ We cannot tell. The evidence is consistent with the whole distribution shifting by a similar amount. |

The last row shows that the same rule is applied even when it does not give the more striking answer.

## Sanity check against Wikipedia normals

[`src/how_sure_weather/sanity.py`](src/how_sure_weather/sanity.py) compares the ERA5 monthly mean daily maximum with the Wikipedia normal for the same month.

| Month | Mean of (ERA5 − Wikipedia), 1961–2020 |
|---|---:|
| June | −2.67°C |
| July | −2.53°C |
| August | −2.65°C |

The ERA5 grid point is consistently about 2.5–2.7°C cooler than the published normals. This is plausible: reanalysis smooths local extremes, and the grid cell is not a city-centre station. Until the Wikipedia normal period, station and metric are verified, this is a **consistency check, not an independent validation**. The bootstrap ranges cover ERA5 sampling variability only; Wikipedia provides no uncertainty.

## Limitations: what we cannot claim

- **Not a station measurement.** ERA5 is a gridded reconstruction at 41.25°N, 19.75°E, not a thermometer in central Tirana, and the exact model used by the API is unconfirmed.
- **No causal attribution.** We describe a difference between periods, not why it occurred.
- **No forecast.** Nothing here predicts future summers.
- **Partial handling of dependence.** Year-block resampling handles correlation within a summer, but not all serial dependence between consecutive years.
- **Rare events give wide ranges.** With only 32 and 91 hot days, the rate intervals are necessarily wide.
- **Two-period comparison, not a trend test.** We compare two 30-year blocks and do not fit a trend over 1961–2020 (for example linear regression or Mann-Kendall with Sen's slope).
- **Wikipedia normals need verification** before the sanity check can count as independent.

## Reproducibility

- Raw data are kept unchanged in [`raw/`](raw/).
- The notebook reads cached files and makes no network requests.
- Fixed random seeds: `20261109` (hot-day bootstrap), `20261110` (permutation), `20261111` (temperature bootstrap), `20261112` (sanity bootstrap).
- [GitHub Actions](.github/workflows/checks.yml) runs the unit tests, checks the JavaScript syntax and validates the website on every push and pull request.

Requires Python 3.12:

```bash
git clone https://github.com/elonaelon000/is-tirana-hotter-over-the-years.git
cd is-tirana-hotter-over-the-years
python -m pip install -r requirements.txt

# Unit tests (synthetic data, checks the pipeline logic)
python -m unittest discover -s tests -v

# Check that the website has its required elements
python scripts/check_site_contract.py
```

Then open [`notebooks/01_how_sure_are_you.ipynb`](notebooks/01_how_sure_are_you.ipynb) and run all cells from a fresh kernel.

## Repository

The website is in [`site/`](site/), the Python analysis and tests are in [`src/`](src/) and [`tests/`](tests/), and supporting research is in [`notebooks/`](notebooks/). This is a three-person group project; team contributions are tracked through each contributor's own commits and pull requests.

```text
.
├── raw/                       # Unmodified Open-Meteo daily export (1940–2026)
├── data/                      # Merged monthly table: ERA5 summaries + Wikipedia normals
├── src/how_sure_weather/
│   ├── data.py                # Parsing, validation, coverage audit, summer-year table
│   ├── statistics.py          # Year-block bootstrap, permutation test, Wilson interval
│   ├── sanity.py              # ERA5 vs. Wikipedia monthly normals comparison
│   ├── wiki.py                # Extracts climate normals from cached Wikipedia HTML
│   ├── cache.py               # Local cache and manifest (URL, date, SHA-256)
│   └── charts.py              # Figure generation
├── notebooks/                 # Main analysis notebook (source of truth)
├── tests/                     # Unit tests for the pipeline
├── scripts/                   # Website contract check
├── site/                      # Static website (index.html, science.html, results.js)
│   └── img/dajti-concept.webp # Homepage illustration
├── assets/                    # README figures: hot-days.svg, summer-years.svg
├── docs/METHODS.md            # Methods and data notes
├── data_contract.csv          # Field-by-field data dictionary
└── requirements.txt
```

## Glossary

| Term | Meaning |
|---|---|
| **ERA5** | The ECMWF/Copernicus global climate reanalysis: a model-based reconstruction of past weather on a grid |
| **Reanalysis** | Past weather reconstructed by combining observations with a weather model |
| **WMO** | World Meteorological Organization, the UN agency for weather and climate. It defines 30-year "climate normal" periods such as 1961–1990 and 1991–2020 |
| **Climate normal** | The average of a variable over a standard 30-year period |
| **P95 / 95th percentile** | The value below which 95% of daily maxima fall; a measure of the hot tail |
| **Bootstrap** | Estimating uncertainty by repeatedly resampling the observed data with replacement |
| **Year-block bootstrap** | A bootstrap that resamples whole summers instead of individual days |
| **Permutation test** | Testing whether a difference could arise by chance by shuffling group labels |
| **Imputation** | Filling in missing values. This project never does it |
| **pp (percentage points)** | The arithmetic difference between two percentages (3.30% − 1.16% = 2.14 pp) |

**Sources:** [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) · [ERA5 (ECMWF / Copernicus, CC BY 4.0)](https://cds.climate.copernicus.eu/) · [Wikipedia Tirana](https://en.wikipedia.org/wiki/Tirana#Climate)
