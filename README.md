# Transaction Fraud Detection with SQL

SQL analysis of a company's transaction data to find likely fraudulent transactions.

## The problem
A company's transaction table (`transaction_data`) contained fraudulent activity. Using only SQL, the goal was to identify the suspicious transactions and the customers behind them.

**Columns:** `id`, `full_name`, `email`, `zip`, `ip_address`

## What the queries find
| Fraud signal | Technique |
|---|---|
| Transactions from a zip code linked to fraud (20252) | `WHERE` filtering |
| Suspicious names (e.g. "Art Vandelay", middle name "der") | `LIKE` pattern matching with `OR` |
| Traffic from private-network IPs (`10.*`) | `LIKE` on IP prefixes |
| Disposable email addresses (`temp_email.com`) | Suffix matching |
| A specific transaction (IP `120.*` + name starting "John") | Combined conditions with `AND` |

## Files
- [`fraud_detection_queries.sql`](fraud_detection_queries.sql): the queries, with comments explaining each finding
- `RPA fraud detection project data.xlsx`: the dataset

## Skills
SQL · data filtering · pattern matching · investigative analysis

## Dataset
From a Codecademy practice project. Table schema: https://s3.amazonaws.com/codecademy-content/courses/sql-queries-fraud/transaction-data.png
