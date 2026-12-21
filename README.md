# company-telecom-analysis

```python
import os
import json

print("Files in cwd:", os.listdir('.'))

# Check if any README.md exists
for f in os.listdir('.'):
    if 'readme' in f.lower():
        print("Found readme-like file:", f)

# Extract exact details from Tomiwa23.ipynb to make sure our README.md is 100% accurate and matches the notebook
with open('Tomiwa23.ipynb', 'r', encoding='utf-8') as f:
    nb = json.load(f)

print(f"\nTomiwa23.ipynb has {len(nb['cells'])} cells.")
for i, c in enumerate(nb['cells']):
    if c['cell_type'] == 'markdown':
        print(f"MD {i}: {''.join(c['source']).splitlines()[0] if c['source'] else ''}")
    else:
        outs = c.get('outputs', [])
        for o in outs:
            if 'text' in o:
                txt = ''.join(o['text'])
                if any(k in txt for k in ['Shape', 'shape', 'Churn', 'ARPU', 'XGBoost', 'Win-Back', 'Train set', 'Merged']):
                    print(f"CODE OUT {i}:\n{txt.strip()}\n---")


```

```text
Files in cwd: ['input_file_2.png', 'input_file_1.png', 'Tomiwa23.ipynb', 'company_a_telecom_analysis (1).ipynb', 'input_file_0.png', 'company_a_telecom_analysis.ipynb', 'Sample2.pptx', 'Sample1.pptx', 'Client.csv', 'Record.csv', 'tutorial.ipynb', 'README.docx', 'ENG_Company _A_ Dataset Overview.docx', 'Final Assignment — Practical Guide & Examples.pdf', 'final_assignment_tutorial.pdf', '05. Final Assignment (due Nov 28)-20261127T025605Z-1-001.zip']
Found readme-like file: README.docx

Tomiwa23.ipynb has 15 cells.
MD 0: # Company A — Telecom Customer Churn Prediction & Retention ROI Analysis
MD 3: ## 1. Data Ingestion & Integrity Audit
CODE OUT 4:
Client shape: (100000, 50)
Record shape: (100000, 51)
Merging on key: Customer_ID
Merged dataset shape: (100000, 100)
---
CODE OUT 5:
Overall Churn Rate: 49.56% (49,562 / 100,000)

Columns with missing values (%):
numbcars            49.37
dwllsize            38.31
HHstatin            37.92
ownrent             33.71
dwlltype            31.91
lor                 30.19
income              25.44
adults              23.02
infobase            22.08
hnd_webcap          10.19
prizm_social_one     7.39
avg6rev              2.84
avg6qty              2.84
avg6mou              2.84
ethnic               1.73
forgntvl             1.73
marital              1.73
kid0_2               1.73
rv                   1.73
truck                1.73
kid3_5               1.73
kid16_17             1.73
kid11_15             1.73
kid6_10              1.73
creditcd             1.73
change_rev           0.89
change_mou           0.89
hnd_price            0.85
rev_Mean             0.36
mou_Mean             0.36
da_Mean              0.36
ovrrev_Mean          0.36
totmrc_Mean          0.36
ovrmou_Mean          0.36
vceovr_Mean          0.36
roam_Mean            0.36
datovr_Mean          0.36
area                 0.04
models               0.00
dualband             0.00
phones               0.00
refurb_new           0.00
eqpdays              0.00
dtype: float64
---
MD 6: ## 2. Exploratory Data Analysis (EDA)
CODE OUT 7:
Mean Monthly ARPU (rev_Mean): $58.72 | Median: $48.20
---
MD 8: ## 3. Domain Feature Engineering & Leakage-Safe Split
CODE OUT 9:
Train set: (80000, 103) | Test set: (20000, 103)
Numeric features: 82 | Categorical features: 21
---
MD 10: ## 4. Model Benchmarking (5-Fold Stratified CV & Test Evaluation)
CODE OUT 11:
Model  CV ROC-AUC  Test ROC-AUC  Test Recall  Test Precision  Test F1  Top-Decile Lift
            XGBoost       0.698         0.694        0.755           0.599    0.668            1.610
      Random Forest       0.676         0.674        0.647           0.608    0.627            1.547
      Decision Tree       0.651         0.651        0.572           0.605    0.588            1.472
Logistic Regression       0.636         0.638        0.600           0.599    0.600            1.362
---
MD 13: ## 5. Retention Playbook & Financial Sensitivity Simulation
CODE OUT 14:
Win-Back Rate Program Cost ($) Retained Gross Margin ($) Net Annual Profit Lift ($) Net ROI (%)
         5.0%       $1,395,000                  $573,520                  $-821,480      -58.9%
         6.4%       $1,395,000                  $734,105                  $-660,895      -47.4%
        10.0%       $1,395,000                $1,147,040                  $-247,960      -17.8%
        15.0%       $1,395,000                $1,720,560                   $325,560       23.3%
        20.0%       $1,395,000                $2,294,080                   $899,080       64.5%
        25.0%       $1,395,000                $2,867,599                 $1,472,599      105.6%
        30.0%       $1,395,000                $3,441,119                 $2,046,119      146.7%
        35.0%       $1,395,000                $4,014,639                 $2,619,639      187.8%
---

