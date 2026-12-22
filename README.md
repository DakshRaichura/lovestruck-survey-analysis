# LoveStruck: what gets a bookstore visitor to buy a coffee too?

LoveStruck Café & Bookstore sells both books and café items. This is my survey analysis from a six-person marketing analytics project at Boston University, February to April 2026.

[See the project page](https://dakshraichura.github.io/cafe.html) · [Open the notebook](survey_analysis.ipynb) · [Final slides](slides/LoveStruck_Quantitative_Research.pdf) · [First slides](slides/LoveStruck_Qualitative_Research.pptx)

## What I found

The survey had 73 responses. Of the 72 people who answered the purchase question, 18 (25%) bought both books and café items on their last bookstore visit.

| Question | Test | Result |
|---|---|---|
| Do people who stay longer buy both? | Welch t-test | Not significant (45 minutes against 37, p = 0.264) |
| Does atmosphere matter? | Logistic regression | Closest, but not significant (odds ratio 2.11, p = 0.107) |
| Does the reason for visiting matter? | Chi-square test | Not significant (p = 0.110) |

K-means clustering gave three groups of visitors: 33 task-focused, 28 efficient but engaged, and 7 long stayers.

![Average time spent by purchase type](images/time-spent.png)

## Limits

- The sample is small, and only 18 people bought both.
- People reported their own visits from memory.
- Many questions were about bookstores in general, not this store.

## Files

| File | What it is |
|---|---|
| `survey_analysis.ipynb` | The analysis in R, with its results |
| `slides/LoveStruck_Qualitative_Research.pptx` | The team's first presentation: reviews, store visits and interviews |
| `slides/LoveStruck_Quantitative_Research.pdf` | The team's final presentation: survey results, sales analysis and recommendations |
| `images/` | Chart used on this page |

The slides are the work of the whole team. The final presentation includes summary results from the store's sales data, shared with the store's permission. My part was the survey analysis. This repository has no raw sales data and no individual survey responses.
