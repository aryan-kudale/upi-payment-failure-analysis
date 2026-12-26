# Why Do UPI Payments Fail? (2022–2024)

![Dashboard](dashboard.png)

**[View the live dashboard](https://public.tableau.com/views/UPIPaymentFailureAnalysis_17982042141620/Dashboard1)**

## 1. The problem

Some UPI payments fail. I wanted to answer:

1. How many payments fail, and what type of failure is it?
2. Are technical failures reducing over time?
3. Which banks should be fixed first?
4. How much could we gain by reducing technical failures?

## 2. The data

- **Source:** [UPI ecosystem in India (Kaggle)](https://www.kaggle.com/datasets/unknwn20/upi-ecosystem-in-india-from), collected from NPCI
- **File used:** Remitter Banks (the bank that *sends* the money)
- **Size:** 1,750 rows: top 50 banks each month, January 2022 to November 2024

| Column | Meaning |
|---|---|
| UPI Remitter Banks | Sending bank |
| Year, Month | When |
| Total Volume (In Mn) | Number of payments, in millions |
| Approved % | Share that succeeded |
| Bd % | **Business decline**, e.g. wrong PIN or account issue |
| TD% | **Technical decline**: system or network problem |

## 3. Data preparation

I renamed the technical decline column to `TD%` and created these calculated fields.

| Field | Formula | In simple words |
|---|---|---|
| Txn Date | `MAKEDATE([Year], [Month], 1)` | Joins year and month into a date |
| Approval Rate | `SUM([Total Volume (In Mn)] * [Approved %]) / SUM([Total Volume (In Mn)])` | Share of all payments that succeeded |
| BD Rate | `SUM([Total Volume (In Mn)] * [Bd %]) / SUM([Total Volume (In Mn)])` | Share that failed as business declines |
| TD Rate | `SUM([Total Volume (In Mn)] * [TD%]) / SUM([Total Volume (In Mn)])` | Share that failed technically |
| Successful Txns | `[Total Volume (In Mn)] * [Approved %]` | Number that succeeded |
| Failed Txns | `[Total Volume (In Mn)] * ([Bd %] + [TD%])` | Number that failed |
| Payments Saved (Mn) | `SUM([Total Volume (In Mn)] * [TD%]) * [TD cut]` | Technical failures avoided |

**Why weighted rates?** A simple average treats a small bank and a huge bank as equal. Weighting by volume gives the true overall rate.

## 4. Sheet by sheet

### Sheet 1: KPIs

- **Input:** Total Volume, Approval Rate, BD Rate, TD Rate
- **What I did:** showed four headline numbers as cards
- **Result:**
  - Total payments: 362,578 Mn
  - Approved: 93.18%
  - Business declines: 5.90%
  - Technical declines: 0.92%
- **Meaning:** about 87% of failures are business declines and 13% are technical

### Sheet 2: Technical Failures Over Time

- **Input:** Txn Date (month) and TD Rate
- **What I did:** made an area chart
- **Result:** peaks above 2% in 2022 and early 2023, mostly lower afterwards
- **Meaning:** technical reliability improved

### Sheet 3: Top 10 Banks

- **Input:** bank name, Successful Txns, Failed Txns
- **What I did:** filtered the top 10 banks by volume and made a sorted, stacked bar chart
- **Colours:** teal = successful, pink = failed
- **Result:** State Bank of India handles far more payments than any other bank
- **Note:** "failed" includes both business and technical declines

### Sheet 4: Which Banks Should Be Fixed First?

- **Input:** Total Volume (X-axis), TD Rate (Y-axis), bank name
- **What I did:** made a scatter plot of the top 20 banks with average lines
- **How to read it:** right means busier, higher means more technical failures
- **Result:**
  - State Bank of India is very busy and above the average TD rate, so it comes first
  - India Post Payments Bank (about 4%) and Central Bank of India (about 2.7%) have high rates but fewer payments

### Sheet 5: What If

- **Input:** TD cut slider (0% to 100%) and Payments Saved (Mn)
- **What I did:** created a parameter so the viewer can test different targets
- **Result:** cutting technical failures by 50% avoids about 1,674 Mn failures over the period

## 5. The final dashboard

It combines all five sheets and tells one story:

**How big is the problem → Is it improving → Who is affected → Who to fix first → What we gain**

## 6. Conclusion

- Most failures are business declines, so clearer error messages and user guidance are worth exploring
- Technical declines have improved
- State Bank of India is the first priority for technical fixes

## 7. Limitations

- Only the top 50 sending banks each month are included
- The data does not give the exact reason for each failure
- A business decline is not always the user's fault
- The what-if number assumes each avoided technical failure becomes a success

## 8. Quick answers

**What did you do?**
I analysed UPI bank data in Tableau to find how often payments fail and which banks to fix first.

**Why State Bank of India, when others have higher rates?**
Its rate is above average and its volume is huge, so fixing it helps the most payments.

**What makes this more than charts?**
Volume-weighted rates, separating the two failure types, a priority view and a what-if slider.

## Tools

Tableau Public
