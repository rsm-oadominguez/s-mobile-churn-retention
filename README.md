# Churn Prediction and Retention Strategy — S-Mobile

**Tools:** Python · Polars · pyrsm · scikit-learn · XGBoost · Plotnine  
**Models:** Logistic Regression · XGBoost  
**Techniques:** Churn Modeling · Cross-Validation · PDP / PIP Interpretation · Counterfactual Action Simulation · CLV Economics

Solo-led MSBA team project focused on predicting telecom churn, identifying actionable drivers, and translating model outputs into retention policies with measurable economic impact.

## At a Glance

- Built and compared churn models for a telecom customer base using logistic regression and tuned XGBoost
- Improved holdout AUC from **0.695** to **0.762**
- Designed targeted retention actions for the top 10% highest-risk customers
- Estimated that a low-cost engagement offer could save about **42 churners per 30K customers**
- Found that the low-usage engagement action generated about **22.5K SGD** in net value under the proposed assumptions

![Partial dependence plots for key churn drivers](./assets/s-mobile-pdp.png)

Partial dependence plots show that handset age, overage, tenure, occupation, and low usage are the most decision-relevant churn signals in the tuned XGBoost model.

---

## Business Problem

A telecom provider wants to reduce monthly churn without offering the same intervention to every customer. The challenge is to identify which customers are most likely to leave, understand the drivers behind that risk, and recommend actions that are economically justified.

This project combines predictive modeling with retention strategy design. Instead of stopping at a churn score, the analysis links model outputs to operational interventions such as device upgrades, plan right-sizing, service recovery, and low-usage engagement.

---

## Approach

### Predictive Modeling

The project uses a standard train/test split to compare:

| Model | Role |
|---|---|
| Logistic Regression | Interpretable benchmark |
| XGBoost | Primary predictive model |

The tuned XGBoost model was selected because it improved holdout AUC from **0.695** for logistic regression to **0.762** and produced stronger concentration of churn in the highest-risk deciles.

### Driver Interpretation

After model selection, the project uses variable importance and partial dependence plots to identify the main churn drivers:

- `eqpdays`: older handset age increases churn risk
- `overage`: high overage suggests plan mismatch and bill shock
- `months`: early-tenure customers are more likely to churn
- `occupation`: segment-level differences help with targeting
- `mou`: very low usage is a strong churn signal

### Action Design

The project then translates these signals into five candidate interventions:

1. Device upgrade / trade-in offer
2. Plan right-sizing and overage relief
3. Early-tenure onboarding support
4. Low-usage engagement offer
5. Quality remediation / service recovery

For business recommendations, the notebook uses a weighted XGBoost model so predictions align better with the representative sample's real-world churn rate.

---

## Key Results

> Representative sample: 30K customers · Monthly churn baseline: about 2.31% · Currency: SGD

### Model Performance

| Model | Holdout AUC |
|---|---|
| Logistic Regression | 0.695 |
| Baseline XGBoost | 0.751 |
| Tuned XGBoost | **0.762** |

### Simulated Action Impact

Using the weighted XGBoost model on the representative sample:

| Action | Mean Churn After Action | Estimated Churners Saved per 30K |
|---|---:|---:|
| Device upgrade | 2.05% | 79.0 |
| Plan right-size | 2.06% | 75.6 |
| Low-usage engage | 2.17% | 41.8 |
| Quality fix | 2.29% | 7.6 |
| Onboarding | 2.31% | 0.7 |

### Targeting Policy

The final policy targets the **top 10% highest-risk customers** and assigns one action per customer based on the most relevant driver signal:

- `device_upgrade`: 1,140 customers
- `plan_rightsize`: 563 customers
- `quality_fix`: 541 customers
- `low_usage_engage`: 437 customers
- `onboarding`: 175 customers

### Economics

Three actions were evaluated with a 60-month CLV framework:

| Action | Breakeven Value / Customer | Proposed Cost | Net Value / Customer | Total Net Value |
|---|---:|---:|---:|---:|
| Device upgrade | 70.48 | 150 | -79.52 | -90.6K |
| Low-usage engage | 56.38 | 5 | **+51.38** | **+22.5K** |
| Quality fix | 8.69 | 20 | -11.31 | -6.1K |

### Business Recommendation

Prioritize the low-usage engagement program. It is the only tested intervention that remains clearly profitable under the proposed cost assumptions. Device upgrades and quality-fix offers should not be deployed broadly at current costs; they require tighter targeting or cheaper execution.

---

## Deliverables

- [s-mobile.ipynb](./s-mobile.ipynb): end-to-end notebook with modeling, driver interpretation, action design, and CLV economics
- `data/`: telecom churn dataset and field descriptions
- `assets/`: exported PDP visual used in the README
- [requirements.txt](./requirements.txt): Python dependencies for reproduction

---

## Project Structure

```text
├── s-mobile.ipynb
├── assets/
│   └── s-mobile-pdp.png
├── data/
│   ├── s_mobile.parquet
│   ├── s_mobile_description.md
│   └── s_mobile_1M_description.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Setup

```bash
pip install -r requirements.txt
```

Then run `s-mobile.ipynb` top to bottom.

## Data Note

This repo uses an S-Mobile telecom customer case dataset provided for academic analysis. The project includes training, test, and representative samples designed for churn-model development and business evaluation.

## Interpretation Note

The action simulations in this repo are **model-based counterfactuals**, not causal estimates. They should be interpreted as directional decision support for prioritizing retention programs, not as guaranteed experimental lift.

---

## Skills Demonstrated

- Churn modeling and holdout evaluation
- XGBoost tuning with cross-validation
- Model interpretation with PDP and variable importance
- Translating risk scores into targeting policies
- CLV-based intervention economics
- Business recommendation writing from predictive outputs
