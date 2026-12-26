# Sentinel
**Fraud detection and settlement reconciliation for restaurants**

A restaurant sees a refund deduction on its payout even though the order was marked delivered. Which records should the owner check before disputing it?

I built Sentinel to connect the payout line to the original order, flag unusual patterns and explain why a deduction deserves review. The prototype uses simulated settlements and synthetic fraud scenarios.

## From order to review

```mermaid
flowchart LR
 A[Restaurant orders] --> C[Match orders to payouts]
 B[Settlement entries] --> C
 C --> D[LightGBM classifiers]
 E[GPS and delivery status] --> F[Isolation Forest]
 D --> G[SHAP explanations]
 G --> H[Merchant review]
 F --> H
```

## Example review

Illustrative figures only. This example simplifies fees and taxes.

| Item | Amount |
|---|---:|
| Expected payout after fees | ₹460 |
| Recorded payout | ₹340 |
| Refund deduction to check | ₹120 |

If the delivery status says “delivered,” the next step is to compare the refund reason with the delivery evidence. A completed delivery can still warrant a refund. The alert alone cannot establish fraud.

## Modeling decisions

- **Three classifiers.** I trained separate LightGBM models for rider collusion, refund abuse and wrongful merchant deductions. This lets me examine errors for each problem separately.
- **Class imbalance.** I used class weights during training and stratified splits to preserve the share of positive examples.
- **Delivery anomalies.** An Isolation Forest flags unusual patterns in location and delivery data. I treat these as additional evidence for review.
- **Interpretability.** SHAP shows which inputs pushed an individual prediction up or down. It explains the model's reasoning, without establishing the cause of a deduction.

## Evaluation

I tracked precision, recall and F1 by fraud type. Precision matters when a merchant has limited time to review alerts. Recall matters when overlooked deductions accumulate across many orders.

The current experiment uses the test split for threshold selection. Before quoting a performance figure, I would choose thresholds on a validation split and evaluate once on untouched, later settlements.

**Stack** · Python · LightGBM · scikit-learn · SHAP

*Public project notes by Krishna Bhardwaj. Source code and datasets remain private.*
