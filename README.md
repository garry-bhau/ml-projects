# Machine learning projects

Eight projects on public datasets. Each folder has one notebook with the full code, charts and results.

| # | Project | Question | Type |
|---|---|---|---|
| 01 | [Bike demand](01_bike_demand) | How many bikes will be rented in a given hour? | Regression |
| 02 | [House prices](02_house_prices) | What will this house sell for? | Regression |
| 03 | [Customer churn](03_customer_churn) | Which customers are about to leave? | Classification |
| 04 | [Spam filter](04_spam_filter) | Is this text message spam? | Text classification |
| 05 | [Credit default](05_credit_default) | Will this customer miss next month's payment? | Classification |
| 06 | [Card fraud](06_card_fraud) | Is this transaction fraudulent? | Classification with rare events |
| 07 | [Hospital readmission](07_hospital_readmission) | Will this patient be back within 30 days? | Classification |
| 08 | [Power usage](08_power_usage) | How much electricity will a home use tomorrow? | Time series forecasting |

The next step, a full churn system with an API, tests and monitoring, is in the separate `churn-prediction-system` repository.

## Data

Keep each `data` folder next to its notebook. Two files are over GitHub's 100 MB limit, so they aren't included. Put them here before running those notebooks:

- `06_card_fraud/data/creditcard.arff`: the "creditcard" dataset on OpenML
- `08_power_usage/data/household_power_consumption.txt`: "Individual household electric power consumption", UCI Machine Learning Repository
