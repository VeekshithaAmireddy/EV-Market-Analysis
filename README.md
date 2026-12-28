# EV market analysis

A segmentation study for an electric vehicle market entry: cluster EV models on specs and price, describe the segments, and use them to pick a target.

## Data

Two Kaggle CSVs, both read from the working directory:
- `Electric Car.csv`: 103 EV models with acceleration, top speed, range, efficiency, fast-charging rate, rapid charge, power train, plug type, body style, segment, seats and price in euros.
- `Cars 1.csv`: 5,076 used-car listings with dimensions, engine type, driveline, fuel economy, make, model year, horsepower and torque, used for the wider market EDA.

Both are in `EV_Dataset (1) (1).zip`.

## What the notebook does

- Explores both datasets: driveline counts, acceleration against top speed, the fastest models, and brand extraction from the engine-type string.
- Profiles the EV data with a small feature-type function (binary, ordinal, numerical, identifier), then maps plug type, body style, segment, power train and rapid charge to ordered numbers.
- Standardises the numeric columns with z-scores and picks k=3 from elbow and silhouette plots.
- Runs k-means and profiles the three clusters against price, acceleration, range and efficiency, with box plots of the cluster totals.

## Files

- `EV_Market_Analysis (4).ipynb`: the analysis
- `EV_Market_Analysis_Report (1) (1).pdf`: written report, including the market-entry recommendation
- `report (1).html`, `report (2).html`: pandas profiling reports for the two datasets
- `flowchart_EV.png`: flowchart of the approach

## Running it

```
pip install pandas numpy scikit-learn matplotlib seaborn scipy
jupyter notebook "EV_Market_Analysis (4).ipynb"
```

This was a group project.
