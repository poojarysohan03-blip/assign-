# Milestone 2: EDA and Feature Engineering on Citi Bike Trips

Exploratory data analysis and feature engineering on 107,726 Citi Bike trips taken in Jersey City and Hoboken, New Jersey, in July 2025: cleaning the raw data, finding when, where and how people ride, and building 17 new features.

## Files

| File | Description |
|---|---|
| `citibike_eda.ipynb` | The full analysis: loading, cleaning, EDA, feature engineering and conclusions, with all outputs and plots saved |
| `JC-202507-citibike-tripdata.csv` | Original dataset, unchanged (107,726 rows, 13 columns, 23 MB) |
| `citibike_jc_202507_cleaned.csv` | Cleaned dataset with engineered features (107,373 rows, 30 columns, 31 MB) |

## Dataset

- **Source:** Citi Bike system data, https://s3.amazonaws.com/tripdata/index.html (link 3 in the assignment list), file `JC-202507-citibike-tripdata.csv.zip`. Citi Bike is operated by Lyft and publishes every trip.
- **Domain:** urban transportation. Each row is one bike-share trip.
- **Columns:** ride_id, rideable_type, started_at, ended_at, start_station_name, start_station_id, end_station_name, end_station_id, start_lat, start_lng, end_lat, end_lng, member_casual. The notebook explains each one.

## Objectives

1. Load and inspect the data.
2. Find and fix missing values, duplicates, wrong data types, inconsistent categories and invalid records.
3. Explore single variables, pairs of variables and multiple variables with statistics and plots.
4. Engineer at least 10 meaningful features and validate them.
5. Document the findings, assumptions and limitations.

## Methodology

1. **Understanding:** shape, columns, data types, sample rows and memory use (61.7 MB in memory).
2. **Cleaning:**
   - Converted `started_at` and `ended_at` from text to dates.
   - Dropped 338 trips with no end station. Their median length is 49 minutes against 6.4 for other trips, so they are lost or undocked bikes.
   - Dropped 13 trips that started in June.
   - Dropped 2 trips over 24 hours.
   - Checked for duplicates and inconsistent station names, IDs and coordinates; there were none.
3. **Outliers:** IQR rule and box plots. The IQR rule flags every trip over 20 minutes, so a domain rule (24 hours) is used instead, and no trip has an impossible speed.
4. **EDA:** descriptive statistics, 15 plots (histograms, bar charts, box plots, line charts, scatter plots, heatmaps) and 13 written observations.
5. **Feature engineering:** 17 features, each checked for type, missing values and valid ranges, plus a check of how well each separates members from casual riders and a note on data leakage.

## Key findings

- Trips are short: median 6.4 minutes and 1.06 km, and 73.7% are under 10 minutes.
- Members make 73.9% of trips; e-bikes carry 61.6%.
- Casual riders ride longer (median 8.7 vs 5.8 minutes) but not much further (1.25 vs 1.01 km).
- E-bikes are almost 40% faster than classic bikes (median 12.5 vs 9.1 km/h, straight line).
- Demand peaks at 17:00; 32.8% of trips start between 16:00 and 19:59. Members also have an 8:00 commute peak.
- Casual riders make 23.0% of weekday trips but 35.3% of weekend trips, and members made only 54.0% of trips on July 4.
- After allowing for July 2025 having five Tuesdays, Wednesdays and Thursdays, Wednesday and Friday are the busiest days (about 3,720 trips a day), and Sunday and Monday the quietest (about 3,160).
- 9.6% of casual trips are round trips, against 2.7% of member trips.
- The top 10 of 84 stations account for 24.1% of trip starts, led by Grove St PATH.

## Engineered features

| Feature | Type | Description |
|---|---|---|
| `duration_min` | Date/time | Trip length in minutes |
| `distance_km` | Math | Straight-line (haversine) distance from start to end |
| `speed_kmh` | Math | Distance divided by duration |
| `start_hour` | Date/time | Hour the trip started |
| `start_weekday` | Date/time | Day name the trip started |
| `is_weekend` | Date/time | 1 for Saturday and Sunday |
| `is_holiday` | Domain | 1 for trips on July 4 |
| `time_of_day` | Binning | Night, morning peak, midday, evening peak, late evening |
| `is_member` | Encoding | 1 for members, 0 for casual riders |
| `is_electric` | Encoding | 1 for e-bikes, 0 for classic bikes |
| `start_city` | Categorical | Jersey City or Hoboken, from the station ID prefix |
| `end_city` | Categorical | Jersey City, Hoboken or New York City |
| `is_cross_city` | Domain | 1 if the trip ends in a different city |
| `is_round_trip` | Domain | 1 if the trip ends at its start station |
| `start_station_trips` | Aggregation | Number of July trips from the start station |
| `route_trips` | Aggregation | Number of July trips on the same route |
| `duration_bucket` | Binning | Under 5, 5-15, 15-30, 30-60, over 60 minutes |

When predicting whether a rider is a member, leave out `is_member` and `member_casual` (they are the target). When predicting trip duration, leave out `duration_min`, `speed_kmh`, `duration_bucket` and `ended_at`.

## Dataset dimensions

| | Rows | Columns |
|---|---|---|
| Original | 107,726 | 13 |
| Final | 107,373 | 30 |

## How to run

The notebook is saved with all outputs, so it can be read on GitHub without running anything. To run it yourself:

1. Install Python 3 and the libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

2. Open the notebook from this folder, so the CSV is found:

```bash
jupyter notebook citibike_eda.ipynb
```

3. Choose **Run All**. The notebook recreates `citibike_jc_202507_cleaned.csv`.

To run it in Google Colab instead, upload `citibike_eda.ipynb` and `JC-202507-citibike-tripdata.csv`, then choose **Runtime > Run all**.

Tested with pandas 2.2 and 3.0; both give the same cleaned dataset.

## Uploading to GitHub

The cleaned CSV is 31 MB. GitHub's website only accepts files up to 25 MB, so add the files with `git push` (or GitHub Desktop), which accepts files up to 100 MB:

```bash
git add .
git commit -m "Add Milestone 2"
git push
```
