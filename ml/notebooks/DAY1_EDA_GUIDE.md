# Phase 1A — Day 1 Setup & EDA Guide (`M1`, `M2`, `M3`)

## 1. Local Setup Guide (For Teammates After Cloning)
1. **Clone & pull latest `main`:**
   ```powershell
   git clone https://github.com/kananikhushi/NexusAI.git
   cd NexusAI
   git pull origin main
   ```
2. **Place the 8 Dunnhumby CSVs** in `data/raw/` (ignored by Git).
3. **Create & activate `.venv` (Python 3.11+):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements-eda.txt
   ```
4. **Launch JupyterLab:**
   ```powershell
   jupyter lab
   ```
5. **Create your feature branch** before editing:
   ```powershell
   git checkout -b feat/p1a-m1-eda   # or m2 / m3
   ```

---

## 2. Common Day 1 Exercises (All 3 Members Do Independently)
Copy `ml/notebooks/00_eda_template.ipynb` to `ml/notebooks/01_common_exercises/m<1|2|3>_warmup.ipynb` and complete all 9 exercises using the first 50,000 rows of `transaction_data.csv` plus `product.csv` and `hh_demographic.csv`:

1. **CSV Loading & Inspection:** Load with `pd.read_csv`, inspect `.shape`, `.info()`, `.head()`, `.describe()`.
2. **Pandas & NumPy Fundamentals:** Filter rows, use `.groupby().agg()`, and compute vectorized columns with `np.where`.
3. **Data Profiling & Cleaning:** Find disguised missing values (`'NO COMMODITY DESCRIPTION'`, `' '`, `'None/Unknown'`).
4. **Missing Values & Duplicates:** Count nulls and check `.duplicated()` without blindly deleting rows.
5. **Dtypes & Memory Optimization:** Downcast `int64` → `int32`/`int16` and `object` → `category`; measure memory savings with `.memory_usage(deep=True)`.
6. **Dataset Relationships & Joins:** Join `transaction_data` + `product` on `PRODUCT_ID` and verify row count stays identical (1-to-many).
7. **Business KPIs & Visualization:** Compute gross vs. net sales, units, and basket count; plot weekly revenue by `WEEK_NO` using `matplotlib`.
8. **RFM Fundamentals:** Compute `Recency` (`max_day - last_day`), `Frequency` (`nunique(BASKET_ID)`), and `Monetary` (`sum(SALES_VALUE)`) per `household_key`.
9. **Time-Series Aggregation:** Aggregate weekly unit demand by `WEEK_NO` and note why forecasting splits must be chronological.

---

## 3. Day 1 Individual EDA Slices
Copy `00_eda_template.ipynb` to `ml/notebooks/02_dunnhumby_eda/` on your feature branch:

- **`M1` (`m1_transactions_eda.ipynb`):** Audit `transaction_data.csv` — `DAY` (1–711) and `WEEK_NO` (1–102) coverage, `QUANTITY <= 0`, `SALES_VALUE <= 0`, negative `RETAIL_DISC` / `COUPON_DISC`, and basket/line-item duplicate patterns. Document business meaning; do **not** drop rows.
- **`M2` (`m2_products_causal_eda.ipynb`):** Audit `product.csv` (placeholder strings, departments, top commodities) and inspect `causal_data.csv` (~664 MB) using `chunksize`, selective columns, and optimized dtypes (`int32`, `category`).
- **`M3` (`m3_households_campaigns_eda.ipynb`):** Audit `hh_demographic.csv` (801 vs. 2,500 households), `campaign_desc.csv`, `campaign_table.csv`, `coupon.csv`, and `coupon_redempt.csv`; verify join keys and check for many-to-many risks.

---

## 4. Completion Criteria & Cross-Review
- Push your warmup + EDA notebook on your feature branch and open a PR to `main`.
- **Both teammates** pull, run, and review your notebook locally before approving the PR.
- Every member must be able to explain all 9 common topics, join cardinality checks, and their table's quality findings.
