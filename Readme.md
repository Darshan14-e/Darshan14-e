<div align="center">

# Darshan

**I find where the money, time and stock go, and what to change first.**

Data Analyst · Business Analyst · Operations & Supply Chain Analytics

<br>

![Open to work](https://img.shields.io/badge/OPEN_TO_WORK-India-000000?style=for-the-badge&labelColor=000000&color=3ddc84)
![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-000000?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-000000?style=for-the-badge&logo=powerbi&logoColor=white)

<br>

[**Projects**](#-featured-case-studies) &nbsp;·&nbsp; [**More work**](#-more-projects) &nbsp;·&nbsp; [**Skills**](#-skills) &nbsp;·&nbsp; [**Background**](#-background) &nbsp;·&nbsp; [**Contact**](#-lets-talk)

</div>

<br>

---

## About

I'm a Data Science graduate (B.E. CSE, Bangalore Institute of Technology, 2026). I build end-to-end projects on real data: a question, a clean dataset, an analysis, a number, a decision, and a plain statement of what the number does **not** prove.

|   |   |
|---|---|
| 🎯 **Looking for** | Data Analyst, Business Analyst, Operations, Supply Chain and Data Operations roles in India |
| 🧠 **Strongest at** | SQL, root-cause analysis, forecasting, and turning analysis into a recommendation |
| 🧪 **How I work** | Tests, reproducible pipelines, assumptions labelled, limits written down |
| 📍 **Based in** | Bangalore, India |

---

## ▲ Featured case studies

| | Project | Question | Headline result |
|---|---|---|---|
| 📦 | **Stockwise** | How much less stock does a better forecast need? | **2 to 10% less stock** at the same fill rate |
| 🚚 | **Order-Fulfilment Diagnostic** | Why do orders arrive late? | **81.4%** of late orders come from carrier transit |
| ⚡ | **Quick-Commerce Case** | Where does the money go on a 10-minute delivery? | **Rs 27.6** contribution on a Rs 520 order (5.3%) |

<br>

### 📦 Stockwise: from demand forecast to stock decision
*How much less stock does a better forecast need, at the same service level?*

- Forecasts demand over each supplier's lead time with **LightGBM quantile models**, then sets order-up-to stock levels
- Simulated ordering, delivery and lost sales on **198 days the model never saw**
- **2 to 10% less stock** than a moving-average baseline at the same fill rate, on real Walmart M5 data (3 stores, 4 runs)
- Coverage at the 95% target rose from 85.9% (baseline) to 93 to 94%

**Tech:** `Python` `LightGBM` `pandas` `SciPy` `pytest`

<details>
<summary><b>What went wrong first, and the limits</b></summary>
<br>

The first real-data run was **worse than the baseline**. Two causes: extreme outliers in the training targets, and quantile forecasts that crossed each other. I clipped the targets, enforced monotonic quantiles, and added tests so neither can come back.

**Limits:** M5 has no costs or lead times, so both are assumptions. They change the rupee totals, not which policy needs less stock.

</details>

[**View project →**](https://github.com/Darshan14-e/Stockwise)

<br>

### 🚚 Order-Fulfilment Diagnostic
*Why do orders arrive late, and which fix is worth doing first?*

- One clean order table built in **SQL (CTEs, window functions)** from 95,082 delivered Olist orders, checked against an independent pandas rebuild
- **Carrier transit causes 81.4% of late orders**; fixing the carrier is about 90% of the available benefit
- Bad reviews rise from **9% when on time to 68 to 80%** when four or more days late
- The worst 10% of sellers cause 18% of late orders, so sellers are not the main problem
- The carrier fix would avoid about **2,473 late orders and 1,418 bad reviews**

**Tech:** `SQL` `Python` `Logistic regression` `Power BI`

<details>
<summary><b>What I did not claim</b></summary>
<br>

Repeat purchases showed no detectable effect, so I do not claim one. The data is observational, so effects are associations. Fix sizes assume the carrier can halve delays on the heaviest lanes, which is a target, not a forecast.

</details>

[**View project →**](https://github.com/Darshan14-e/order-fulfillment-diagnostic)

<br>

### ⚡ Quick-Commerce Unit Economics & a Product Bet
*Where does the money go on a 10-minute delivery, and what should the product team build?*

- Modelled contribution of **Rs 27.6 on a Rs 520 order (5.3%)**, calibrated to the margin the company reports
- A store breaks even at about **1,140 orders a day**; basket size and product margin move the money most
- Ranked six bets with **RICE**, taking impact from the model: the cart add-on came first in 54% of 5,000 re-scores
- Wrote a **PRD** and an **A/B test plan**: about 24,300 orders per arm, 4.9% false positives and 79% power in simulation

**Tech:** `Python` `Unit economics` `RICE` `A/B test design`

<details>
<summary><b>Limits</b></summary>
<br>

Only the margin totals are public. Per-order costs, retention and each bet's effect are labelled assumptions in the repo. The chart is a model, not company data.

</details>

[**View project →**](https://github.com/Darshan14-e/Quick-Comm)

---

## More projects

### 📉 Customer Churn Prediction & Retention Analytics
*Which telecom customers are likely to leave, and what should retention do about it?*

- IBM Telco data: **7,043 customers, about 26.5% churn**; audited and cleaned the data, then engineered tenure buckets, a service-stickiness score and a new-customer flag
- Compared class weighting with SMOTE and three models; chose **logistic regression with balanced class weights**: **80.2% recall, ROC-AUC 0.847**
- Explained predictions with **SHAP**; top drivers are monthly charges, contract type, tenure and new-customer status
- Turned the high-risk segment into **$2.22M of annual revenue at risk** and four retention actions
- Shipped a **Streamlit** scoring app and a **Power BI** report

**Tech:** `Python` `SQL` `scikit-learn` `SHAP` `Streamlit` `Power BI`

[**View project →**](https://github.com/Darshan14-e/Customer-Churn-Prediction)

<br>

### 🛒 Retail Customer Analytics & Data Quality
*Can the data be trusted, and who are the customers worth protecting?*

- Online Retail II (UK gift retailer, Dec 2009 to Dec 2011, about **1M transaction lines**): audited quality **before** cleaning
- Found **22.77% of rows with no customer ID** and **15.46% of invoices cancelled**; removed 34,335 duplicates, 22,950 negative quantities and 6,207 zero or negative prices
- On the cleaned data: **£8.80M revenue, £457.93 average order value**
- **RFM segmentation** into Champions, Loyal, At Risk and Lost; **920 Champions average £6,468 lifetime revenue** each
- Built a **Power BI** dashboard with DAX measures across overview, segments and data-quality pages

**Tech:** `Python` `pandas` `Power BI` `DAX`

[**View project →**](https://github.com/Darshan14-e/retail-customer-analytics)

<br>

### 🩺 Diabetes Risk Prediction
*Can health and lifestyle indicators flag diabetes risk?*

- Random Forest classifier on **253,680 survey records** of health and behavioural indicators, **83.8% accuracy**
- Built in a Jupyter notebook with scikit-learn and pandas

**Tech:** `Python` `pandas` `scikit-learn` `Jupyter`

[**View project →**](https://github.com/Darshan14-e/Diabetes_Risk-Prediction)

<br>

### 📱 Mobile Usage Analytics Dashboard
*What do smartphone usage patterns and key metrics look like at a glance?*

- Interactive **Power BI** dashboard on smartphone usage, user behaviour and trends

**Tech:** `Power BI` `DAX` `Excel`

[**View project →**](https://github.com/Darshan14-e/mobile_usage-dashbord)

---

## ▲ Skills

| | |
|---|---|
| **Analytics & BI** | SQL (CTEs, window functions) · Power BI · DAX · Excel · Dashboards · KPI reporting · Root cause analysis |
| **Data & Python** | pandas · NumPy · SciPy · Data cleaning · Data quality audits · Statistics · A/B testing |
| **Forecasting & Operations** | Demand forecasting · Inventory simulation · Safety stock · Fill rate · What-if sizing |
| **Business & Product** | Unit economics · Funnel and retention analysis · RFM · RICE prioritisation · PRD writing |
| **Machine Learning** | scikit-learn · LightGBM · SHAP · Class imbalance (class weights, SMOTE) |
| **Tools** | Git · GitHub · Jupyter · VS Code · Streamlit |

---

## ▲ Background

| | |
|---|---|
| **Data Analyst Intern** · SuprMentr Technologies (Remote) | Feb 2026 to Jun 2026 |
| **B.E. Computer Science and Engineering (Data Science)** · Bangalore Institute of Technology | 2022 to 2026 · CGPA 8.4 / 10 |
| **Co-author**, *PreCardiac: A Multimodal Deep Learning Framework for Predicting Cardiovascular Disease* | Published, with four classmates |
| **Certifications** | Juniper Networks Certified Associate (JNCIA) · Meta, Programming in Python (2026) |

---

## ▲ Roles I'm targeting

`Data Analyst` `Business Analyst` `Operations Associate` `Supply Chain Analyst` `Data Operations` `Business Operations`

---

## ▲ Currently

- Building a Power BI dashboard for the order-fulfilment project
- Going deeper on advanced SQL
- Learning PySpark and data engineering fundamentals

---

<div align="center">

## ▲ Let's talk

I'm open to analyst, operations and supply chain roles in India.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/darshan14-e/)
[![GitHub](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Darshan14-e)
[![Email](https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=white)](mailto:darshan14e@gmail.com)

<sub>I like finding the story behind the numbers and building analysis that is accurate, explainable and useful.</sub>

</div>
