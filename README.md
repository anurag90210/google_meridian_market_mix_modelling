# Marketing Mix Modelling with Google Meridian

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anurag90210/google_meridian_market_mix_modelling/blob/main/notebooks/meridian_mmm.ipynb)

A Bayesian marketing mix model that estimates how much revenue each marketing channel drives, tests how far those estimates can be trusted, and turns them into a budget recommendation. It is built in Python with [Google Meridian](https://developers.google.com/meridian).

> **This project uses dummy data.** The results show the method at work. They are not findings about a real business.

## Summary

- **Fit:** the model explains 92% of the week-to-week variation in sales. Its average error is 9.8%, and 10.1% on weeks it was not shown.
- **Revenue split:** about 14% of revenue is credited to paid media, 18% to promotions, 1% to CRM and 68% to the baseline.
- **Budget:** moving the same 2017 budget between channels, by up to 30% each, gives an estimated 2.2% more media-driven revenue.
- **Main caution:** most channel ROIs stay close to the assumptions the model started with. Only door drops moved clearly. A lift test would be needed before making a real budget decision.

## The business question

A retailer spends £162m over three years across 15 paid channels while also running promotions all year. Sales peak after Christmas, when TV spend peaks too. The project asks:

1. How much revenue does each channel bring in, after allowing for seasonality, promotions and other factors?
2. What does the next £1 in each channel return?
3. How should the budget be split?

## Data

The dataset has 156 weeks of national data, from January 2015 to December 2017, with £2.26bn of sales. The file does not state a currency, so pounds are an assumption. See the [data guide](data/README.md) for every column.

![Weekly sales and media spend](images/sales_and_spend.png)

TV takes 54% of media spend and print takes 17%. Some channels ran in only a few weeks: vouchers in one, door drops in three and inserts in 11.

## Method

The model splits weekly sales into a baseline, calendar and market factors, promotions and media. For media, it allows for two effects:

- **Carry-over (adstock):** advertising keeps working for some weeks after it runs.
- **Saturation (Hill curve):** each extra pound does less than the one before.

| Part | Choice |
|---|---|
| Outcome | Weekly revenue |
| Paid media | 15 channels, each with its own ROI prior and carry-over shape |
| Unpaid media | CRM, which has no spend data |
| Promotions | Five promotions, measured against a sixth |
| Controls | Store count, GDP growth, competitor activity, Christmas and January sale days, Easter, first and last promotion weeks, yearly seasonality |
| Baseline | Changes over time, with 12 knots |
| Sampling | NUTS, 4 chains with 1,000 kept draws each |

The [methodology page](docs/methodology.md) explains each choice, the priors and how the model was improved from an 18.7% error to 9.8%.

## Is the model reliable?

![Actual sales against the model](images/model_fit.png)

| Check | Result |
|---|---|
| Sampling converged | Highest R-hat 1.01, no divergent transitions |
| Fit on all weeks | R² 0.92, MAPE 9.8%, weighted MAPE 9.4% |
| Fit on a random 10% of weeks held out | R² 0.90, MAPE 10.1%, weighted MAPE 11.3% |
| Meridian's automated review | PASS, health score 98 out of 100 |
| Did the data change the ROI assumptions? | **REVIEW** for cinema, video on demand, display and paid social |
| Weekly baseline | Average above zero in all 156 weeks, but the range dips below zero in a few |
| Leftover errors | Slight week-to-week pattern (Durbin-Watson 2.42) and not perfectly normal (Shapiro-Wilk p = 0.02) |

The leftover errors mean the ranges below should be read as approximate.

## Results

### Where revenue comes from

![Share of revenue](images/revenue_share.png)

\* Promotions are measured against `promo_gxd`, because one promotion is always running. The 18% is not what would be lost by stopping all promotions.

### ROI by channel

![ROI by channel](images/roi_by_channel.png)

| Channel | ROI | 90% range | Return on the next £1 |
|---|---|---|---|
| Brand search | 4.2 | 1.1 to 9.9 | 1.8 |
| Generic search | 2.6 | 0.6 to 6.3 | 1.2 |
| Door drops | 2.4 | 0.7 to 4.6 | 1.8 |
| TV | 2.1 | 0.7 to 4.0 | 1.1 |
| Print | 1.2 | 0.3 to 2.9 | 0.6 |

**How to read this:** the orange marks show the assumption each channel started with. Where the blue dot sits on the orange mark, the data added little and the ROI is mostly the assumption. Brand search ranks first largely because it was assumed to. Every range except brand search's also includes 1, the point where revenue only covers the spend.

### How much does TV's ROI depend on the assumptions?

![TV ROI under four baseline priors](images/tv_roi_sensitivity.png)

Four versions of the model with different baseline assumptions predict held-out weeks about equally well, yet TV's ROI runs from 1.2 to 3.9. Accuracy alone cannot say which is right. These versions were compared before the final change to how one promotion is flagged.

### Budget recommendation

![Suggested change in spend](images/budget_shift.png)

| Scenario for 2017 | Spend | Change in media-driven revenue |
|---|---|---|
| Same budget, each channel can move ±30% | £51.7m | +2.2% (about £2.3m) |
| 10% more budget, optimised | £56.8m | +2.1% against spreading the extra 10% evenly |
| Flexible budget, until the next £1 returns £1 | £50.4m | +1.7% |

The model favours TV, door drops, search and inserts over print, radio and the smaller channels. These are model estimates, not measured gains, and they depend on the ROI assumptions.

## Limitations

- **ROI priors are illustrative.** They are not based on experiments or company benchmarks.
- **Small channels are mostly assumption.** Changing how the priors are stated moves cinema's ROI from 0.8 to 2.0.
- **One promotion is assumed to add nothing before Christmas.** `promo_new` is switched off in 10 pre-Christmas weeks, because no other promotion runs then and the data cannot separate it from the seasonal dip.
- **The data is national only.** Regional data would make channel effects much easier to separate.
- **ROI is measured on revenue, not profit.**

**What I would do next:** run a TV lift test and use it to set the TV prior, collect regional data, and replace revenue with margin in the budget step.

## Run it yourself

**In Google Colab:** open the notebook with the badge at the top, run the install cell, restart the session, then run from the data cell down. Upload `data/mmm_modelling_data_v2.csv` when asked.

**On your computer** (Python 3.12 or 3.13):

```bash
git clone https://github.com/anurag90210/google_meridian_market_mix_modelling.git
cd google_meridian_market_mix_modelling
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/meridian_mmm.ipynb
```

The saved charts are images, so they show on GitHub. Running the notebook makes the interactive versions.

The notebook fits three models, which can take 10 minutes or more. For a quick test, set the environment variable `MMM_RUN_MODE=quick`; its results are not reliable enough to report.

## Repository contents

| Path | Contents |
|---|---|
| [`notebooks/meridian_mmm.ipynb`](notebooks/meridian_mmm.ipynb) | Full analysis with explanations and saved results from a Google Colab run |
| [`docs/methodology.md`](docs/methodology.md) | How the model works and why it is set up this way |
| [`data/`](data/README.md) | Dummy dataset and column guide |
| `images/` | Charts used on these pages |
| `requirements.txt` | Package versions |

**Tools:** Python, Google Meridian, TensorFlow Probability, ArviZ, pandas, Matplotlib, Altair
