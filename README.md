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


## Commit naming convention

Commits are tracked for individual marking, so keep messages consistent and descriptive:

```
action(scope): comment
```

- **action**: the type of change (see the list below)
- **scope**: the folder or branch you edited (e.g. `data`, `notebook`, `report`, `artifacts`, or `Group-7` for repo-wide changes)
- **comment**: a short, lowercase summary of what you did

| Action | Use for |
|---|---|
| `wip` | Unfinished work saved part-way through |
| `feat` | A new analysis step, model or notebook section |
| `fix` | Fixing a bug or a wrong result |
| `docs` | README, data README, report or other documentation |
| `refactor` | Restructuring code or cells without changing results |
| `chore` | Dependencies, `.gitignore`, folder structure, cleanup |

Examples:

```
wip(Group-7): added file structure and updated readme
feat(notebook): added stage 1 eda plots
fix(notebook): fit scaler on training split only
docs(data): added download instructions
chore(Group-7): pinned requirements versions
```

## Stage 2 setup and run order

The Stage 2 checkpoint was run with Python 3.12.14.
From the repository root, use a fresh Python environment and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook DS3000_Project_Group07.ipynb
```

1. Keep the original CSV at `data/raw/concrete_compressive_strength.csv` and the frozen indices at `data/splits/split_indices.json`.
2. Open the root notebook and restart the kernel, then Run All. In Colab, use the repository root as the working directory and install its requirements first.
3. Check Stage 2 Table A for seven validation results and confirm that the checkpoint smoke test passes on five validation rows.

The verified local CPU run took 39 seconds for the notebook cells. Runtime varies by machine.
The [integrated validation comparison](artifacts/results/stage2_comparison.csv),
[XGBoost trials](artifacts/results/stage2_xgb_trials.csv) and
[finalist manifest](artifacts/models/stage2_finalist.json) come from this run.
The individual MLP and Random Forest trial files retain the contribution runs.
Stage 2 uses the frozen validation set for model selection and reserves the test set for Stage 3.
Use the commit containing this executed notebook as the Stage 2 checkpoint.
