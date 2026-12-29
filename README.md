# Hospital waiting times in Norway

How long will I wait for planned hospital care, and where in Norway is the wait shorter?

This project uses open data from the Norwegian Institute of Public Health (FHI) to forecast the average wait per hospital trust and service, one four-month period ahead. The forecast can be searched by city.

![Average wait in Norway with forecast](figures/trend_and_forecast.png)

## Results

| Mean absolute error, test period 2024–2026 | Days |
|---|---|
| Baseline: same as last time | 29.2 |
| **Model** | **23.3** |

The model is about 20% more accurate than the baseline, on rows with an earlier value to compare with. On all test rows, its error is 24.1 days.

- **Some forecasts are much more reliable than others.** With a value from the previous period and at least 20 patients, the error is about 19 days. For the rest it is about 37 days. Every forecast is marked as reliable or not.
- **The gain is largest in small groups.** With 100 or more patients the model is only slightly better than the baseline (13 days against 14).
- **The choice of hospital can matter a lot.** Expected waits for cataract surgery range from 127 to 344 days between hospital trusts. For colonoscopy, the shortest waits are close to each other.

![Error by group size](figures/error_by_group_size.png)

## Example

```python
find("Bergen", "koloskopi")   # colonoscopy
```

```
Bergen, Haraldsplass Diakonale Sykehus AS: about 38 days, range 33–50
Bergen, Helse Bergen HF: about 39 days, range 32–45

Shortest expected wait in Norway (reliable forecasts only):
Diakonhjemmet sykehus A/S   Oslo                                          32
Sykehuset Innlandet HF      Lillehammer, Gjøvik, Hamar, Elverum, Tynset   33
...
```

## Notebooks

| Notebook | What it does |
|---|---|
| [01_exploration_and_model](notebooks/01_exploration_and_model.ipynb) | Data quality, cleaning, seasonality, baseline, first and second model |
| [02_forecast_autumn_2026](notebooks/02_forecast_autumn_2026.ipynb) | Forecast for September to December 2026, with ranges and charts |
| [03_find_a_hospital](notebooks/03_find_a_hospital.ipynb) | Search by city and service |

## Method

1. **Clean:** remove totals and pooled private clinics, drop rows with no target, and merge duplicates with a patient-weighted average. This leaves 50,094 rows from 2012 to 2026.
2. **Features:** last known wait, its age, the wait one year ago, the national average for the service, and the season. All of them are known before the forecast period.
3. **Model:** gradient boosting (`HistGradientBoostingRegressor`), weighted by number of patients. Two quantile models give the range.
4. **Test:** train before 2024, test on 2024 to 2026.

## Limitations

- The forecast is an average for a hospital trust, not a date for one patient. **This is not medical advice.** Official waiting times are on [helsenorge.no](https://www.helsenorge.no/velg-behandlingssted/).
- 43% of the source rows have no value, because FHI hides small groups.
- FHI reports by hospital trust, and one trust can cover several cities. The city mapping was made by hand, and a service may not be offered in every city listed.
- New services and small groups are hard to predict.
- Figures for Central Norway in 2022–2024 are affected by known reporting problems after a change of patient record system.
- Features were chosen while looking at the test period, so the real error may be somewhat higher.
- The model shows patterns, not the causes of waiting.

## Checking the forecast

The forecast for September to December 2026 was made in December 2026, before FHI published this data. The national average is expected to be about **104 days**, against 113 one year earlier.

FHI's monthly figures for September to November 2026 show almost no change from 2025. They measure waiting differently, but they suggest that the forecast may be too optimistic. The result will be added here when the data is published.

## Run it yourself

1. Download the two Excel files listed in [data/README.md](data/README.md) into the `data` folder.
2. Install the packages and start Jupyter:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

3. Run the notebooks in order: 01, 02, 03.

## Data source

Norwegian Institute of Public Health (FHI), Norwegian Patient Registry (NPR): [Nedlasting av data](https://www.fhi.no/he/npr/statistikk-npr/nedlasting-av-data/). FHI is not responsible for the analysis in this project.
