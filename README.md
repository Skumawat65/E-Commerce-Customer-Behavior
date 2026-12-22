# E-commerce Customer Behavior Analysis & Churn Prediction

Analysing how e-commerce customers shop and predicting which customers are likely to churn (stop buying).

## Summary
This project analyses 1,000 (synthetic) e-commerce customers to understand their shopping behavior and predict who is likely to churn. The main finding is that **inactivity is the strongest warning sign**: churned customers had gone about 46 days without buying, versus 24 days for loyal ones. A Logistic Regression model with balanced class weights identifies about 65% of churning customers, so a retention team could target them early.

## Dataset
`ecommerce_customers.csv`: 1,000 customers and 17 columns covering profile (age, gender, city tier, device, membership), behavior (visits, session time, cart additions, orders, discounts, returns, days since last purchase), spending, satisfaction score and a churn label.

> **Note:** this is a **synthetic (computer-generated) dataset** created for practice, so the patterns are illustrative and not from a real business.

## Steps
1. Loaded the data and checked for missing values (25 each in `age` and `satisfaction_score`).
2. Filled missing values with the median and converted both columns to integers.
3. Explored the data with group summaries and charts.
4. Encoded categorical columns with `pd.get_dummies`.
5. Split into 800 training and 200 test customers (stratified, `random_state=42`).
6. Compared Logistic Regression and Random Forest using 5-fold cross-validation.
7. Evaluated Logistic Regression on the test set, then retrained it with balanced class weights.

## Key Insights
- **35.3%** of customers churned.
- **Gold** members spend about 2.8x more than **Basic** members (about 9,700 vs 3,440 on average).
- Customers who churned had gone about **46 days** since their last purchase, compared with about **24 days** for those who stayed. They also ordered less (3.6 vs 5.0 orders) and were less satisfied (3.25 vs 3.63).

![Average spend by membership](spend_by_membership.png)
![Inactivity vs churn](inactivity_vs_churn.png)

## Model Results

| Model | Cross-validation accuracy |
|---|---|
| Logistic Regression | 72.8% |
| Random Forest | 71.9% |

Logistic Regression was chosen because it scored slightly higher and is easy to interpret.

| Version | Test accuracy | Recall for churners |
|---|---|---|
| Standard | 66.5% | 34% |
| Balanced class weights | 66.0% | 65% |

The standard model barely beat a baseline that always predicts "no churn" (64.5%) and missed most churners. Balancing the classes raised churner recall from 34% to 65% at the cost of more false alarms, which is a good trade when the goal is to catch customers at risk.

**Strongest churn drivers:** days since last purchase and return rate increase churn risk, while more orders, higher satisfaction and Gold/Silver membership reduce it.

## Recommendations
- Send a re-engagement offer to customers who have not purchased for about 30 days.
- Look into products and categories with high return rates.
- Encourage Basic members to upgrade, since higher tiers spend more and churn less.

## Limitations
- The data is synthetic, so real-world results may differ.
- The test set is small (200 customers), so accuracy figures are approximate.
- The model is only moderately accurate; more features such as product category or purchase history could help.

## Tools
Python, pandas, scikit-learn, Matplotlib, Jupyter Notebook

## Author
**NAME:** Shalini Kumawat 
**INTERN ID:** CIS921
