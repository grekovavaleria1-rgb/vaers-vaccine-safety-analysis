# vaers-vaccine-safety-analysis
# 💉 Epidemiological Analysis of US VAERS Vaccine Safety Data (2021)

## 📌 Project Overview
This project explores post-vaccination adverse event reports from the official US Vaccine Adverse Event Reporting System (VAERS). The repository demonstrates scalable clinical data processing, multi-table relational merging with integrity validation, and memory/speed optimization techniques in Python.

## 📊 Dataset & Reproducibility
- **Full Dataset Scale:** Processed **1,289,124 merged records** across 3 relational tables (`2021VAERSDATA`, `2021VAERSVAX`, `2021VAERSSYMPTOMS`) from the official [HHS VAERS Public Data Portal](https://hhs.gov).
- **Sample Data Included:** To ensure instant reproducibility without downloading >600 MB of raw CSV archives, the `data/` directory contains 50-row sample subsets (`sample_*.csv`) used to execute the notebook smoothly.

## 🔍 Key Findings & Technical Highlights (Full Dataset)
- **Data Integrity & Relational Validation:** Applied outer joins with merge indicators (`indicator=True`) across **753,468 unique patient IDs**, confirming zero orphaned records (`left_only = 0`, `right_only = 0`) and identifying many-to-many duplication patterns from multi-dose records.
- **Demographic & Clinical Insights:** Analyzed **768,704 patient reports** (mean age: **49.2 years**; female: 65.6%, male: 29.8%) and identified top reported systemic reactions (*Chills*, *Arthralgia*, *Dizziness*, *Fatigue*, *Headache*).
- **Memory & I/O Performance Optimization:** Reduced DataFrame RAM footprint from **803.94 MB to 788.67 MB** via categorical encoding (`category`) and float downcasting (`float32`), and accelerated CSV ingestion by **5.2x** (from **7.44s** to **1.42s**) using the **Apache Arrow (`pyarrow`)** engine.

## 📁 Repository Structure
- `data/` — Lightweight 50-row sample CSV datasets for immediate code testing.
- `notebooks/` — Clean, documented Jupyter Notebook (`01_vaers_exploratory_analysis.ipynb`).

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy, PyArrow
