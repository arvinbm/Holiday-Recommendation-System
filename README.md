# Holiday Recommendation System

A command-line tool that recommends US holiday destinations based on your weather preferences. Tell it your ideal season, temperature range, and precipitation levels — it trains a seasonal machine learning model on 25 years of historical weather data and suggests the three best-matching states, ranked by proximity to your location.

Built for CMPT-353 (Computational Data Science) at Simon Fraser University.

---

## How It Works

**Data pipeline → Model training → CLI recommendation**

1. **ETL Pipeline (SFU Spark Cluster):** Six scripts extract and clean 25 years (1997–2022) of GHCN weather data from SFU's compute cluster using PySpark. The pipeline produces `weather_final.csv` — monthly averages of max temp, min temp, precipitation, snowfall, and snow depth per US state.

2. **Seasonal ML Models:** On each run, the app trains a `VotingClassifier` (Gaussian Naïve Bayes + linear SVM + Random Forest) on data filtered to the user's chosen season. Four separate models cover spring (Apr–Jun), summer (Jul–Sep), fall (Oct–Dec), and winter (Jan–Mar).

3. **Recommendation + Distance Ranking:** Temperature values are randomized within the user's specified range to generate diverse predictions across states. Results are ranked by distance from the user's coordinates using the haversine formula, so the closest matching states surface first.

---

## Setup

**Requirements:** Python 3.9+, `pip`

```bash
git clone https://github.com/arvinbm/Holiday-Recommendation-System.git
cd Holiday-Recommendation-System

pip install pandas scikit-learn numpy pyspark
```

---

## Usage

```bash
python3 holiday_location_recommendation.py 01-Data-Cleaning/weather_final.csv
```

The CLI prompts for:

| Input | Description |
|---|---|
| Season | `spring`, `summer`, `fall`, or `winter` |
| Temperature unit | `celsius` or `fahrenheit` |
| High temp range | Min and max values for daily highs |
| Low temp range | Min and max values for daily lows |
| Precipitation | Desired monthly precipitation (mm) |
| Snowfall | Desired monthly snowfall (mm) |
| Snow depth | Desired monthly snow depth (mm) |
| Latitude / Longitude | Your current location (used for distance ranking) |

All inputs are validated — the CLI re-prompts on invalid entries.

**Output:** Three recommended US states ranked nearest to farthest from your location.

---

## ETL Pipeline

The `01-Data-Cleaning/` folder contains six scripts that build `weather_final.csv` from scratch. You only need to run these if you want to rebuild the dataset; the cleaned file is already included.

| Script | What it does |
|---|---|
| `01-ghcn_extracter.py` | Extracts GHCN weather data from SFU Spark cluster (run with `spark-submit`) |
| `02-open_cluster.py` | Inspects extracted `.json.gz` files on the cluster to verify format |
| `03-combine_json_parts.py` | Merges 32-part `.json.gz` chunks (per 2-year range) into a single CSV |
| `04-clean_combined_json_gz.py` | Cleans and pivots the combined CSV — one row per state per month |
| `05-combine_all_years.py` | Concatenates all 2-year CSVs into `combined_data.csv` (1997–2022) |
| `06-add_ghcn-states.py` | Joins state codes to state names, producing the final `weather_final.csv` |

Data was extracted in 2-year increments (each extraction takes ~5 minutes on the cluster). The pipeline processes five weather features — `TMAX`, `TMIN`, `PRCP`, `SNOW`, `SNWD` — pivoted across 12 months per station.

---

## Project Structure

```
Holiday-Recommendation-System/
├── holiday_location_recommendation.py   # Main entry point — CLI + model training + prediction
├── distance_feature.py                  # Haversine distance ranking helper
├── state_location.csv                   # Lat/lon coordinates for each US state
├── final_report.pdf                     # Project report
└── 01-Data-Cleaning/
    ├── weather_final.csv                # Cleaned dataset (25 years, US states)
    ├── 01-ghcn_extracter.py
    ├── 02-open_cluster.py
    ├── 03-combine_json_parts.py
    ├── 04-clean_combined_json_gz.py
    ├── 05-combine_all_years.py
    └── 06-add_ghcnd-states.py
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Data extraction | Python, PySpark, SFU Spark cluster |
| Data processing | pandas, NumPy |
| Machine learning | scikit-learn — `VotingClassifier` (GaussianNB + SVC + RandomForestClassifier) |
| Distance ranking | Haversine formula |
| Dataset | NOAA GHCN (Global Historical Climatology Network), 1997–2022 |
