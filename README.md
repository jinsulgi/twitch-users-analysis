# Who watches Twitch?

Are younger people the main audience on Twitch? I ran a survey of Twitch users and tested it with a multiple regression. The answer turned out to be the opposite of what I expected.

## Question

Twitch was built for live video games, and video games are often associated with teenagers. So the prediction was simple: **younger people watch Twitch more often**.

## Data

An online survey shared on several platforms. Each respondent gave their age group, gender, how often they watch Twitch and how often they play video games (both on a 1–5 scale, from *rarely* to *every day*).

- 222 responses, **142 complete** ones kept for the analysis
- Most respondents are 18–24, and most play video games every day

![Distribution of age, Twitch viewing frequency and gaming frequency](figures/twitch-description.png)

## Method

Ordinary least squares regression with statsmodels:

```
Twitch viewing = β0 + β1 × age + β2 × gaming time + ε
```

## Results

| Variable | Coefficient | t | p |
|---|---|---|---|
| Age | +0.561 | 3.26 | 0.001 |
| Gaming time | +0.318 | 3.66 | < 0.001 |

R² = 0.19 (F = 16.0, p < 0.001)

![Forest plot of the regression coefficients](figures/twitch-forest-plot.png)

- **Age has a positive effect**: in this sample, older respondents watch Twitch *more* often, so the prediction is not supported.
- **Gaming time has a positive effect**: people who play more also watch more.
- The model only explains about 19% of the variance, so other factors matter more.

## Limitations

- Small sample, dominated by 18–24 year olds.
- Correlation, not causation.
- Gender may be a confounder: gaming is often associated with men, which could explain part of the differences in Twitch use.

## Files

| File | Content |
|---|---|
| `AHMED_ALI_Morgane_projet3.ipynb` | Data cleaning, descriptive plots and regression |
| `TwitchDataFile.csv` | Survey responses |
| `Rapport_Exam03_Morgane_AhmedAli.pdf` | Written report (English) |
| `Support_Oral_Morgane_AhmedAli.pdf` | Slides for the oral presentation |

## Run it

```bash
pip install pandas seaborn matplotlib scipy statsmodels jupyter
jupyter notebook AHMED_ALI_Morgane_projet3.ipynb
```

*Project carried out in February 2025.*
