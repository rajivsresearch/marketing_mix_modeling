# Marketing Mix Modeling

An exploratory Bayesian marketing mix modeling (MMM) project using PyMC
Marketing. It examines how investment across TikTok, Facebook, and Google Ads
relates to sales over time.

## Analysis

The analysis is in [`notebooks/01_data_exploration.ipynb`](notebooks/01_data_exploration.ipynb).
It loads and explores the data, checks for missing values, then fits an MMM
with geometric adstock, logistic saturation, and yearly seasonality. The
notebook visualizes actual and expected sales with a 94% prediction interval,
shows a waterfall decomposition of model contributions, and estimates
posterior return on ad spend (ROAS) by channel.

## Data

Place `marketing_mix.csv` in the `data/` directory. The notebook expects these
columns: `Date`, `TikTok`, `Facebook`, `Google Ads`, and `Sales`.

The dataset is from [Marketing Mix Dataset on Kaggle](https://www.kaggle.com/datasets/orosas/marketing-mix-dataset).

## Setup and run

This project requires Python 3.12 and uses `uv` for dependency management.

```powershell
uv sync
```

Open `notebooks/01_data_exploration.ipynb` in VS Code or another Jupyter
environment, select the project `.venv` Python kernel, and run the notebook
cells in order.
