# Has Summer Actually Gotten Hotter?

**Tirana · Group C · How sure are you?**

[**Live website**](https://elonaelon000.github.io/is-tirana-hotter-over-the-years/) · [Analysis notebook](notebooks/01_how_sure_are_you.ipynb) · [Merged monthly dataset](data/Tirana_Climate_Optimized_1961_2020.csv) · [Methods](docs/METHODS.md)

![Tirana and Mount Dajti website artwork](site/img/dajti-concept.webp)

*Homepage illustration of Tirana and Mount Dajti; it is not a weather observation.*

## The question

Have summers in Tirana changed, and how much confidence should we place in the difference? We compare two 30-year periods—**1961–1990** and **1991–2020**—using June, July and August. A hot day is one whose daily maximum temperature is **strictly above 35°C**.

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

## Repository

The website is in [`site/`](site/), the Python analysis and tests are in [`src/`](src/) and [`tests/`](tests/), and supporting research is in [`notebooks/`](notebooks/). This is a three-person group project; team contributions are tracked through each contributor's own commits and pull requests.

**Sources:** [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) · [Wikipedia Tirana](https://en.wikipedia.org/wiki/Tirana#Climate)
