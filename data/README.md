# Dataset information

This project uses the course-assigned Dataset #2: Concrete Compressive Strength.

| Field | Value |
|---|---|
| OpenML name | `concrete_compressive_strength` |
| OpenML dataset ID | 44959 (version 7, status: active) |
| Source page | https://www.openml.org/search?type=data&sort=runs&id=44959&status=active |
| Direct download (ARFF) | https://openml.org/data/v1/download/22111823/concrete_compressive_strength.arff |
| Original source | UCI Machine Learning Repository, https://archive.ics.uci.edu/ml/datasets/concrete+compressive+strength |
| Licence | CC BY 4.0 |
| MD5 checksum (ARFF) | `1906eae71bd8b8142d079a4b966549ac` |
| Instances | 1030 |
| Columns | 9 (8 features + 1 target), all numeric |
| Missing values | 0 (as reported by OpenML) |
| Task type | Regression |

## Columns

| Column | Role | Unit |
|---|---|---|
| `cement` | feature | kg/m³ of mixture |
| `blast_furnace_slag` | feature | kg/m³ of mixture |
| `fly_ash` | feature | kg/m³ of mixture |
| `water` | feature | kg/m³ of mixture |
| `superplasticizer` | feature | kg/m³ of mixture |
| `coarse_aggregate` | feature | kg/m³ of mixture |
| `fine_aggregate` | feature | kg/m³ of mixture |
| `age` | feature | days |
| `strength` | **target** (OpenML default target) | MPa |

## Getting the data

The notebook loads the dataset by ID and caches a copy in `data/raw/`:

```python
from sklearn.datasets import fetch_openml
df = fetch_openml(data_id=44959, as_frame=True).frame
```

Alternatively, download the ARFF from the direct link above and place it at `data/raw/concrete_compressive_strength.arff`. Check the file's MD5 against the value above.

The file is small (about 1,000 rows) and CC BY 4.0, so a copy may be committed under `data/raw/` if the group chooses.

## Data handling
- Preserve the original data and document every cleaning decision in the project notebook.
- OpenML reports no missing values; the notebook still audits missingness, duplicate rows and implausible values (e.g., zero ingredient quantities are valid for slag, fly ash and superplasticizer).
- The frozen train/validation/test split is saved to `data/splits/` and reused by every model.
- Do not substitute a different dataset version without documenting and discussing the change.

## Citation
- I-Cheng Yeh, "Modeling of strength of high performance concrete using artificial neural networks," *Cement and Concrete Research*, Vol. 28, No. 12, pp. 1797–1808, 1998.
- Dua, D. and Graff, C. (2019). UCI Machine Learning Repository. Irvine, CA: University of California, School of Information and Computer Science.
