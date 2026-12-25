# PLN-Token-Sales-Dashboard
Note: The data used in this project is dummy data created specifically for demonstration and development purposes. It does not represent actual PLN sales data.

## Business Questions

- How much electricity is sold, and how much revenue does it generate?
- How large is the share of unpaid (arrears) transactions?
- Which areas, service categories and payment channels contribute the most?
- Which area needs attention first?

## Dashboard

[Open the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/9e6c9532-60f6-4bb3-a9a7-607c2c32f244)

| Metric | Value |
|---|---|
| Transactions | 15,000 |
| Areas | 35 |
| Total revenue | Rp3.65 billion |
| Electricity sold | 3.31 million kWh |
| Arrears rate | 11.9% |
| Top payment channel | PLN Mobile (64.9%) |

Filters: date range, province, service category and area.

## Excel Workflow

A separate, smaller sample is used to demonstrate the data preparation steps in Excel:

1. **Audit:** check negative and missing values.
2. **Cleaning:** 125 raw transactions reduced to 120 clean rows.
3. **Integration:** join customer and service tariff master data with `XLOOKUP`.
4. **Feature engineering:** calculate the bill (`Total_Tagihan = kWh x tariff`).
5. **Dashboard:** pivot tables and charts.

## Case Study: Cirebon vs Bogor

| Metric | Cirebon | Bogor |
|---|---|---|
| Transactions | 440 | 409 |
| Electricity sold (kWh) | 96,981 | 89,536 |
| Revenue | Rp102.85 million | Rp97.62 million |
| Unpaid transactions | 48 (10.9%) | 61 (14.9%) |

Cirebon sold 8.3% more electricity, while Bogor's arrears rate is 4 percentage points higher.

### Recommendations for Bogor

1. Prioritize collection by bill amount and late-payment history.
2. Monitor the arrears rate weekly and evaluate how many customers settle their bills.
3. Send payment reminders 3 days before the due date, with a follow-up after it.

These are proposals and have not been tested.

## Files

| File | Content |
|---|---|
| `PLN Sales Analysis.xlsx` | Data audit, cleaning, integration and Excel dashboard |
| `Dashboard Looker.pdf` | Static export of the Looker Studio dashboard |

## Tools

Microsoft Excel (XLOOKUP, pivot tables) and Looker Studio.
