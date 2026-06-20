# 🧹 Data Cleaning & Preprocessing Assignment

> **Python · Pandas · Jupyter Notebook**  
> Identifying and fixing 15 real-world data quality problems on a dirty employee dataset.

---

## 📌 Project Overview

This assignment demonstrates a complete, professional data cleaning pipeline on a deliberately corrupted dataset (`dirty_dataset.csv`). Every data quality issue is identified, fixed, and verified step-by-step inside a fully documented Jupyter Notebook — with Markdown explanations, before/after comparisons, and visualizations for each task.

| Property | Detail |
|---|---|
| **Student** | Joytu Mallik Jyoti|
| **Dataset** | `dirty_dataset.csv` |
| **Original Size** | 20,300 rows × 15 columns |
| **Cleaned Size** | 20,009 rows × 14 columns |
| **Language** | Python 3.x |
| **Notebook** | `data_cleaning.ipynb` |

---

## 📁 Repository Structure

```
📦 data-cleaning-assignment/
 ┣ 📓 data_cleaning.ipynb       ← Main Jupyter Notebook (all 15 tasks)
 ┣ 📄 dirty_dataset.csv         ← Original dirty dataset (input)
 ┣ 📄 cleaned_dataset.csv       ← Final cleaned dataset (output)
 ┣ 📄 requirements.txt          ← Python dependencies
 ┗ 📄 README.md                 ← This file
```

---

## 📊 Dataset Overview

The dataset represents employee records with **15 columns**, each containing different types of injected data quality problems:

| Column | Expected Type | Problems Injected |
|---|---|---|
| `employee_id` | Integer | ~499 duplicate IDs |
| `name` | String | Clean (reference column) |
| `age` | Integer | Missing values, invalid values (-5, 200, 999) |
| `salary` | Float | Missing, outliers (9,999,999), numeric as string (`$91118`) |
| `join_date` | Date | Missing, 5 mixed date formats |
| `department` | String | Missing, inconsistent labels, spelling mistakes (`Mrketing`, `Finace`) |
| `gender` | String | Missing, inconsistent labels (`Male/male/M/Man`) |
| `country` | String | Missing, inconsistent labels (`USA/U.S.A/us/America`) |
| `city` | String | Missing, spelling mistakes (`Dhka`, `Chitagong`, `Slyhet`) |
| `weight_kg` | Float | Missing, numeric as string (`71kg`) |
| `is_active` | Boolean | Missing, boolean as string (`True/False/1/0`) |
| `review` | String | Missing, noisy text (`ok`, `bad`, `na`, `...`) |
| `price` | Float | Missing, negative prices, numeric as string (`$219.18`) |
| `weight_kg_duplicate` | — | Schema issue — 100% NULL column |
| `target` | Integer | Class imbalance — 95% class 0, only 5% class 1 |

---

## ✅ 15 Data Cleaning Tasks — Summary

| # | Task | Problem | Fix Applied | Result |
|---|---|---|---|---|
| 01 | **Missing Values** | NaN / empty strings in 11 columns | Median / Mode / ffill / sentinel fills | 0 missing values |
| 02 | **Duplicate Rows** | ~300 exact duplicate rows | `drop_duplicates()` | Rows removed |
| 03 | **Duplicate IDs** | ~499 duplicate `employee_id` values | Reassigned sequential IDs | All IDs unique |
| 04 | **Mixed Date Formats** | 5 different date formats in one column | `pd.to_datetime()` + `strftime` | All dates in `YYYY-MM-DD` |
| 05 | **Numeric as String** | `$91118`, `71kg`, `$219.18` as object | `str.replace()` + `pd.to_numeric()` | All converted to `float64` |
| 06 | **Inconsistent Labels** | `USA/us/America`, `Male/M/male/Man` | `.map(dict)` + `.lower()` | Consistent labels |
| 07 | **Spelling Mistakes** | `Dhka`, `Chitagong`, `Mrketing` | `.replace(dict)` | Correct spellings |
| 08 | **Outliers** | Salary up to 9,999,999 | IQR method + `.clip()` | Capped at IQR bounds |
| 09 | **Invalid Values** | `age=-5`, `age=999`, `price<0` | Boolean mask → NaN → median | All values in valid range |
| 10 | **Noisy Text** | `ok`, `bad`, `na`, `...` in reviews | Replace noisy list → `'No Review'` | Meaningful reviews only |
| 11 | **Boolean as String** | `'True'/'False'/'1'/'0'` mixed | `.isin(true_vals)` | Pure `bool` dtype |
| 12 | **Wrong Data Types** | Multiple columns with wrong dtypes | `.astype()` + `pd.to_datetime()` | Correct dtypes throughout |
| 13 | **Range Violations** | age/salary/price outside valid ranges | `.clip()` + NaN + median | All within business rules |
| 14 | **Class Imbalance** | 95% class 0, only 5% class 1 | `RandomOverSampler` (imblearn) | 50/50 balanced classes |
| 15 | **Schema Validation** | `weight_kg_duplicate` is 100% NULL | Drop columns with >50% null | Clean 14-column schema |

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/data-cleaning-assignment.git
cd data-cleaning-assignment
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook data_cleaning.ipynb
```

### 4. Run all cells
Go to **Kernel → Restart & Run All** to execute the full pipeline from scratch.

The cleaned output will be saved as `cleaned_dataset.csv` automatically.

---

## 🛠️ Libraries Used

```python
pandas          # Data manipulation and cleaning
numpy           # Numerical operations, NaN handling
matplotlib      # Visualizations (boxplots, histograms, bar charts)
seaborn         # Missing value heatmap
imbalanced-learn  # RandomOverSampler for class imbalance
jupyterlab      # Notebook environment
```

---

## 📦 requirements.txt

```
pandas
numpy
matplotlib
seaborn
imbalanced-learn
jupyter notebook
```

---

## 📈 Before vs After — Key Metrics

| Metric | Before | After |
|---|---|---|
| Total Rows | 20,300 | 20,009 |
| Total Columns | 15 | 14 |
| Missing Values | 15,000+ across 11 columns | **0** |
| Duplicate Rows | ~300 | **0** |
| Duplicate IDs | ~499 | **0** |
| Date Formats | 5 mixed formats | **1 standard** (`YYYY-MM-DD`) |
| Outlier Salary | Up to 9,999,999 | **Capped** at IQR upper bound |
| Invalid Ages | Values like -5, 200, 999 | **All in range 18–65** |
| Class Balance | 95% / 5% | **50% / 50%** |
| Schema Issues | 1 fully NULL column | **Dropped** |

---

## 📓 Notebook Structure

Each task follows a consistent 3-cell pattern:

```
┌─────────────────────────────────────────────────┐
│  📝 Markdown Cell  →  Problem description        │
│  💻 Code Cell      →  Detection + Fix + Assert   │
│  📝 Markdown Cell  →  Explanation & results      │
└─────────────────────────────────────────────────┘
```

The notebook includes **visualizations** for:
- Missing values heatmap (seaborn)
- Salary outlier boxplots — before & after
- Salary distribution histograms — before & after
- Class imbalance bar charts + pie charts — before & after
- Null percentage per column bar chart

---

## 👨‍💻 Author

**Joytu Mallik Jyoti**  
GitHub Username: JoytuJyoti

---

> *"Bad data is worse than no data. Clean it before you trust it."*
