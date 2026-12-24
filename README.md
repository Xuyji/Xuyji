# Ranphy Reyes

Data scientist working on forecasting, causal inference and experimentation. I also build the
pipelines and services that data products run on.

I set decision rules before I see results, compare every model with a simple baseline, and publish
what didn't work.

**[MetroPulse dashboard](https://xuyji.github.io/metropulse/site/index.html)** ·
**[MetroPulse technical report](https://xuyji.github.io/metropulse/docs/research_report.html)** ·
**[Ads Marketplace Lab report](https://htmlpreview.github.io/?https://github.com/Xuyji/Ads-Marketplace-/blob/main/adsmarket-lab/outputs/report.html)**

## Data science

### [MetroPulse](https://github.com/Xuyji/metropulse): forecasting NYC ride-hail demand

Hourly Uber and Lyft pickup forecasts for New York City's 263 taxi zones, from 715.5 million public
trip records (2023–2025).

- **Forecast:** 10.3% error (WAPE) one hour ahead on a 2025 test year scored once. That is 0.67× the
  error of "same hour last week" (95% interval 0.63–0.71).
- **Check on new data:** on January–October 2026, scored once with a frozen model, it kept its
  advantage over that baseline, and its 80% intervals covered 79.4% of outcomes overall. In 2025 the same
  method covered far less at the airports (LaGuardia 52.9%, JFK 59.5%).
- **Causal study:** pickups in Manhattan's congestion-charge zone fell 14.3% relative to the outer
  boroughs in 2025. The pre-registered checks fail, because the decline began before the charge, so I
  report an association and not an effect.
- **Limits:** a replay of historical data, not a deployed system. The fleet-planning results are simulated.

Python · DuckDB · LightGBM · statsmodels · SciPy/HiGHS · FastAPI · Streamlit · Docker

[Dashboard](https://xuyji.github.io/metropulse/site/index.html) ·
[79-second recording](https://xuyji.github.io/metropulse/docs/media/walkthrough.webm) ·
[Release 1.0.0](https://github.com/Xuyji/metropulse/releases/tag/v1.0.0) ·
[Executive report](https://xuyji.github.io/metropulse/docs/executive_report.html) ·
[Policy study](https://xuyji.github.io/metropulse/docs/policy_report.html)

### [Ads Marketplace Lab](https://github.com/Xuyji/Ads-Marketplace-): when do ad measurements go wrong?

**Simulated:** a search-ads marketplace where the true effect of every change is known, so each
measurement method can be graded against it.

- **Experiment design:** randomizing by search query measured a +9.5% revenue lift when the truth was
  +4.1%, because both test arms shared advertiser budgets. Splitting each budget between the arms
  measured +4.1%.
- **Attribution:** last-tap attribution credited brand-keyword ads with 4.6× their true effect. A 10%
  holdout test came within 2% of the truth.
- **Forecasting:** 3.7% error on a rolling revenue backtest, but the 80% intervals covered only 71%.

**Real data, reported separately:** 14 million users from Criteo's public randomized ad tests.

- **Effect:** being eligible for ads raised site visits by 0.7 to 1.0 points from 3.8%. My planned balance check
  passed, but the simple and adjusted estimates disagree, so I report both and say why.
- **Selection bias:** comparing people who saw ads with people who didn't suggested +37.9 points. The randomized
  estimate per person who saw one was +28.7.
- **Targeting:** an uplift model was not better than ranking users by predicted visit rate.

Python · scikit-learn · statsmodels · pandas · SQL

[Interactive report](https://htmlpreview.github.io/?https://github.com/Xuyji/Ads-Marketplace-/blob/main/adsmarket-lab/outputs/report.html) ·
[Business memo](https://github.com/Xuyji/Ads-Marketplace-/blob/main/adsmarket-lab/docs/memo.md) ·
[Real-data results](https://github.com/Xuyji/Ads-Marketplace-/blob/main/adsmarket-lab/docs/criteo_results.md)

## Data and backend engineering

| Project | What it does | Stack |
|---|---|---|
| [Streaming Pipeline](https://github.com/Xuyji/Streaming-Pipeline) | Turns generated music-play events into trending charts, daily play counts and listening sessions, handling duplicate and late events. On one 4-CPU machine it kept up with 4,000 events per second (the highest rate tried), and lost nothing when Spark was killed ([benchmark](https://github.com/Xuyji/Streaming-Pipeline/blob/main/docs/benchmark.md)) | Java 17, Kafka, Spark, Flink, Cassandra |
| [KeyFront](https://github.com/Xuyji/KeyFront) | License server that releases media keys only to trusted devices. Profiling led to a fix that raised throughput about 1.65× on one machine ([write-up](https://github.com/Xuyji/KeyFront/blob/main/PERFORMANCE.md)) | Java 21, SQL (H2), JFR |
| [Catalog Services](https://github.com/Xuyji/Catalog-Services) | Validates music catalog files and imports them into Cassandra, 5.2 times faster after profiling, plus APIs that serve charts and track metadata | Java 17, Spring Boot, Dropwizard, Cassandra, AWS Lambda |

Class notebooks are in [Coursework](https://github.com/Xuyji/Coursework). A good one to start with is
[how commodity prices reach grocery shelves](https://github.com/Xuyji/Coursework/blob/main/Projects/Final_project.ipynb).
