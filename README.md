# One More Video

**Does late-night YouTube cost me steps the next day?**

DSA210 Term Project, Umut Akın, Sabancı University, Fall 2026

> When I stopped watching before 1 AM, my day looked normal.
> When I kept going past 2 AM, I walked about **1,700 fewer steps**.

![Median steps by the time of my last video](figures/last_video_hour.png)

## The short version

| | Late-night YouTube | Other days |
|---|---:|---:|
| Days | 204 | 358 |
| Median steps | **5,370** | **6,279** |

- I walk less on days that start with YouTube after midnight (**p = 0.005**).
- The gap is still about **700 steps** after accounting for weekday and month.
- *When* I stop seems to matter: the drop appears only after 1 AM.

## Why this question?

I often tell myself "one more video" after midnight. I wanted to know if those nights leave a mark on the next day, using data I already had without knowing it: my YouTube history and the step counter in my phone.

## Data

Both datasets are my own and cover **19 April 2025 to 22 December 2026**.

| Source | Raw records | What I use |
|---|---:|---|
| YouTube watch history (Google Takeout) | 21,080 videos | When each video was opened |
| Apple Health (iPhone) | 22,271 step records | Steps per day |

```
YouTube history ──> videos per day ──┐
                                     ├──> one row per day ──> clean ──> 562 days
Apple Health ─────> steps per day ───┘
```

- **Late-night day:** I opened at least one video between 00:00 and 05:00.
- **Steps:** counted only after 05:00 on the same day, so night walks do not mix in.
- **Removed:** 15 days abroad and 36 days with no YouTube record (613 → 562 days).

**Privacy:** the raw exports contain private information, so they are not in this repository. The shared table, [`daily.csv`](data/processed/daily.csv), has only daily counts and no video titles.

## Hypothesis

- **H0:** Daily steps have the same distribution on late-night days and other days.
- **H1:** Daily steps are lower on late-night days.

| Question | Method | Result |
|---|---|---|
| Do I walk less on late-night days? | Mann-Whitney U (one-sided) | p = 0.005, **reject H0** |
| Do late nights depend on the weekday? | Chi-square | p = 0.020, yes |
| Is the gap only a calendar effect? | Regression with weekday and month | −699 steps, p = 0.018, 95% CI [−1,278, −119] |

I chose Mann-Whitney U because daily steps are skewed: a few very active days pull the mean up. The chi-square result shows why the regression is needed, since some weekdays have more late nights than others.

![Steps on late-night days and other days](figures/steps_boxplot.png)

The whole box shifts down on late-night days, but the two boxes overlap a lot. The effect is real but modest.

## When does it start to matter?

| Last video | Days | Median steps |
|---|---:|---:|
| No night video | 358 | 6,279 |
| 00:00-00:59 | 68 | 6,364 |
| 01:00-01:59 | 69 | 5,195 |
| 02:00-04:59 | 67 | **4,603** |

This part is exploratory. I looked at it after the main test, so I treat it as a pattern and not as a confirmed result.

## Comparing similar days

Late nights are not spread evenly: some months and weekdays have more of them. So I also compared days that were **similar before the night began**: same kind of weekday and month, with similar steps and videos the day before (causal inference, 530 days).

First, I estimated how likely each day was to be a late-night day (propensity score). The two groups cover a similar range, so comparable days exist on both sides.

![Propensity score overlap](figures/propensity_overlap.png)

| Method | Idea | Estimated effect |
|---|---|---:|
| Naive difference | Compare the averages directly | −706 steps |
| Matching | Pair each day with its most similar "twin" | −632 steps |
| Inverse propensity weighting | Give more weight to unusual days | −745 steps |
| Outcome model | Predict each day with and without YouTube | −751 steps |

All methods point the same way. They only adjust for what I measured, so something I did not record, like exams or free days, could still explain part of the gap.

## What I cannot claim

- **YouTube is not proven to be the cause.** Exam weeks or free days could affect both my nights and my steps.
- **I do not know how long I watched.** The export only shows when a video was opened.
- **Steps are counted only when I carry my phone.**
- **This is one person.** The result describes me, not everyone.

## Repository

| File | Content |
|---|---|
| [`analysis.ipynb`](analysis.ipynb) | Reading the raw data, cleaning, hypothesis tests |
| [`visualization.ipynb`](visualization.ipynb) | Charts |
| [`causal.ipynb`](causal.ipynb) | Matching, weighting and outcome model |
| [`data/processed/daily.csv`](data/processed/daily.csv) | One row per day |
| [`figures/`](figures) | Saved charts |

To run the charts:

```
pip install -r requirements.txt
jupyter notebook visualization.ipynb
```

`analysis.ipynb` needs the private raw files, but its outputs are saved in the notebook.

## Next steps

- [x] Prepare the data
- [x] Test the main hypothesis
- [x] Control for weekday and month
- [x] Compare late nights with similar days (causal inference)
- [ ] Add confidence intervals to the causal estimates
- [ ] Build an interactive website
