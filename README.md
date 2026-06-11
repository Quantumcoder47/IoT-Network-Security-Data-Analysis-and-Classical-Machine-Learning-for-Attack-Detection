# IoT Network Security — Data Analysis and Classical Machine Learning for Attack Detection

A 10-day lab assignment that takes a real IoT network-traffic dataset through a full data science workflow: from initial exploration and quality auditing, through feature engineering and preprocessing, to classical machine learning with three binary classifiers.

---

## Project Overview

Modern IoT environments are rich attack surfaces. This project uses the `train_test_network.csv` dataset — 211,043 Zeek-logged network flow records spanning 44 features — to:

- Understand the structure and quality of the raw data
- Investigate how such a dataset is captured and labeled in practice
- Handle protocol-specific sparse columns correctly
- Build and evaluate three classical ML classifiers for **binary attack detection** (`label`: 0 = Normal, 1 = Attack)
- Draw security-relevant conclusions from model results and feature importances

---

## Repository Structure

```
.
├── Attack_detection.ipynb      # Main notebook — all 10 days of work
├── dataset/
│   └── train_test_network.csv  # Raw dataset (211,043 rows × 44 columns)
├── images/                     # All generated plots and diagrams
│   ├── day4_capture_pipeline_diagram.png
│   ├── day5_labeling_process_diagram.png
│   ├── day6_dash_vs_nondash.png
│   ├── day6_label_split.png
│   ├── day6_protocol_breakdown.png
│   ├── day7_preprocessing_strategy.png
│   ├── day8_p1_label.png
│   ├── day8_p2_type.png
│   ├── day8_p3_proto.png
│   ├── day8_p4_ports.png
│   ├── day8_p5_histograms.png
│   ├── day8_p6_boxplot.png
│   ├── day8_p7_proto_label.png
│   ├── day8_p8_service_label.png
│   ├── day9_confusion_matrices.png
│   ├── d9_confusion_matrices.png
│   ├── d9_feature_importance.png
│   ├── d9_metric_comparison.png
│   └── d10_summary_dashboard.png
└── README.md
```

---

## Dataset

| Property | Value |
|---|---|
| File | `dataset/train_test_network.csv` |
| Rows | 211,043 |
| Columns | 44 |
| Duplicate rows | 20,569 (~9.75%) |
| True NaN values | 0 |
| Binary target (`label`) | 0 = Normal (50,000) · 1 = Attack (161,043) |
| Multi-class target (`type`) | 10 classes: normal, backdoor, ddos, dos, injection, mitm, password, ransomware, scanning, xss |

Features cover network-layer identifiers (`src_ip`, `dst_ip`, ports), connection statistics (`duration`, `src_bytes`, `dst_bytes`, packet counts), and application-layer fields from DNS, SSL, HTTP, and Zeek's `weird` log.

---

## 10-Day Workflow

### Day 1 — Initial Dataset Understanding
Load the dataset and explore its shape (211,043 × 44), column names, data types, and target variables. Establish that it supports both **binary** and **multi-class** classification.

### Day 2 — Data Quality Analysis
Audit true NaN values (none found), detect 20,569 duplicate rows (~9.75%), classify all 44 columns into five categories: Numerical, Numerical-Encoded, Identifier, Categorical (low/high cardinality), and Target.

### Day 3 — Class Distribution and Domain Overview
Visualize `label`, `type`, `proto`, `service`, and `conn_state` distributions. Key findings: dataset is class-imbalanced (76.3% attacks), `mitm` is severely under-represented (1,043 samples), TCP dominates, and the `-` placeholder is protocol-specific rather than missing data.

### Day 4 — Data Capture Pipeline
Technical write-up and block diagram of how a dataset like this is generated: IoT device traffic → network tap → Zeek IDS → log aggregation → CSV export.

### Day 5 — Labeling Process
Explains how `label` and `type` were assigned: normal traffic windows vs. controlled attack injection periods with ground-truth logging, and the distinction between binary and multi-class labeling strategies.

### Day 6 — Investigating Sparse and Empty Columns
Proves that `-` values are **protocol-not-applicable** placeholders (not missing data) by cross-referencing with `proto` and `service`. Classifies columns as: always populated, protocol-conditional, or ultra-sparse (drop candidates).

### Day 7 — Preprocessing Pipeline
Full preprocessing for binary classification:
- Drop duplicates → 190,474 clean rows
- Drop identifier columns (`src_ip`, `dst_ip`) and ultra-sparse columns (<0.2% valid data)
- Replace `-` → `'unknown'` in categorical columns
- One-hot encode low-cardinality categoricals (`pd.get_dummies`) → 21 columns become 52
- 80/20 stratified train/test split → **152,379 train / 38,095 test**

### Day 8 — Visual Exploration and Security Insights
Eight security-focused plots: label distribution, attack type breakdown, protocol analysis, port usage patterns, numerical feature histograms, boxplots, protocol × label heatmap, and service × label heatmap.

### Day 9 — Classical Machine Learning (Binary Classification)
Three models trained on the preprocessed feature set (`label` target):

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | ~87% | — | — | — |
| Decision Tree (max_depth=15) | ~97% | — | — | — |
| Random Forest (100 trees, max_depth=15) | ~98% | — | — | — |

All models use `class_weight='balanced'` to handle the 3:1 class imbalance. Random Forest achieves the best overall performance. Top features by importance: `conn_state`, `duration`, `src_bytes`, `dst_bytes`, `missed_bytes`.

### Day 10 — Final Conclusions and Reflections
Summary dashboard, pipeline recap table, and key takeaways:
- Accuracy is a misleading metric for this imbalanced dataset — F1 and recall are more informative
- `conn_state` and traffic volume features are the strongest attack signals
- `mitm` with only 1,043 samples would be the hardest class in multi-class scenarios
- Tree-based models outperform Logistic Regression on this non-linear, mixed-type data

---

## Requirements

```
python >= 3.8
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
```

Install everything at once:

```bash
pip install jupyter pandas numpy scikit-learn matplotlib seaborn
```

---

## Usage

1. Place `train_test_network.csv` in the `dataset/` folder (already done if cloned from this repo).

2. Open the notebook:

```bash
jupyter notebook Attack_detection.ipynb
```

3. Run cells in order. Each day is clearly marked with a heading and objective.

> **Note:** The notebook loads the dataset with `pd.read_csv('train_test_network.csv')`. If running from a different working directory, update that path to `'dataset/train_test_network.csv'`.

---

## Key Results

- **Random Forest** is the top performer with ~98% accuracy on the binary task
- **`conn_state`** (TCP connection state flag) is the single most informative feature — it captures the outcome of the TCP handshake, which differs sharply between normal and attack flows
- The dataset is **not suitable for naive accuracy evaluation** due to the 3:1 attack/normal imbalance
- Removing the 9.75% duplicate rows before splitting is critical to avoid data leakage

---

## Author

Lab assignment — IoT Network Security Data Analysis and Classical Machine Learning for Attack Detection.
