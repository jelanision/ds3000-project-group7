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

## Run the project notebook

The checkpoint was verified with Python 3.12.14 and the versions in `requirements.txt`. A full notebook run takes about one minute in the verified local environment.

From the repository root:

```bash
python -m pip install -r requirements.txt
jupyter notebook DS3000_Project_Group07.ipynb
```

Open `DS3000_Project_Group07.ipynb` and choose **Restart Kernel and Run All Cells**. The notebook checks the original CSV, frozen indices and published Stage 2 XGBoost checkpoint. Stage 3 reconstructs the official results from the committed frozen-test predictions for all seven models. Keep the files in `artifacts/stage3/` alongside the notebook.

For the live demo, the code cell under **Live demo — replay final results** displays Tables T1, T2 and S1 and Figure E directly from the repository root. The saved-model smoke test uses five validation examples.

The evaluated [Stage 3 checkpoint](https://github.com/jelanision/ds3000-project-group7/commit/3c3e02c71a1f99c7232eb8d4fd4091171a911cfe) is `3c3e02c71a1f99c7232eb8d4fd4091171a911cfe`. Stage 3 used the same 206 held-out observations for every candidate.
