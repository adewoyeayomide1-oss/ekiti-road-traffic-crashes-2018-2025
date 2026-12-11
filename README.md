# Road traffic crashes in Ekiti State, 2018 to 2025: statistical analysis, ARIMA forecast and Power BI dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![R](https://img.shields.io/badge/R-ARIMA%20forecasting-276DC3?logo=r&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Statistical%20tests-217346?logo=microsoftexcel&logoColor=white)
![Months](https://img.shields.io/badge/Months%20analysed-95-blue)

> My final-year statistics project. It analyses 95 months of Federal Road Safety Corps (FRSC) crash records for Ekiti State, from January 2018 to November 2025, with descriptive statistics, hypothesis tests and correlations in Excel, ARIMA forecasting in R, and a two-page Power BI dashboard.

![Dashboard overview](dashboard/01_overview.png)

## Table of contents

1. [Executive summary](#executive-summary)
2. [Business problem and objectives](#business-problem-and-objectives)
3. [Key questions answered](#key-questions-answered)
4. [Dataset overview](#dataset-overview)
5. [Data preparation and quality](#data-preparation-and-quality)
6. [Analysis workflow](#analysis-workflow)
7. [Descriptive results](#descriptive-results)
8. [Seasonality and correlation tests](#seasonality-and-correlation-tests)
9. [ARIMA forecasting](#arima-forecasting)
10. [Dashboard walkthrough](#dashboard-walkthrough)
11. [Headline findings](#headline-findings)
12. [Metric definitions](#metric-definitions)
13. [Limitations and caveats](#limitations-and-caveats)
14. [Possible next steps](#possible-next-steps)
15. [Repository structure](#repository-structure)
16. [How to use this project](#how-to-use-this-project)
17. [Tools and skills demonstrated](#tools-and-skills-demonstrated)
18. [About the author](#about-the-author)
19. [Acknowledgements and disclaimer](#acknowledgements-and-disclaimer)

---

## Executive summary

Between January 2018 and November 2025, Ekiti State recorded 711 road traffic crashes, 230 deaths and 1,844 injuries, an average of 7.5 crashes a month. Crashes peaked in 2021 with 139 (about 11.6 a month) and fell to about 5.2 a month in 2025. Two-thirds of crashes (66.5%) were classed as serious and one in five (20.3%) as fatal.

I tested whether crashes follow a seasonal pattern. They do not. A one-way ANOVA across quarters (p = 0.98) and a t-test between the rainy and dry seasons (p = 0.73) both found no significant difference, and the fourth quarter is not higher than the others.

I also fitted time series models in R. ARIMA(0,1,1) had the lowest AIC and its residuals passed the standard checks, but its 12-month forecast is a flat line at about 5 crashes a month with a very wide interval. I treat it as a rough indication, not a prediction, and the limitations section explains why.

The results are presented in a Power BI dashboard that can be filtered by year and by season.

## Business problem and objectives

Road safety agencies need to know how many crashes happen, how severe they are, whether the pattern is changing and whether particular times of year need extra attention. Monthly counts are easy to collect but are rarely tested properly for trend, seasonality or forecastability.

**Objectives**

1. Describe crash frequency, severity and casualties over 95 months.
2. Test whether crashes differ by quarter or by rainy and dry season.
3. Measure how crashes, vehicles involved, severity and casualties relate to each other.
4. Fit and check a time series model and produce a 12-month forecast with intervals.
5. Present the results in a dashboard that non-technical readers can filter by year and season.

## Key questions answered

| Question | Where to look | Short answer |
| --- | --- | --- |
| How many crashes, deaths and injuries were there? | Dashboard page 1; [Descriptive results](#descriptive-results) | 711 crashes, 230 deaths, 1,844 injuries |
| Which year was the worst, and how has it changed? | Yearly table below | 2021 with 139 crashes; about 5.2 a month in 2025 |
| How severe are the crashes? | Dashboard page 2 | 20.3% fatal, 66.5% serious, 13.2% minor |
| Is there a seasonal pattern? | [Seasonality and correlation tests](#seasonality-and-correlation-tests) | No significant quarterly or rainy/dry difference |
| What do the next 12 months look like? | [ARIMA forecasting](#arima-forecasting) | A flat forecast of about 5 a month with a wide interval |

## Dataset overview

| Item | Detail |
| --- | --- |
| Source | FRSC Ekiti State monthly crash records |
| Period | January 2018 to November 2025 |
| Grain | One row per month, 95 rows |
| Columns | 12 (10 recorded, plus season and quarter) |
| Totals | 711 crashes, 1,134 vehicles involved, 4,044 people involved, 1,844 injured, 230 killed |
| Typical crash | 1.6 vehicles, 5.7 people involved, 2.6 people injured |
| Availability | The raw data is not included in this repository. The figures reported here are from my analysis of those records |

**Data dictionary**

| Column | Meaning |
| --- | --- |
| MONTH | First day of the month |
| NO OF RTC | Number of road traffic crashes in the month |
| VEHICLE INVOLVE | Vehicles involved |
| TOTAL FATAL, TOTAL SERIOUS, TOTAL MINOR | Crashes classed by severity; the three add up to the crash total each month |
| NO OF PERSON | People involved |
| TOTAL INJURED | People injured |
| TOTAL KILLED | People killed |
| TOTAL CAUSALTY | Total casualties (the spelling is as in the source) |
| Season | Rainy (April to November, 64 months) or dry (December to March, 31 months) |
| Quarter | Calendar quarter, 1 to 4 |

## Data preparation and quality

| Check | What I found | How I handled it |
| --- | --- | --- |
| Zero-crash months | December 2022 and August 2023 show zero in every field | Kept and flagged as possible non-reporting. Without them the average would be about 7.6 instead of 7.5 |
| Casualty total | In October 2018, injured plus killed is 18 but total casualties is 19 | Left as recorded. The dashboard uses injured and killed separately |
| Minor crashes in 2024 | Only 1 of 84 crashes was classed as minor, against 5 to 27 a year before | Reported as recorded. Severity trends should be read with caution, since this may reflect a change in classification |
| Incomplete 2025 | Data stops in November | Yearly comparisons use monthly averages and rates, not raw totals |
| Severity counts | Fatal, serious and minor add up to the crash total in every month | No action needed |
| Derived fields | Season, quarter, year and month name | Added for the tests and the dashboard |
| Column names | Source headers contain typos (VEHICLE INVOLVE, TOTAL CAUSALTY) | Kept as is in my working file and labelled correctly in the dashboard |

## Analysis workflow

1. **Excel.** Cleaned and organised the monthly table, added season and quarter, and ran descriptive statistics, a correlation matrix, a one-way ANOVA, a t-test and pivot tables.
2. **R.** Tested stationarity, searched for the best ARIMA model, checked the residuals and produced a 12-month forecast (`notebook/arima_forecasting.ipynb`).
3. **Power BI.** Built a two-page dashboard with year and season slicers, and placed the R forecast chart on page 2.

## Descriptive results

Over the 95 months, monthly crashes average 7.48 (median 7, standard deviation 3.28, range 0 to 18). The busiest month was May 2021 with 18 crashes. The deadliest was January 2019, with 15 people killed.

| Year | Months | Crashes | Avg per month | Killed | Injured | Killed per 100 crashes | Fatal share of crashes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2018 | 12 | 71 | 5.92 | 31 | 233 | 43.7 | 21.1% |
| 2019 | 12 | 89 | 7.42 | 32 | 265 | 36.0 | 15.7% |
| 2020 | 12 | 94 | 7.83 | 25 | 213 | 26.6 | 20.2% |
| 2021 | 12 | 139 | 11.58 | 48 | 381 | 34.5 | 23.0% |
| 2022 | 12 | 83 | 6.92 | 38 | 173 | 45.8 | 26.5% |
| 2023 | 12 | 94 | 7.83 | 22 | 166 | 23.4 | 16.0% |
| 2024 | 12 | 84 | 7.00 | 25 | 280 | 29.8 | 21.4% |
| 2025 | 11 | 57 | 5.18 | 9 | 133 | 15.8 | 15.8% |
| **All years** | **95** | **711** | **7.48** | **230** | **1,844** | **32.3** | **20.3%** |

By calendar month, averages range from 6.25 (September) to 9.0 (June). With only 7 or 8 observations for each month, that is not strong evidence of a pattern.

## Seasonality and correlation tests

| Test | Result |
| --- | --- |
| One-way ANOVA across quarters | Quarterly means of 7.38, 7.67, 7.33 and 7.57 crashes; F = 0.05, p = 0.98 |
| Welch t-test, rainy vs dry season | Rainy 7.56 crashes a month (64 months) vs dry 7.32 (31 months); t = 0.35, p = 0.73 |

Neither test finds a significant seasonal difference, and the fourth quarter is not higher than the others. Average deaths per month are also similar: 2.33 in the rainy season and 2.61 in the dry season.

**Correlations (monthly data)**

| Pair | Correlation |
| --- | --- |
| Crashes and vehicles involved | 0.96 |
| Crashes and serious crashes | 0.80 |
| Fatal crashes and people killed | 0.80 |
| People injured and total casualties | 0.98 |

## ARIMA forecasting

The code is in `notebook/arima_forecasting.ipynb`, using the `tseries` and `forecast` packages in R.

**Stationarity.** The Augmented Dickey-Fuller test on the original series gives p = 0.22, so I differenced it once. After differencing, p is below 0.01.

**Model selection.** I searched ARIMA models with p and q from 0 to 3 and d of 0 or 1. ARIMA(0,1,1) had the lowest AIC (483.27). Its MA(1) coefficient is -0.78 (standard error 0.08).

**Diagnostics.** The Ljung-Box test on the residuals gives p = 0.72 at lag 6 and p = 0.38 at lag 12, and the Shapiro-Wilk test gives p = 0.55, so the residuals look like white noise.

**Forecast, December 2025 to November 2026**

| Month | Forecast | Lower 95% | Upper 95% |
| --- | --- | --- | --- |
| December 2025 | 4.98 | -1.06 | 11.02 |
| January 2026 | 4.98 | -1.20 | 11.16 |
| February 2026 | 4.98 | -1.34 | 11.30 |
| March 2026 | 4.98 | -1.48 | 11.44 |
| April 2026 | 4.98 | -1.61 | 11.57 |
| May 2026 | 4.98 | -1.75 | 11.70 |
| June 2026 | 4.98 | -1.87 | 11.83 |
| July 2026 | 4.98 | -2.00 | 11.96 |
| August 2026 | 4.98 | -2.13 | 12.08 |
| September 2026 | 4.98 | -2.25 | 12.21 |
| October 2026 | 4.98 | -2.37 | 12.33 |
| November 2026 | 4.98 | -2.49 | 12.44 |

![ARIMA forecast](figures/arima_forecast.png)

**How far to trust the forecast**

- An ARIMA(0,1,1) model produces a flat forecast by design, so the flat line is a property of the model and not evidence that crashes will stabilise.
- The forecast sits below the long-run average of 7.5 because the model tracks the recent low months.
- `auto.arima` chose a different model, ARIMA(3,0,0) with a mean of 7.3 (AIC 485.98), which would pull forecasts back toward about 7 a month. The two models are less than 3 AIC points apart, so neither is clearly better.
- The lower bounds are negative, which is impossible for counts, so the intervals are approximate.
- I did not test the forecast on held-out months.

## Dashboard walkthrough

The dashboard has two pages. Year and season slicers filter the visuals on both, except for the forecast image.

### Page 1: Crashes over time

- Four key figures: total crashes, people killed, people injured and average monthly crashes.
- A year-by-month table with colour shading, so busy and quiet months stand out.
- Average monthly crashes by year, with killed per 100 crashes as a line over the same years.
- A monthly trend line with a linear trend line and the overall average. The trend line is almost flat, with a very slight downward slope.

### Page 2: Seasons, severity and forecast

- A 100% stacked column chart of crash severity (fatal, serious and minor) by year.
- Average monthly crashes and deaths in the rainy and dry seasons, which show almost identical crash averages (7.56 and 7.32).
- The ARIMA fit and 12-month forecast from R. It is a static image, so it does not respond to the slicers.

![Seasons, severity and forecast](dashboard/02_seasons_severity_forecast.png)

## Headline findings

1. **Volume.** 711 crashes, 230 deaths and 1,844 injuries in 95 months, or about 7.5 crashes a month.
2. **2021 was the outlier.** It recorded 139 crashes, about 11.6 a month, compared with 5.2 to 7.8 a month in every other year.
3. **Crashes fell in 2025.** The first 11 months averaged about 5.2 a month, the lowest of any year, with 9 deaths.
4. **Severity.** About two-thirds of crashes were serious, one in five was fatal, and about 32 people died for every 100 crashes.
5. **No seasonality.** Quarterly and rainy versus dry comparisons show no significant differences.
6. **No clear overall trend.** The linear trend line is nearly flat across the 95 months.
7. **Vehicles and crashes move together.** The correlation between crashes and vehicles involved is 0.96.
8. **The forecast is uncertain.** ARIMA(0,1,1) gives about 5 crashes a month with an interval from about -1 to 11 or 12.

## Metric definitions

| Measure | Definition | All-years value |
| --- | --- | --- |
| Total Crashes | Sum of crashes in the current filter | 711 |
| People Killed | Sum of people killed | 230 |
| People Injured | Sum of people injured | 1,844 |
| AVG Monthly Crash | Crashes divided by the number of months in the filter | 7.48 |
| AVG Monthly killed | Average number of people killed per month | 2.42 |
| Killed Per 100 Crashes | People killed divided by crashes, multiplied by 100 | 32.3 |

## Limitations and caveats

- The data are monthly counts only, so the analysis cannot say anything about causes, locations, times of day or individual crashes.
- There is no exposure data such as traffic volume or population, so the figures are counts and not risk rates.
- 2025 has 11 months, so its total is not comparable with a full year.
- Possible under-reporting, including the two zero-crash months.
- Severity classification looks inconsistent in 2024, when almost no crashes were classed as minor.
- The rainy and dry groups are unequal in size (64 and 31 months).
- The ARIMA forecast has wide intervals, includes impossible negative values, and was not validated on held-out data. Two reasonable models disagree on where it should settle.
- This is an academic project. The figures are not official FRSC statistics.

## Possible next steps

- Hold out the last 12 months and compare ARIMA(0,1,1) with ARIMA(3,0,0) on forecast error.
- Fit a count model, such as Poisson or negative binomial regression, which suits monthly crash counts and cannot give negative values.
- Try a seasonal ARIMA and compare it with the models above.
- Add location, time-of-day and traffic-volume data to move from counts to risk rates.
- Rebuild the forecast as a native Power BI visual that responds to the slicers.

## Repository structure

```
ekiti-road-traffic-crashes-2018-2025/
├── README.md
├── notebook/
│   └── arima_forecasting.ipynb
├── figures/
│   └── arima_forecast.png
└── dashboard/
    ├── 01_overview.png
    └── 02_seasons_severity_forecast.png
```

The monthly FRSC data and the Power BI file are not included in this repository. The notebook keeps its saved outputs, and the dashboard is shown through the screenshots above.

## How to use this project

1. **Read the results.** This README holds the main statistics, tables and charts, and the dashboard screenshots are in `dashboard/`.
2. **Follow the forecast.** Open `notebook/arima_forecasting.ipynb` on GitHub. It keeps the saved output from each step, including the stationarity test, the model search, the diagnostics and the forecast.
3. **Rerun it with your own data.** The notebook expects a monthly table with the columns listed in the [data dictionary](#dataset-overview). Open it in Google Colab with an R runtime, upload your file and change the file path in the first cell.

## Tools and skills demonstrated

| Area | Tools and methods |
| --- | --- |
| Statistics | Descriptive statistics, correlation, one-way ANOVA, Welch t-test, stationarity testing, ARIMA modelling and residual diagnostics |
| R | `tseries`, `forecast`, `ggplot2` |
| Excel | Statistical analysis tools, pivot tables |
| Power BI | Measures, slicers, combination charts, conditional formatting |
| Data handling | Cleaning and validation, MySQL |
| Communication | Reporting a null result honestly and stating the limits of a forecast |

## About the author

**Adewoye Ayomide.** Statistics graduate and data analyst working with SQL, Excel and Power BI, now learning data engineering.

- LinkedIn: [ayomide-adewoye](https://www.linkedin.com/in/ayomide-adewoye-03b736323)
- Portfolio: [adewoye-ayomide.vercel.app](https://adewoye-ayomide.vercel.app/)
- GitHub: [adewoyeayomide1-oss](https://github.com/adewoyeayomide1-oss)
- Email: adewoyeayomide1@gmail.com

## Acknowledgements and disclaimer

The crash records come from the Federal Road Safety Corps (FRSC), Ekiti State. The project was supervised by Prof. Adeleke Ayantunji at Federal University Oye-Ekiti. This is an academic analysis, and the results should not be read as official statistics or as a prediction of future crashes.
