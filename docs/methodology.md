# Methodology

This page explains how the model works and why it is set up this way. The [README](../README.md) has the summary and results. The full code is in the [notebook](../notebooks/meridian_mmm.ipynb).

## 1. What the model estimates

A marketing mix model explains weekly sales as the sum of several parts:

```
sales = baseline + controls + promotions + media effects + noise
```

In Meridian's terms, for each week *t*, with sales scaled so that 0 is the average week and 1 is one standard deviation:

```
kpi_t = mu_t                                     time-varying baseline (knots)
      + sum( gamma_c * control_c,t )             store count, GDP, competitor, calendar
      + sum( gamma_n * promotion_n,t )           promotions
      + sum( beta_m * Hill(Adstock(media_m))_t ) media, with carry-over and saturation
      + noise_t
```

The model is Bayesian. It starts from stated beliefs (priors), updates them with the data, and returns a range of plausible values for each quantity instead of a single number.

### Adstock: advertising keeps working after the week it runs

Adstock spreads each week's media over the following weeks, up to eight here. Two decay shapes are used:

| Shape | Behaviour | Channels |
|---|---|---|
| Geometric | Strongest at once, then fades quickly | Brand search, generic search, display, paid social, digital radio, inserts, vouchers, CRM |
| Binomial | Flatter, so more of the effect arrives later | TV, video on demand, radio, print, magazine, out-of-home, cinema, door drops |

### Hill: each extra pound does less than the last

The Hill function bends the media effect so that returns diminish as activity rises. This is why the model reports two figures for each channel:

- **ROI** is the average revenue per £1 spent.
- **Marginal ROI (mROI)** is the revenue from the next £1. Budget decisions should use this one.

## 2. Preparing the data

**Channels.** All 15 paid channels are modelled separately. Each has an activity measure, which drives the effect, and a spend measure, which is used to calculate ROI. CRM has no spend, so it gets a contribution but no ROI.

**Promotions.** Exactly one of the six promotions is on in every week, so the six columns always add up to 1. Including all six would make the model unsolvable. `promo_gxd` is therefore the reference, and every promotion result means "compared with `promo_gxd`".

**Promotion edges.** Sales are about 40% higher in the last week of a promotion and about 35% lower in the first week of the next one, compared with the surrounding weeks. A flag that is on for the whole promotion cannot show that spike and dip, so two extra flags mark those weeks.

**Christmas.** Boxing Day falls on a different weekday each year, so a "Christmas week" flag lands on the wrong week in some years. The model instead counts how many days of each week fall in four windows: before Christmas, 24–25 December, the Boxing Day sale and the January sale.

**Other seasonality.** An Easter flag and two pairs of sine and cosine terms cover the rest of the yearly pattern.

## 3. Priors

| Quantity | Prior | Reason |
|---|---|---|
| Channel ROI | Log-normal, one per channel, with means from 0.8 (cinema) to 4.0 (brand search) | **Illustrative starting points**, not benchmarks or experiment results |
| Adstock decay | Beta, one per channel | Longer carry-over for broadcast, shorter for digital |
| Baseline knots | Normal(-0.32, 0.5) | The baseline should sit below average sales, because average sales already include media |
| Controls | Normal(0, 0.5) | Meridian's default allows impossibly large swings |
| Noise | Half-normal(1) | Same reason |
| Promotion share of revenue | Truncated normal(0, 0.05) | Centred on "no difference from the reference promotion" |

The -0.32 is worked out from the ROI and CRM priors, so it must be recalculated if those change. It also means the baseline prior is not independent evidence about media.

**Prior predictive check.** Before fitting, the model simulates sales from the priors alone. With Meridian's default baseline, control and noise priors, 44% of simulated weeks had negative sales, which is impossible. With the priors above, that falls to 13%, and actual sales stay inside the simulated 90% range in every week.

![Prior predictive check](../images/prior_predictive_check.png)

## 4. How the model was improved

The first version had an average error (MAPE) of 18.7%. These steps were compared while some small channels were still grouped together and before the priors were tightened:

| Version | R² | MAPE | Holdout MAPE | TV ROI |
|---|---|---|---|---|
| 6 knots, simple Christmas flags | 0.78 | 18.7% | 17.8% | 3.1 |
| 12 knots, no promotion-edge flags | 0.78 | 18.5% | 16.5% | 2.7 |
| 12 knots, promotion-edge flags | 0.88 | 13.6% | 11.0% | 3.1 |
| **12 knots, promotion-edge flags, Christmas day counts** | **0.92** | **9.8%** | **10.0%** | **2.4** |
| Same, with every ROI prior mean doubled | 0.93 | 9.6% | 9.7% | 4.3 |

Two lessons came out of this:

1. **The error came from the calendar, not from media.** Better promotion and Christmas controls almost halved it. TV's ROI also fell, because TV had been given credit for part of the Christmas peak.
2. **A better fit does not prove a better ROI.** Doubling the ROI priors nearly doubled TV's ROI but changed MAPE by only 0.2 points.

The same random holdout weeks were used to compare versions, so the holdout error is a little optimistic as a measure of truly new data.

### The negative baseline

Meridian's baseline check passed, but it looks only at the three-year total. Week by week, the baseline was below zero in 11 of 156 weeks, mostly just before Christmas.

The cause was `promo_new`. No other promotion ever runs before Christmas, so the model could not separate its effect from the seasonal slump. The final model switches `promo_new` off in the 10 pre-Christmas weeks where it ran and uses the tighter priors above. The average baseline is then above zero in every week.

**This assumes `promo_new` added nothing in those 10 weeks, and the data cannot test that.**

## 5. Checking the model

| Check | Question it answers |
|---|---|
| R-hat and effective sample size | Did the four sampling chains agree, with enough independent draws? |
| Divergent transitions | Did the sampler run into regions it could not explore properly? |
| R², MAPE and wMAPE | How close are predictions to actual sales? |
| Holdout | How large is the error in weeks the model did not see? |
| Residual tests | Is there a pattern left in the errors? |
| Prior against posterior | Did the data change the starting belief, or is the result just the assumption? |
| Meridian model review | Nine automated checks with an overall status and health score |
| Contribution-prior refit | Do conclusions hold when beliefs are stated as revenue shares instead of ROIs? |

## 6. Budget optimisation

Meridian's optimiser uses the fitted response curves to look for the split of spend that gives the most incremental revenue. It is applied to 2017 spend in three scenarios:

1. **Same budget:** each channel can move by up to 30% either way.
2. **10% more budget:** search spend cannot fall. Paid social, video on demand and display can double. Every other channel can move by up to 30%.
3. **Flexible budget:** each channel can move by up to 50%, and spending stops where the next £1 returns £1 of revenue. That is break-even on revenue, not on profit.
