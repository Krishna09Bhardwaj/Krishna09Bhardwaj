[← Portfolio](https://github.com/Krishna09Bhardwaj) · [Sahayak →](https://github.com/Krishna09Bhardwaj/Krishna09Bhardwaj/blob/main/projects/sahayak/README.md)

# Sentinel
**Fraud detection and settlement reconciliation for restaurants**

`Python` `LightGBM` `scikit-learn` `SHAP`

A restaurant expects ₹460 after fees. The delivery platform pays ₹340. **Should the owner dispute the ₹120 difference?**

![Simulated settlement review showing expected payout, actual payout and the refund deduction](./demo.svg)

*12-second simulated walkthrough · Fictional amounts · No live transactions*

### Try it · What would you do with the ₹120 difference?

<details>
<summary>🟢 &nbsp; Accept the deduction</summary>

**₹340 received · ₹120 still unexplained**

The arithmetic balances. The refund reason is missing. Accepting now could leave the merchant short.

</details>

<details>
<summary>🔎 &nbsp; Inspect the refund evidence</summary>

**₹460 expected − ₹120 refund = ₹340 received**

Choose a fictional evidence record to see how the decision changes.

<details>
<summary>📄 &nbsp; A missing item worth ₹120 is documented</summary>

✅ **Reconciled** · ₹340 due · ₹340 received · ₹0 outstanding

</details>

<details>
<summary>📄 &nbsp; The platform reversed the refund but kept the deduction</summary>

🟠 **Prepare a dispute** · ₹460 due · ₹340 received · ₹120 outstanding

Attach the reversal record and settlement line for review.

</details>
</details>

<details>
<summary>🚩 &nbsp; Flag fraud immediately</summary>

**Insufficient evidence.** A delivered order can still have a missing item. Inspect the refund evidence before escalating.

</details>

<details>
<summary><strong>Would you dispute it? Open the review note</strong></summary>

Illustrative figures only. This example simplifies fees and taxes.

| Item | Amount |
|---|---:|
| Expected payout after fees | ₹460 |
| Recorded payout | ₹340 |
| Refund deduction to check | ₹120 |

If the delivery status says “delivered,” the next step is to compare the refund reason with the delivery evidence. A completed delivery can still warrant a refund. The alert alone cannot establish fraud.

</details>

## How it works

I built Sentinel to match restaurant orders to settlement entries, flag unusual patterns and explain which signals contributed to an alert.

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

## Modeling decisions

- **Three classifiers.** I trained separate LightGBM models for rider collusion, refund abuse and wrongful merchant deductions. This lets me examine errors for each problem separately.
- **Class imbalance.** I used class weights during training and stratified splits to preserve the share of positive examples.
- **Delivery anomalies.** An Isolation Forest flags unusual patterns in location and delivery data. I treat these as additional evidence for review.
- **Interpretability.** SHAP shows which inputs pushed an individual prediction up or down. A feature contribution alone cannot establish why a deduction occurred.

## Evaluation

I tracked precision, recall and F1 by fraud type. Precision matters when a merchant has limited time to review alerts. Recall matters when overlooked deductions accumulate across many orders.

The current experiment uses the test split for threshold selection. Before quoting a performance figure, I would choose thresholds on a validation split and evaluate once on untouched, later settlements.

---

*Prototype using synthetic scenarios. Source code and datasets remain private.*
