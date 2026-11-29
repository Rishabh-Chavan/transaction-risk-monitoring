Transaction Risk Monitoring 

## Project overview

The project aims to highlight potential financial risks from unusual transactions by using Structured Query Language (SQL) and Excel to flag suspicious activity and assess exposure. It is designed to evaluate transaction data against seven distinct statistical and behavioral risk rules, calculate composite risk scores ranging from 10 to 50, classify transactions into risk tiers (Critical, High, Medium, and Low), and aggregate alerts into high-level KPI cards and trend charts.

## The Problem
 
Compliance and risk teams review thousands of transactions, and most are harmless. The real risk hides in a few patterns:
 
- Cash broken into pieces just under the reporting limit to avoid detection
- Large or round-number wires to high-risk countries
- Bursts of activity on a single day
- Customers moving far more money than their declared profile
- Customers whose KYC rating is lower than how they actually behave

Reviewing everything by hand is slow, and a flat "amount over X" rule creates too many false alerts. 

## System Workflow

1. **Detect.** Run seven rules that look for known red-flag behavior.
2. **Score.** Add points for every rule that matches. A transaction that matches several rules scores higher than one that matches a single rule.
3. **Tier.** Convert the total to a risk tier.
4. **Alert.** Add flagged transactions to a ranked list with the matched rules, such as `Amount Outlier, New Acct`.
5. **Review.** Start at the top of the list and use the alert reason to guide the investigation.

| Tier     | Score range | Illustrative handling |
| -------- | ----------: | --------------------- |
| Critical |  50 or more | Review first.         |
| High     |    30 to 49 | Review the same day.  |
| Medium   |    15 to 29 | Review in batches.    |
| Low      |     1 to 14 | Monitor or sample.    |
| None     |           0 | No alert raised.      |

### Transaction Analysis and Red Flags

Every rule asks a question about transaction amount, frequency, timing, counterparty, or the account's history.&#x20;

| Red flag                   | Catch                                                                   | Default trigger                                                  | Risk Description                                                          | Points |
| -------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------- | -----: |
| Amount outlier             | A payment far larger than the account's normal                          | Absolute Z-score above 3 against the account's own history       | Account takeover, stolen card, or unusual withdrawal                      |     25 |
| Velocity spike             | Many transactions in a short window                                     | More than 6 in 60 minutes                                        | Card testing or cash-out after a breach                                   |     20 |
| Structuring                | Several payments just under a reporting limit on one day                | 3 or more between 9,000 and 9,999 against a 10,000 limit         | Deliberate avoidance of reporting and a common money-laundering indicator |     30 |
| Off-hours activity         | Activity in a low-traffic window                                        | Hour 00 to 05, before 06:00                                      | Automated or unauthorized use                                             |     10 |
| Geographic risk            | A high-risk country or a country other than the customer's home country | 8 listed countries, or the country differs from the home country | Cross-border laundering or compromised credentials                        |     20 |
| Duplicate transaction      | The same account and amount close together                              | Within 15 minutes; both transactions are flagged                 | Double charge or replayed payment                                         |     15 |
| New account, large payment | A large payment on a very young account                                 | Account is 7 days old or less and amount is at least 5× typical  | Mule accounts and bust-out fraud                                          |     25 |

Structuring receives the most points because it indicates intentional evasion. An outlier alone might be a legitimate purchase, but an outlier on a week-old account scores 50 and becomes Critical.

## Example&#x20;

| Transaction ID | Account ID | Amount | Risk Tier | Risk Score | Triggered Rule  |
| -------------- | ---------- | ------ | --------- | ---------- | --------------- |
| TXN0002618     | ACC00066   | 100000 | Medium    | 25         | Amount Outliner |
| TXN0002619     | ACC00015   | 1500   | Medium    | 15         | Duplicate       |
| TXN0002620     | ACC00015   | 1500   | Medium    | 15         | Duplicate       |

## SQL detection and scoring

1.
   <Image src="https://files.readme.io/f0c726d8052b572db168fc36b2c7251c04a8227203b9046516857012991a2448-sql_pipeline.png" framed={true} />


SQL turns raw transaction rows into a ranked alert list through four layers of views.<br />

1. **Configure thresholds.** Store every trigger point in`risk thresholds`, not inside a query. Update a row to change the velocity limit, structuring band, or new-account definition.


   <Image src="https://files.readme.io/e1aef956653755483c9487fae7a0222736f77db0b4660eef976631e2dd9909cf-E_sql_schema.png" framed={true} />


2. **Run each red flag independently.** Each rule has its own view. The structuring view finds transactions just below the reporting limit, groups them by account and day, and keeps only the days that meet the count threshold.


   <Image src="https://files.readme.io/99d1c90ca35b23d0173b063a313f3faf8a6ec9a1a25a7ef3ad19b4e7ea9ca83c-F_sql_structuring_rule.png" framed={true} />


3. **Score rule matches.** `UNION ALL` stacks the seven rule outputs into a list of transaction, matched rule, and points. A `CASE` expression then converts each transaction total into a tier.


   <Image src="https://files.readme.io/9b64b29e833d4da6f923d735d2ed4eb0eb0ee3c210aa8e67ea31cbeac01554a7-G_sql_scoring_union.png" framed={true} />


4. **Publish queryable alerts.** The scored view feeds an `alerts` audit table and reporting views for KPI summaries, rule breakdowns, Top 10 alerts, and highest-risk accounts.&#x20;

## Author

<Anchor target="_blank" rishabhchavan11@outlook.com">@RC</Anchor>
