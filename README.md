# Company-telecom-analysis

<div align="center">

# 📡 Telecom Churn Prediction & Retention ROI

*End-to-end EDA, leakage-safe ML benchmarking, and financial retention simulation on 100,000 wireless subscribers.*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/70miwa/<YOUR_REPO>/blob/main/company_a_telecom_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/Model-XGBoost-189AB4?style=flat-square)
![scikit-learn](https://img.shields.io/badge/Pipeline-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Data-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

<br/>

[Overview](#-overview) · [Key Findings](#-key-findings) · [Models](#-model-benchmarks) · [ROI Model](#-retention-playbook--roi) · [Quick Start](#-quick-start)

</div>

---

## 📌 Overview

Across **100,000 wireless subscribers** (`Client.csv` + `Record.csv`), Company A loses nearly half its customer base (**49.56%** churn within 31–60 days post-observation), putting **$2.91M/month ($34.92M annualized)** in revenue at risk.

This repository packages **`company_a_telecom_analysis.ipynb`**, a reproducible workflow that moves from raw data audit and behavioral feature engineering to a calibrated **XGBoost** risk model and a **3-tier retention ROI simulation**.

| Subscribers | Baseline Churn | Mean Monthly ARPU | Annualized Revenue at Risk |
| :---: | :---: | :---: | :---: |
| **`100,000`** | **`49.56%`** *(49,562)* | **`$58.72`** *($48.20 median)* | **`$34.92M`** |

## Data Integration & Schema Overview

Both raw data tables were audited for primary key uniqueness prior to merging on `Customer_ID`. The inner join preserved 100% of records with zero duplicate or orphaned subscriber keys.

**Dataset Download (Read-Only):**
- **[Google Drive — `telecom` Dataset Folder](https://drive.google.com/drive/folders/1IcpxYVVUn4Sto7_zcqvf4bOG0YyHH7Gh?usp=sharing)** — Contains `Client.csv` (~17.9 MB) and `Record.csv` (~30.2 MB).

---

## 🔍 Key Findings

* **Handset Aging Cliff (`eqpdays`):** Churn hits its lowest point at **37.38%** during days 189–300, then jumps **+22.15 pp to 59.53%** once devices cross 300 days (301–395 days).
* **Post-Year-One Contract Cliff (`months`):** Attrition rises from **43.33%** (months 6–11) to **57.15%** (months 11–14) right after initial 12-month tenure milestones.
* **3-Month Usage Contraction (`change_mou`):** Subscribers whose usage drops by more than **119.5 MOU** churn at **54.04%**, compared to **45.61%** for stable/growing users.
* **Refurbished Handset Friction (`refurb_new`):** Refurbished device holders churn at **53.44%** vs. **48.91%** for new handsets (**+4.53 pp** spread).

<details>
<summary><b>🧬 Inspect Dataset Audit & Engineered Features</b></summary>

<br/>

**Table Join & Missingness Audit**
* `Client.csv` (`100,000 × 50`) + `Record.csv` (`100,000 × 51`) → merged 1:1 on `Customer_ID` → **`100,000 × 100`**
* Zero columns exceeded the 50% missingness threshold; top sparse fields include `numbcars` (`49.37%`), `dwllsize` (`38.31%`), `HHstatin` (`37.92%`), and `ownrent` (`33.71%`). Core usage/billing fields have `< 1%` missingness.
* Stratified split: **`80,000` train / `20,000` test** across **`103` features** (`82` numeric, `21` categorical), with median/mode imputation, scaling, and one-hot encoding fitted strictly inside each CV fold via `ColumnTransformer`.

**5 Domain-Engineered Features**

| Feature | Formula | Behavioral Signal |
| :--- | :--- | :--- |
| `overage_rev_ratio` | `ovrrev_Mean / clip(rev_Mean, 1.0)` | Overage bill-shock intensity |
| `mou_drop_pct` | `change_mou / clip(mou_Mean, 1.0)` | Relative 3-month usage contraction |
| `eqp_tenure_ratio` | `eqpdays / clip(months × 30, 30.0)` | Original-device vs. recent-upgrader signal |
| `upgrade_overdue_flag` | `int(eqpdays > 540)` | Past 18-month hardware refresh threshold |
| `care_calls_per_month` | `custcare_Mean / clip(months, 1.0)` | Normalized customer support friction |

</details>

---

## 🏆 Model Benchmarks

All four models were evaluated using **5-fold stratified cross-validation** and scored on the untouched 20,000-row test set. `XGBoost` uses a calibrated probability cutoff of `0.45` (baselines at `0.50`) to maximize churn recall without blowing up false-positive outreach.

| Model | CV ROC-AUC | Test ROC-AUC | Recall | Precision | F1-Score | Top-Decile Lift |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **🥇 XGBoost** | **`0.698`** | **`0.694`** | **`0.755`** | `0.599` | **`0.668`** | **`1.610x`** |
| **Random Forest** | `0.676` | `0.674` | `0.647` | **`0.608`** | `0.627` | `1.547x` |
| **Decision Tree** | `0.651` | `0.651` | `0.572` | `0.605` | `0.588` | `1.472x` |
| **Logistic Regression** | `0.636` | `0.638` | `0.600` | `0.599` | `0.600` | `1.362x` |

---

## 💰 Retention Playbook & ROI

Model risk scores are scaled from the 20,000 test cohort to the full **100,000 subscriber base** (`5x` multiplier) using a **12-month retention window** and **65% gross margin**, putting **`$11,470,400`** in annual gross margin inside the targeted top 40% cohort:

| Tier | Risk Percentile | Subscribers | Intervention | Unit Cost | Tier Budget |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **Tier 1** | Top 10% (`p ≥ q90`) | `10,000` | Handset upgrade / loyalty credit | `$75` | `$750,000` |
| **Tier 2** | Next 15% (`q75–q90`) | `15,000` | Plan right-sizing & overage waiver | `$35` | `$525,000` |
| **Tier 3** | Next 15% (`q60–q75`) | `15,000` | Automated digital check-in & perk | `$8` | `$120,000` |
| **Total** | **Top 40% Risk** | **`40,000`** | **Blended avg: `$34.88` / user** | — | **`$1,395,000`** |

> **Break-even win-back rate:** **`12.16%`** &nbsp;|&nbsp; **At 20% win-back:** **`+$899,080` net annual profit (`+64.5%` Net ROI)**

<details>
<summary><b>📊 View Full Win-Back Sensitivity Table (5% – 35%)</b></summary>

<br/>

| Win-Back Rate | Program Cost | Retained 12M Gross Margin | Net Annual Profit Lift | Net ROI |
| :---: | :---: | :---: | :---: | :---: |
| `5.0%` | `$1,395,000` | `$573,520` | `-$821,480` | `-58.9%` |
| `10.0%` | `$1,395,000` | `$1,147,040` | `-$247,960` | `-17.8%` |
| **`12.16%` *(Break-Even)*** | **`$1,395,000`** | **`$1,395,000`** | **`$0`** | **`0.0%`** |
| `15.0%` | `$1,395,000` | `$1,720,560` | `+$325,560` | `+23.3%` |
| **`20.0%` *(Base Case)*** | **`$1,395,000`** | **`$2,294,080`** | **`+$899,080`** | **`+64.5%`** |
| `25.0%` | `$1,395,000` | `$2,867,599` | `+$1,472,599` | `+105.6%` |
| `30.0%` | `$1,395,000` | `$3,441,119` | `+$2,046,119` | `+146.7%` |
| `35.0%` | `$1,395,000` | `$4,014,639` | `+$2,619,639` | `+187.8%` |

</details>

---

## 📂 Repository Structure

```text
.
├── company_a_telecom_analysis.ipynb  # End-to-end EDA, CV benchmarking & ROI simulation
└── README.md        # Project overview & reproduction guide
```

---

## ⚡ Quick Start

<details open>
<summary><b>Option A — Run in Google Colab (Recommended)</b></summary>

1. Click the **Open in Colab** badge at the top of this page.
2. Place `Client.csv` and `Record.csv` in your Google Drive.
3. Update `base_path` in **Cell 4** to match your Drive directory, then click **Runtime → Run all**.

</details>

<details>
<summary><b>Option B — Run Locally</b></summary>

```bash
git clone [https://github.com/70miwa/](https://github.com/70miwa/)<YOUR_REPO>.git
cd <YOUR_REPO>
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
```

Comment out the Google Drive mount cell, point `base_path` to your local folder containing `Client.csv` and `Record.csv`, then launch:

```bash
company_a_telecom_analysis.ipynb
```

---

## Dataset Access & How to Run

Raw CSV datasets are hosted externally on Google Drive (read-only **Viewer** access):

- **[Download `Client.csv` and `Record.csv` from Google Drive](https://drive.google.com/drive/folders/1IcpxYVVUn4Sto7_zcqvf4bOG0YyHH7Gh?usp=sharing)**

1. Download both `Client.csv` (`100,000 × 50`, ~17.9 MB) and `Record.csv` (`100,000 × 51`, ~30.2 MB) from the folder above.
2. Place both files in the directory expected by your notebook (for Google Colab, upload them to a folder in **My Drive** or click **Add shortcut to Drive** and point the notebook's file path to that folder).
3. Run the notebook cells from top to bottom.---


</details>

---

<div align="center">
  <sub>Built with Python, scikit-learn & XGBoost · Interactive, reproducible ML workflow</sub>
</div>
