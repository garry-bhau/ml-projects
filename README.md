# Machine learning projects

Eight projects on public datasets. Each folder has one notebook with the code, charts, results and limits.

| # | Project | Question | Result on unseen data |
|---|---|---|---|
| 01 | [Bike demand](01_bike_demand/bike_demand.ipynb) | How many bikes will be rented in a given hour? | Off by 44 bikes on average, against 80 for a simple average. Mean demand is 219 |
| 02 | [House prices](02_house_prices/house_prices.ipynb) | What will this house sell for? | Typical error 5.6%, against 14.2% for the baseline |
| 03 | [Customer churn](03_customer_churn/customer_churn.ipynb) | Which customers are about to leave? | ROC AUC 0.843. Calling 32% of customers reaches 68% of those who leave |
| 04 | [Spam filter](04_spam_filter/spam_filter.ipynb) | Is this text message spam? | 85.5% of spam caught, 1 of 904 genuine messages blocked |
| 05 | [Credit default](05_credit_default/credit_default.ipynb) | Will this customer miss next month's payment? | ROC AUC 0.781. 962 of 1,327 defaulters flagged |
| 06 | [Card fraud](06_card_fraud/card_fraud.ipynb) | Is this transaction fraudulent? | Checking 56 of 56,746 payments finds 53 of 74 frauds |
| 07 | [Hospital readmission](07_hospital_readmission/hospital_readmission.ipynb) | Will this patient be back within 30 days? | ROC AUC 0.675. The top 10% by risk return 2.5 times as often as average |
| 08 | [Power usage](08_power_usage/power_usage.ipynb) | How much electricity will a home use tomorrow? | Off by 0.413 kWh per hour, against 0.425 for a 7-day average. A small gain |

The costs and budgets used to choose thresholds are assumptions, and each notebook says so.

## Three things these projects check

- **Leakage.** Columns that would not exist at prediction time are removed, and data is split by time or by person where that matters.
- **A baseline.** Every model is compared with a simple rule.
- **One final test.** Choices are made on validation data. The test set is scored once.

The next step, a churn system with an API, tests and monitoring, is in
[churn-prediction-system](https://github.com/garry-bhau/churn-prediction-system).

## Run it

```
pip install -r requirements.txt
jupyter notebook
```

Made with Python 3.14. Two data files are over GitHub's 100 MB limit. Add them before running those notebooks:

- `06_card_fraud/data/creditcard.arff`: the "creditcard" dataset on OpenML
- `08_power_usage/data/household_power_consumption.txt`: "Individual household electric power consumption", UCI Machine Learning Repository

Built with AI assistance (Claude).
