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

<<<<<<< HEAD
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

=======
>>>>>>> 08934ed9abd25cd8e8647124b061fc35993ba0cf
## Setup

```bash
pip install -r requirements.txt
jupyter notebook DS3000_Project_Group07.ipynb
```

We work in Colab and save the project notebook here. Coordinate edits so we don't overwrite each other's changes.

Exact run order, expected runtime and the final commit hash will be added once the notebook is complete.
