# Week 5 Lab — Data Tidying, Cleaning & Outliers

This repository contains a Jupyter notebook and datasets used to practice:

- Data tidying with **PEW Research** and **Billboard** datasets
- Data cleaning and **missing-value imputation** on a **Cars** dataset
- **Outlier detection** and visualization on the **scikit-learn Diabetes** dataset

The notebooks are written to be **reproducible** and **well-documented**, with brief explanations before each major code cell and a “Replicability Check” section.

---

## Contents

```
.
├── week5Lab_Students.ipynb
├── requirements.txt
└── CSVs/
    ├── pew-raw.csv
    ├── billboard.csv
    ├── cars.csv
    ├── diabetes_no_outliers.csv               # created by Diabetes outlier section
    └── diabetes_no_outliers_z3.csv            # created by Diabetes outlier section
```

> If an output file (e.g., `diabetes_no_outliers.csv` or `diabetes_no_outliers_z3.csv`) is missing, simply run the relevant notebook cells and it will be generated in the `CSVs/` folder.

---

## Notebook Sections & What They Do

### 1) PEW Research Dataset — Tidying with `melt`

- **Goal:** Demonstrate principles of tidy data by converting a wide table into long format.
- **Key Steps:** `pandas.melt` on all columns except the demographic identifier → columns `religion` and `count`.
- **Why:** One variable per column, one observation per row makes grouping/plotting/joining straightforward.

### 2) Billboard Dataset — Tidying with `melt` & string cleaning

- **Goal:** Reshape multiple weekly ranking columns (`wk1`, `wk2`, …) to a single `week` column.
- **Key Steps:** Detect week columns via regex → `melt` → parse week numbers to integers → coerce `rank` to numeric.
- **Why:** Avoids one-column-per-week sprawl; enables numeric sorting, filtering, and plotting.

### 3) Data Cleaning (Cars Dataset) — Missing Values & Imputation

- **Goal:** Clean the cars data, handle missing values, and ensure usable types.
- **Key Steps:**
  - **Robust CSV parsing:** auto-detect `;` separator; drop a top “schema” row if present (e.g., `STRING;DOUBLE;…`).
  - **Type coercion:** convert numeric-looking strings to numbers (drop commas/whitespace).
  - **Imputation (two-step):** use `SimpleImputer` (fit → transform):
    - **Numeric:** `strategy="mean"` for columns with observed values; a constant fallback for all-NaN numeric columns.
    - (Optional) **Categorical:** `strategy="most_frequent"`.
  - **Output:** write `data/cars_clean.csv`.
- **Notes:** Avoid chained-assignment warnings by using `.copy()`/`.loc[...]`.

### 4) Outlier Detection (Diabetes Dataset) — Z-score & IQR

- **Goal:** Explain and apply common outlier detection methods with visual checks.
- **Key Steps:**
  - Load **scikit-learn** diabetes dataset (`load_diabetes(as_frame=True)`).
  - **Visuals:** Boxplot and scatter (e.g., `bmi` vs `target`).
  - **Z-score:** threshold 3.0 (Empirical Rule ≈ 99.7% within ±3σ); optionally also list rows where `|z| > 2`.
  - **IQR/Tukey:** compute Q1/Q3 and fence at `Q1 − 1.5×IQR` and `Q3 + 1.5×IQR`.
  - **Removal:** optionally drop union of Z>|3| and IQR flags; write `data/diabetes_no_outliers.csv`.
  - **Before/After visuals:** boxplot, histogram, scatter, and scatter with outliers highlighted.

---

## Replicability Checklist

> - This notebook was tested and ran end‑to‑end with Python3.13.7, the dependencies pinned in `requirements.txt` and VSCode.
> - Please run:
>   ```
>   python -m venv .venv
>   .venv\Scripts\Activate.ps1
>   pip install -r requirements.txt
>   Ensure the Jupyter Notebook extension is installed
>   Then you can click "Run All" at the top of the VSCode Jupyter notebook
>   No issues were discovered
>   ```

### Acknowledgments

- Datasets: **PEW Research**, **Billboard** (CSV files), and **Diabetes** (via scikit-learn).
- In-class guidance and workshop materials that informed this notebook’s structure.
