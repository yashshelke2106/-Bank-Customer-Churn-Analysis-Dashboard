# Bank customer churn: who leaves, and who to call first

A one-page Power BI report on 10,000 customers of a bank in France, Germany and Spain. 2,037 of them (20.4%) have left.

## What the data says

1. **Age matters most.** Customers aged 40 to 59 are 35% of the base but 63% of those who left. 37% of them have gone, against 10% of the under-40s.
2. **Germany loses twice as many.** It has 25% of the customers and 40% of the leavers.
3. **A second product goes with staying, a third with leaving.** 326 customers hold three or four products, and 280 of them have left.
4. **Inactive members leave almost twice as often:** 27% against 14%.
5. **Leavers had more money in the bank.** They were 20% of customers and held 24% of all balances.
6. **Credit score, years with the bank and owning a credit card barely matter.** Churn stays between 17% and 23% whichever way you cut them.

| Churn rate by | | | | |
|---|---|---|---|---|
| **Age** | under 40: 10% | 40 to 49: 31% | 50 to 59: 56% | 60 and over: 28% |
| **Country** | France: 16% | Spain: 17% | Germany: 32% | |
| **Products held** | one: 28% | two: 8% | three: 83% | four: 100% (60 people) |

## What I'd do

**Call inactive customers aged 40 to 59 first.** They are 1,769 people, 18% of the base, and 41% of everyone who left. Nearly half of that group has already gone.

Then look at the customers with three or four products one by one. There are only 326, and something about how those products were sold or priced is going wrong.

## The report

[`customer_bank_churn.pbix`](customer_bank_churn.pbix) opens in Power BI Desktop, which is free. The data is inside the file. The page shows leavers by gender, number of products, age, balance and country, with filters for country and gender.

Churn rate is the average of the `Exited` column, which is 1 for customers who left and 0 for the rest.

## What it can't tell you

- **When people leave.** The data has no dates, so it is one snapshot.
- **Whether a call would help.** These are differences between groups, not causes. The way to find out is to call a random half of the target group and compare.
- **How a particular bank behaves.** `Churn_Modelling.csv` is a public practice data set that doesn't name its source.
