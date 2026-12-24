# Mobile app funnel and A/A/B test

🇧🇷 [Leia em português](README.pt-BR.md)

A startup that sells food products through a mobile app wants to change the fonts across the interface. This project studies how users move through the purchase funnel and tests whether the new fonts change their behaviour.

**Tools:** Python, pandas, Matplotlib, SciPy, statsmodels

## Key results

- **46% of users go from the main screen to payment.** The biggest loss is at the first step: 40% of users never open the offers.
- **The new fonts had no significant effect** on any event. The payment rate was 46.6% with the new fonts and 47.2% with the old ones (p = 0.60).
- **Recommendation:** the font change can be decided on design grounds, and the next experiment should focus on getting more users from the main screen to the offers.

![Purchase funnel](images/funnel.png)

![A/B test results](images/ab_test.png)

## Approach

1. **Data preparation:** 244,126 events, 413 duplicates removed, and incomplete days excluded. The final sample has 7,534 users over one week.
2. **Funnel:** built with unique users. About three in four buyers have the payment logged in the same second as the cart or before it, so a strict time-ordered funnel would report 6% completion instead of 46%.
3. **Experiment:** A/A test to validate the split, then z-tests for proportions with 95% confidence intervals, a Bonferroni correction, and the minimum detectable difference.

## Limitations

The data covers a single week. The test could reliably detect differences of about 3.4 percentage points or more, so a smaller effect cannot be ruled out.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook funnel_and_ab_test.ipynb
```

The dataset was provided by the TripleTen Data Analyst course and is not included here. To run the notebook, place `logs_exp_us.csv` in the `data/` folder. It is a tab-separated file with the columns `EventName`, `DeviceIDHash`, `EventTimestamp` and `ExpId`.

## About

Project developed during the TripleTen Data Analyst course, later revised and extended by Davi D Dalemole.
