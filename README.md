# 🛡️ Credit Card Fraud Detection & Risk Policy Dashboard
### An End-to-End Power BI Business Intelligence Project

> **Key Insight:** Although fraud represents only **0.17%** of transactions, it leads to **$60K+ financial exposure**, concentrated in specific time windows and amount bands that current detection policies often miss.

Banks and financial institutions lose billions annually to credit card fraud. Risk teams and policy committees need a data-driven view to understand *when*, *where*, and *how* fraudsters operate — so they can redesign detection policies before losses escalate.

This project builds a fully interactive **Fraud Risk Intelligence Dashboard** in Power BI that a bank's fraud risk committee could realistically use to make policy decisions.

---

## 📌 Project Overview

A complete Business Intelligence pipeline:

```
Raw Data → Data Cleaning → Data Modeling → DAX Metrics → Interactive Dashboard → Business Insights
```

The dashboard allows risk teams to:
- 📊 Monitor fraud exposure
- 🔍 Detect suspicious transaction patterns
- ⏰ Identify peak fraud time windows
- ⚙️ Simulate fraud detection thresholds

---

## 🎯 Business Problem

| Problem | Impact |
|---|---|
| Fraud detection focuses mainly on large transactions | Small fraudulent payments remain undetected |
| Lack of visibility on fraud time patterns | Night-time fraud activity goes unnoticed |
| Detection thresholds set without data | Legitimate transactions get blocked |
| No way to simulate policy changes | Risk teams cannot test decisions |

---

## 📦 Dataset

**Source:** [Kaggle — Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

| Property | Detail |
|---|---|
| Transactions | 284,807 |
| Fraud Cases | 492 |
| Fraud Rate | 0.17% |
| Columns | 31 |
| Time Range | 48 hours |
| File Size | ~144 MB |

> **Note:** Columns V1–V28 are PCA-anonymized features for privacy. The analysis focuses on `Time`, `Amount`, and `Class`.

---

## 🔄 Project Workflow

### 1️⃣ Data Loading
- Imported `creditcard.csv` into Power BI (284K rows)
- Helper dimension tables created:
  - `Dim_ClassLabel` → Fraud / Legitimate
  - `Dim_AmountBand` → Transaction size groups

### 2️⃣ Data Cleaning (Power Query)

| Transformation | Description |
|---|---|
| Type conversion | `Class` → Whole Number, `Amount` → Decimal |
| New column | `Hour_of_Day` extracted from Time |
| New column | `Time Block` (Morning / Afternoon / Evening / Night) |
| New column | `Amount Bands` (Micro / Small / Medium / Large / High Value) |
| Column removal | PCA columns V1–V28 removed |

**Final fact table:** `Fact_Transactions`

### 3️⃣ Data Modeling (Star Schema)

```
Dim_ClassLabel      Dim_AmountBand
      │                   │
      │                   │
      └──── Fact_Transactions ────┘
               (284,807 rows)
```

- **Relationships:** Many-to-One, single direction filtering

---

## 📊 Key DAX Measures

**Total measures created: 13**

| Measure | Purpose |
|---|---|
| Total Transactions | Overall transaction volume |
| Total Fraud Cases | Number of fraudulent transactions |
| Fraud Rate % | Fraud cases ÷ total transactions |
| Total Fraud Amount | Total financial exposure |
| Avg Fraud Amount | Average fraud transaction size |
| Fraud Amount % | Fraud share of total transaction value |
| Peak Fraud Hour | Hour with highest fraud activity |
| Fraud Caught | Fraud detected under threshold |
| Fraud Caught % | Detection effectiveness |
| Legit Blocked | Legitimate transactions incorrectly flagged |

---

## 📊 Dashboard Pages

### Page 1 — Fraud Overview
> *"How big is the fraud problem?"*

- KPI Cards (Transactions, Fraud Cases, Fraud Rate, Fraud Amount)
- Fraud vs Legitimate distribution (Donut Chart)
- Fraud exposure comparison
- Executive summary insight panel

### Page 2 — Amount Pattern Analysis
> *"Where in the transaction range does fraud occur?"*

Kpi Cards(Avg Fraud ,Avg Legit Amount)
- Fraud by amount band (Bar Chart)
- Treemap of fraud exposure

### Page 3 — Time & Policy Simulation
> *"When does fraud occur and how should policy change?"*

- Hourly fraud activity chart
- Transactions by time block
- What-If threshold simulation slider
- Fraud detection performance metrics
- Top fraud transactions table

---

## 🔍 Key Insights

| Finding | Insight |
|---|---|
| 🔢 Fraud volume is extremely small | Only **0.17%** of transactions |
| 💰 Financial impact is significant | **$60K+** exposure |
| 🎯 Fraud clusters in small transactions | Fraud hides in **micro-payments** |
| ⚠️ Static thresholds miss fraud | Detection needs **dynamic policies** |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Dashboard creation & visualization |
| Power Query | Data transformation & cleaning |
| DAX | Metrics, KPIs & calculations |
| Kaggle | Source transaction dataset |

---

## 🚀 How to Run This Project

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/Fraud-Risk-PowerBI-Dashboard.git
```

### 2️⃣ Download Dataset
Download from Kaggle:
```
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
```
Place the file in:
```
/data/creditcard.csv
```

### 3️⃣ Open Power BI File
```
dashboard/Fraud_Dashboard.pbix
```
> If prompted: Update data source path → Refresh

### 4️⃣ Explore Dashboard
Navigate through the **3 report pages** and experiment with the fraud detection threshold slider.

---

## 💡 Skills Demonstrated

`Business Intelligence` `Data Modeling` `Data Cleaning` `DAX Calculations` `Dashboard Design` `Risk Analytics` `Data Storytelling`

---

*Built with 💙 using Power BI | Dataset: [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)*

Author:
Pranit Mehta
