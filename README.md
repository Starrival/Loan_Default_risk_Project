# Loan Default Risk Analysis

A data analysis project that scores loans by default risk and flags the active ones that need manual review. Built in Python (Google Colab) with pandas, NumPy and Matplotlib.

## Business problem

A lender needs to know which borrowers are likely to default and which active loans the credit team should check first. Reviewing every loan by hand is slow, so this project ranks them by risk.

## Key findings

**Portfolio:** 601 loans to 500 borrowers, worth $13.31M in original loan amount. 146 loans ($3.30M) have defaulted, a default rate of 24.3%.

### Risk tiers

| Risk tier | Loans | Loan amount | Default rate |
|---|---|---|---|
| Low | 177 | $3.54M | 10.7% |
| Medium | 260 | $5.78M | 19.2% |
| High | 164 | $3.99M | 47.0% |

High Risk loans are 27% of all loans but account for 53% of defaults (77 of 146).

### What goes with default

- **Credit score shows a clear trend.** Default rates are 43.2% below 580, 36.1% at 580–669, 20.8% at 670–739 and 12.9% at 740+.
- **Income matters less consistently.** Rates are 29.7% under $40k, 26.8% at $40k–$65k, 17.0% at $65k–$80k, 25.0% at $80k–$100k and 18.5% above $100k.
- **Employment status makes little difference.** Part-time is 27.7%, self-employed 24.8%, full-time 23.9%, retired 23.3% and contract 22.7%.
- **Some states rank high, on few loans.** Virginia is 58.3% (7 of 12), California 50.0% (6 of 12), Missouri 41.9% (13 of 31) and Texas 41.7% (5 of 12).

### Loans to act on

| Priority | Rule | Loans | Loan amount |
|---|---|---|---|
| Critical | Late and High Risk | 24 | $0.59M |
| High | Other Late loans, or Current and High Risk | 117 | $2.91M |
| Monitor | Current and Medium Risk | 119 | $2.57M |

The 141 Critical and High loans ($3.50M) are flagged for manual review.

## Recommendations

- Review the 24 Critical loans first, then the 117 High priority loans.
- Apply extra checks to new applications that score as High Risk.
- Collect more data before setting any state-based rule.

---

# Technical details

## Data

| File | Contents | Rows × columns |
|---|---|---|
| `loan_applications.csv` | Loan amount, term, interest rate, DTI ratio, status, default flag | 601 × 12 |
| `borrower_profiles.csv` | Age, state, income, credit score, employment, home ownership | 500 × 11 |
| `loan_risk_scored.csv` | Output: merged data with categories, risk score and review flags | 601 × 38 |

## What I did

1. **Explored and merged** the two datasets with a left join on `borrower_id`. A borrower can have more than one loan, so the result has one row per loan.
2. **Grouped borrowers** by annual income, years employed and credit score, and added numeric sort columns for later use in Power BI.
3. **Built a rule-based risk score** out of 100.
4. **Assigned risk tiers**: Low (0–30), Medium (31–60) and High (61–100).
5. **Flagged loans for manual review.**
6. **Visualised** default rates by state, employment status, income and credit score, plus the distribution of risk scores.

### Risk score

| Factor | Max points | Points rise when |
|---|---|---|
| Credit score | 35 | score is lower |
| Debt-to-income ratio | 30 | ratio is higher |
| Interest rate | 15 | rate is higher |
| Annual income | 10 | income is lower |
| Years employed | 10 | tenure is shorter |

The weights are hand-picked, not fitted by a model.

## Limitations

- The score was checked on the same data it describes, not on a separate test set.
- Current and Late loans count as non-defaults, although they could still default.
- Interest rate may already reflect the lender's own view of risk.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Add `loan_applications.csv` and `borrower_profiles.csv`, and update the file paths (the notebook uses `/content/`).
3. Run all cells to produce `loan_risk_scored.csv`.
