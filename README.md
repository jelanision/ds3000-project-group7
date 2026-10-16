# Concrete Strength Prediction

DS3000 (Introduction to Machine Learning) course project, Fall 2026, Group 07.

## Problem

Predict the compressive strength of concrete (MPa) from its mix ingredients (kg/m³) and its age (days). This is a **regression** task.

## Dataset

**Concrete Compressive Strength**, [OpenML 44959](https://www.openml.org/search?type=data&sort=runs&id=44959&status=active) (version 7), originally from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/concrete+compressive+strength). Licence: CC BY 4.0.

- 1030 instances, 8 numeric features, no missing values reported
- Features: `cement`, `blast_furnace_slag`, `fly_ash`, `water`, `superplasticizer`, `coarse_aggregate`, `fine_aggregate`, `age`
- Target: `strength` (MPa)

See [data/README.md](data/README.md) for units, download instructions, checksum and citation.

## Repository structure

```
DS3000_Project_Group07.ipynb   # the single executable notebook (all code lives here)
requirements.txt               # bounded dependencies to reproduce the notebook
data/
  README.md                    # dataset source, features, download/placement
  raw/                         # downloaded dataset file
  splits/                      # frozen train/validation/test split indices
artifacts/
  models/                      # saved finalist model + preprocessing state
  results/                     # metric tables, HPO trial logs
report/                        # four-page IEEE report (source / PDF)
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook DS3000_Project_Group07.ipynb
```

We work in Colab and save the project notebook here. Coordinate edits so we don't overwrite each other's changes.

Exact run order, expected runtime and the final commit hash will be added once the notebook is complete.
