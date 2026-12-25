# Data Project

Exploratory Data Analysis (EDA) of three wearable/health datasets: LifeSnaps, Kaggle Fitbit, and PMData. The goal is to understand raw data quality, distributions, missingness, and per-user/per-day coverage before downstream persona modeling.

## Datasets

| Dataset | Source | Contents |
|---|---|---|
| LifeSnaps | Fitbit + SEMA self-reports | Daily and hourly Fitbit metrics, PANAS, personality, transtheoretical model (TTM) stages |
| Kaggle Fitbit | Fitbit | Activity, sleep, and heart rate records |
| PMData | PMSys (professional soccer players) | Wellness, session RPE (SRPE), injury, exercise, sleep, heart rate |

## Project Structure

```
data_project/
├── data/            # raw datasets (zips + extracted folders)
├── EDA/             # raw EDA notebooks, one per dataset
├── preperation/     # data preparation notebooks
├── mining/          # persona finding notebooks
├── figures/         # generated EDA figures (raw_<dataset>/)
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv data_env
# Windows
data_env\Scripts\activate
# macOS / Linux
source data_env/bin/activate

pip install -r requirements.txt
```

## Running the Notebooks

Run Jupyter from the project root so the `data/` paths resolve correctly:

```bash
jupyter notebook EDA/
```

## Notebooks

- `EDA/Raw_EDA_LifeSnaps.ipynb` - LifeSnaps raw EDA
- `EDA/Raw_EDA_Kaggle_Fitbit.ipynb` - Kaggle Fitbit raw EDA
- `EDA/Raw_EDA_PMData.ipynb` - PMData raw EDA
- `preperation/Preparation.ipynb` - data preparation and cleaning
- `mining/Personas.ipynb` - persona finding

## Generated Figures

Each raw EDA notebook writes figures to `figures/raw_<dataset>/`. Figure types include:

- `*_rows_per_id.png` - number of records per user/id
- `*_records_per_day.png` - number of records per day
- `*_distributions.png` - feature distributions
- `*_correlation.png` - correlation heatmaps
- `*_missing.png` - missing-value summaries
- `*_categories.png` - categorical value counts

## Requirements

See `requirements.txt`:

- numpy
- pandas
- matplotlib
- seaborn
- ipykernel
- nbformat
- nbconvert

## Notes

- The `data_env/` virtual environment and large raw archives in `data/` are git-ignored.
- Notebooks assume the working directory is the project root.