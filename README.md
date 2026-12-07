# Telecom Customer Churn — Financial Impact Model

Predicting which telecom customers will churn, then translating that risk into **dollars of revenue at risk** so a limited retention budget can be aimed where it protects the most money.

> Personal data-science / FinTech portfolio project by Michael Matara. Status: analysis through model scoring complete; probability calibration in progress.

---

## Key Results

- Analyzed **7,043 customers** and identified the strongest churn signals: **month-to-month contracts (43% churn)** and **first-6-month tenure (53% churn)**.
- Built and compared **logistic regression** and **random forest** models; selected logistic regression for higher ranking quality and recall: **ROC-AUC 0.85, ~80% recall** on actual churners.
- Layered a **customer-value model** on top of churn probability to rank revenue at risk — surfacing that the **top ~6% of customers account for ~16% of total at-risk revenue**, so retention effort can be concentrated, not spread evenly.

> Note on metrics: the model is evaluated on ROC-AUC / recall / precision rather than raw accuracy, because ~74% of customers stay (a "predict no churn" baseline scores 73.5% while catching zero churners).

---

## Methodology

1. **Data prep** — cleaned `TotalCharges` (11 new-customer blanks set to 0, not dropped); encoded categoricals; kept a readable frame for EDA and an encoded frame for modeling.
2. **EDA** — quantified churn by contract, internet type, payment method, tenure, and monthly charges.
3. **Modeling** — logistic regression vs. random forest, stratified train/test split, `class_weight="balanced"`.
4. **Financial layer** — combined predicted churn probability with 12-month customer value to rank revenue at risk.

## Honest Limitations

- With `class_weight="balanced"`, mean predicted probability (~0.41) runs above the true churn rate (0.265), which **inflates the absolute dollar figures**. The **ranking is order-preserving**, so the targeting and the "~6% → ~16%" concentration finding hold regardless.
- Next step: probability calibration (`CalibratedClassifierCV`) to make the dollar estimates reliable, then a cost-benefit analysis of a specific retention offer.

---

## Repository Structure

```
telco-churn-financial-impact/
├── README.md
├── data/
│   └── telco_clean.csv              # model-ready data (see Data Source below)
├── notebooks/
│   └── Telco Customer Churn.ipynb
├── dashboard/
│   └── Telco Customer Churn.pbix    # Power BI dashboard — IN PROGRESS
├── docs/
│   └── project_writeup.pdf          # business + technical write-up
└── requirements.txt
```

## Reproduce

```bash
pip install -r requirements.txt
jupyter notebook "notebooks/Telco Customer Churn.ipynb"
```

## Tech Stack

Python · Pandas · NumPy · scikit-learn · Jupyter · Power BI

## Data Source

Dataset: **IBM Telco Customer Churn** (public sample dataset, ~7,043 rows). This data was **not collected by me** — it is redistributed here for reproducibility and credited to its original IBM source. All analysis, modeling, and the financial-impact layer are my own work.
