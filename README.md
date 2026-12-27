# Mobile app funnel and A/A/B test

🇧🇷 [Leia em português](README.pt-BR.md)

A startup that sells food products through a mobile app wants to change the fonts across the interface. This project studies how users move through the purchase funnel and tests whether the new fonts change their behaviour.

**Tools:** Python, pandas, Matplotlib, SciPy, statsmodels

## Key results

- **46% of the users who see the main screen go on to pay.** The biggest loss is at the first step: 40% stop before the offers. From the cart, 96% complete the payment.
- **The experiment can be trusted.** The two control groups, which saw the same app, showed no significant difference in any event or funnel step.
- **The new fonts had no significant effect** on any event. The payment rate was 46.6% with the new fonts and 47.2% with the old ones (p = 0.60).
- **Recommendation:** the font change can be decided on design grounds, and the next experiment should focus on getting more users from the main screen to the offers.

## The funnel

![Purchase funnel](images/funnel.png)

A user counts in a step if they saw that screen **and all the previous ones**. Of the 7,419 users who saw the main screen, 4,482 also saw the offers, 3,580 of those also saw the cart, and 3,429 of those also reached the payment screen.

The order of the timestamps is not used. For about three in four users who saw both the cart and the payment screen, the payment was logged in the same second as the cart or before it. Requiring the exact order would show only 6% of users completing the path, which is a logging problem and not real behaviour.

## A/A test: checking the experiment

![Funnel of the two control groups](images/aa_funnel.png)

Groups 246 and 247 saw the same fonts, so they should behave alike. They do: both lose users at the same points, and the gaps of about 2 percentage points are compatible with chance (p between 0.13 and 0.23). With no sign of a problem in the split, the two groups can be combined and compared with the new fonts.

## A/B test: the effect of the new fonts

![A/B test results](images/ab_test.png)

No interval excludes zero, so none of the differences is significant.

## Approach

1. **Data preparation:** 244,126 events, 413 duplicates removed, and incomplete days excluded. The final sample has 7,534 users over one week.
2. **Funnel:** built with unique users, after checking whether the timestamps could be used to order the steps.
3. **Experiment:** A/A test to validate the split, then z-tests for proportions with 95% confidence intervals, a Bonferroni correction, and the minimum detectable difference.

## Limitations

The data covers a single week. The test could reliably detect differences of about 3.4 percentage points or more, so a smaller effect cannot be ruled out.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook funnel_and_ab_test.ipynb
```

The dataset was provided by the TripleTen Data Analyst course and is not included here. To run the notebook, create a `data/` folder and place `logs_exp_us.csv` in it. It is a tab-separated file with the columns `EventName`, `DeviceIDHash`, `EventTimestamp` and `ExpId`.

## About

Project developed during the TripleTen Data Analyst course, later revised and extended by Davi Djaymes Dalemole.
