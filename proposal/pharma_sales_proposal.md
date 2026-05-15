# Stat 248 final project proposal

Tong An

## The question

This project asks whether pharmacy sales in respiratory and allergy drug classes show stronger seasonality and short lag dependence than common non respiratory classes. I plan to focus on `R03` for drugs used to treat obstructive airway diseases and `R06` for antihistamines. I will compare them with the analgesic categories `N02BA` and `N02BE`.

**My main question is: Do the daily sales series for `R03` and `R06` show stronger weekly and annual seasonality, along with stronger short lag dependence, than the analgesic series? I also want to know whether models that account for those temporal patterns can predict short term demand better than simpler non seasonal baselines.**

I think this is a meaningful question because respiratory and allergy medication demand is tied to real recurring patterns. Cold and flu seasons matter. Pollen seasons matter. Even weekly buying habits may matter. A clear yes answer would mean that `R03` and `R06` have more visible seasonal structure and stronger autocorrelation than the comparison categories, and that time series models that include seasonality produce lower prediction error. A clear no answer would mean that these categories do not look much different from the baseline series, and that seasonal models do not help very much.

## Description of the data

I will use the Kaggle dataset `Pharma Sales Data` by `milanzdravkovic`, which I have already downloaded for this project. The dataset includes pharmacy sales aggregated at hourly, daily, weekly, and monthly resolutions. My main analysis will use the daily file, `salesdaily.csv`.

The daily data contain 2,106 consecutive observations from January 2, 2014 to October 8, 2019, with no missing calendar days. The file includes eight medication sales series observed over the same dates: `M01AB`, `M01AE`, `N02BA`, `N02BE`, `N05B`, `N05C`, `R03`, and `R06`. It also includes calendar variables such as `Year`, `Month`, and `Weekday Name`, which will help with interpretation and visualization.

The data are already in hand, so the preprocessing should be manageable. I will parse the dates, confirm continuity, consider a variance stabilizing transformation if needed, and create train and test splits that preserve time order.

## Why this is a time series problem

This is a time series problem because the observations are not independent across days. Sales on one day may depend on what happened in the previous few days, and they may also reflect recurring weekly or annual patterns. If I ignored that dependence structure and treated each day as unrelated to the next, I would lose the main signal I care about. For this project, temporal dependence is not just something to adjust for. It is part of the actual question. I want to know whether respiratory and allergy medication sales have recurring patterns that differ from the comparison categories, and that requires explicit time series methods.

## Proposed methods

I will use three main methods from class.

**First, I will use dependence diagnostics such as the ACF and PACF, along with basic transformations when needed.** This will help me see whether the series have strong short lag structure and whether stationarity adjustments are necessary before fitting models.

**Second, I will use spectral analysis to identify dominant periodicities in the daily series.** This should help me see whether `R03` and `R06` show especially strong weekly cycles or longer seasonal patterns, and whether those patterns differ from the analgesic categories.

**Third, I will fit ARIMA or seasonal ARIMA models for `R03` and `R06` and compare them with simpler non seasonal baselines.** I will evaluate predictive performance using time ordered train and test splits, or a rolling forecast setup if that works better for the series. I plan to use measures such as RMSE and MAE, and I will also check residual behavior to make sure the fitted models are reasonable.

I chose these methods because they answer different parts of the same question. The dependence diagnostics describe short run structure. The spectral analysis looks at repeating cycles. The ARIMA style models test whether explicitly modeling those features leads to better prediction and a clearer interpretation of the sales patterns.

## Expected outcomes

I expect `R03` and `R06` to show stronger seasonality than the non respiratory comparison categories, but probably not in exactly the same way. My guess is that `R03` will show stronger cold season effects, while `R06` may follow a different annual pattern that is more related to allergy seasons.

**A positive result** would look like clear periodic patterns in the spectral analysis, noticeable dependence in the ACF and PACF, and better out of sample performance for seasonal models than for simpler baselines. **A null result** would look like weak periodicity, weak autocorrelation, and little improvement from seasonal modeling. That would still be useful to know, because it would suggest that variation in these medication categories is driven more by irregular shocks than by stable recurring patterns.

## Sources

Kaggle. Pharma Sales Data dataset. [https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data)
