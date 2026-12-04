# Transaction Fraud Analysis: Rule-Based Detection with SQL

Educational project on the public IEEE-CIS Fraud Detection dataset. The goal is to find transaction segments with an elevated fraud rate and to evaluate simple detection rules by what they catch and what they cost in false positives.

**Tools:** Python, SQL (DuckDB), pandas, matplotlib, Jupyter Notebook

## Key Findings

- The dataset contains 590,540 transactions, 20,663 of them fraudulent (a 3.5% baseline fraud rate).
- **Product type is the strongest single signal.** `ProductCD = C` has an 11.69% fraud rate (~3.3x the baseline) and holds 38.8% of all fraud from only 11.6% of transactions.
- **Card type matters too.** Credit cards show a 6.68% fraud rate versus 2.43% for debit (~2.75x), on a large segment of 148,986 transactions.
- **Combining signals trades coverage for precision.** `ProductCD = C AND card6 = credit` reaches a 16.92% fraud rate (~4.8x the baseline), but catches 22.6% of fraud instead of 38.8%.
- **A third condition did not help.** Restricting that rule to outlook.com / hotmail.com payer domains lowered precision to 14.2% and coverage to 6.7%, so the best rule found is `ProductCD = C AND card6 = credit`.
- **Large volume is not the same as high risk.** Visa, Mastercard and gmail.com hold most of the fraud in absolute terms, but their fraud rates are close to the baseline; their share is driven by volume.

## Detection Rules Evaluated

Each rule is a simple filter on the data. Precision is the fraud rate among flagged transactions; coverage is the share of all fraud the rule catches.

|       Rule      | Flagged | Fraud caught | Precision | Coverage | Legitimate flagged per fraud caught |
|-----------------|--------:|-------------:|----------:|---------:|------------------------------------:|
| `ProductCD = C` |  68,519 |     8,008    |  11.69%   |  38.76%  |                 ~7.6                |
| `card6 = credit`| 148,986 |     9,950    |     6.68% |   48.15% |                 ~14.0               |
| `ProductCD = C AND card6 = credit` | 27,551 | 4,663 | 16.92% | 22.57% | ~4.9 |
| `... AND P_emaildomain IN (outlook.com, hotmail.com)` | 9,709 | 1,379 | 14.20% | 6.67% | ~6.0 |

![Detection rules: precision vs coverage](images/rules_comparison.png)

**Trade-off.** The broadest rule (`credit`) catches the most fraud but flags about 14 legitimate transactions for every fraud caught. Narrowing it with `ProductCD = C` cuts that to about 4.9, at the cost of catching less than half as much fraud as before. No simple rule achieves both high precision and high coverage, so such rules are better used as one risk signal among several or as a trigger for additional verification, not as an automatic block.

## Fraud Rate by Segment

| ProductCD | Transactions | Fraud | Fraud rate | Share of all fraud |
|-----------|-------------:|------:|-----------:|-------------------:|
|   C       |   68,519     | 8,008 |   11.69%   |       38.76%       |
|   S       |   11,628     | 686   |    5.90%   |       3.32%        |
|   H       |   33,024     | 1,574 |    4.77%   |       7.62%        |
|   R       |   37,699     | 1,426 |    3.78%   |       6.90%        |
|   W       |   439,670    | 8,969 |    2.04%   |       43.41%       |

![Fraud rate by product type](images/fraud_by_product.png)

`W` has the lowest fraud rate (2.04%) but the largest absolute fraud volume, because it makes up about 74% of all transactions. Flagging it would create a very high number of false positives.

Other segments examined:

- **Card network (`card4`):** a weak standalone signal. Visa and Mastercard hold 96% of fraud but sit near the baseline (3.48% and 3.43%). Discover is higher at 7.73% but covers only 2.5% of fraud.
- **Payer email domain (`P_emaildomain`), domains with at least 1,000 transactions:** outlook.com stands out at 9.46% and hotmail.com at 5.30%, while gmail.com is 4.35%. The commonly assumed risky `anonymous.com` came out below the baseline (2.32%).

## Method

1. Computed the baseline: total transactions and total fraud.
2. Grouped transactions by one column at a time (`ProductCD`, `card4`, `card6`, `P_emaildomain`) and compared each group's fraud rate with the 3.5% baseline.
3. Looked at group size before trusting a result, and excluded domains with fewer than 1,000 transactions (and treated card categories of a few dozen rows as too small to interpret).
4. Turned the most promising segments into filter rules and measured flagged volume, fraud caught, precision and coverage for each.
5. Combined conditions with `AND` and checked whether each added condition actually improved the rule.

## Limitations

- Rules were found and evaluated on the same data, with no holdout set, so real-world performance would likely be lower.
- Several segments and combinations were tried after looking at the data, which increases the chance of picking up patterns that do not generalize.
- Fraud labels come from the dataset's own definition (based on reported chargebacks), so some real fraud may be unlabeled and some labels may be noisy.
- Many columns are anonymized, and the meaning of `ProductCD` codes is not disclosed, so results are described without interpreting what each code represents.
- `TransactionDT` is a time offset in seconds rather than a real timestamp, so time-of-day analysis was not attempted.
- Only `train_transaction.csv` was used; the identity table (device information) was not analyzed.
- This is a learning project on a public dataset, not production work.

## Data

IEEE-CIS Fraud Detection (Vesta), available on Kaggle: https://www.kaggle.com/c/ieee-fraud-detection

Accepting the competition rules is required to download the files. The data is not included in this repository because of the competition terms.

## How to Reproduce

1. Download `train_transaction.csv` from the Kaggle page above and place it in a `data/` folder next to the notebook.
2. Install the dependencies:

```
pip install duckdb pandas matplotlib ipykernel
```

3. Open `analysis.ipynb` in Jupyter or VS Code and run all cells.

## Repository Structure

```
.
├── README.md
├── analysis.ipynb      # queries, results and commentary
├── images/             # charts used in this README
└── .gitignore          # excludes data/ and .venv/
```
