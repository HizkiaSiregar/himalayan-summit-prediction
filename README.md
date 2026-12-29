# Pre-Climb Summit Success Prediction for Himalayan Expeditions

Supervised classification of whether a climber reaches the summit, using only information known before the climb. Individual final project for CS531 Data Science, Yuan Ze University.

**Author:** Hizkia Gaynell Pascal Siregar (s1156063)
**Course:** CS531 Data Science (Prof. Anal Paul)

---

## Overview

The project uses the Himalayan Database records of expeditions in the Nepal Himalaya to estimate the chance that a climber reaches the summit. Three models are compared: logistic regression, random forest and gradient boosting.

Two research questions guide the work:

1. Which pre-climb factors are associated with summit success?
2. How well do the models predict success when leakage is controlled and when the test years come after the training years?

Two tests answer the second question:

- **Test 1, leakage:** five column sets (A to E) are compared, and random folds are compared with folds grouped by expedition, so that teammates never appear on both sides of a split.
- **Test 2, time shift:** the models are trained on expeditions up to 2009 and tested on expeditions from 2010 onward.

## Data

| Item | Detail |
|---|---|
| Source | Himalayan Database, via the TidyTuesday release of 2020-09-22 |
| Tables | members (76,519 rows), expeditions (10,364 rows), peaks (468 rows) |
| Merged data | 76,518 climbers, 31 columns, 10,349 expeditions, 391 peaks |
| Period | 1905 to spring 2019 |
| Target | Summit success (38.2% of climbers) |

TidyTuesday release: https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-09-22

The data are public and are not copied into this repository.

## Main results

| Model | AUC, expedition-grouped 5-fold | AUC, time split (test 2010 onward) |
|---|---|---|
| Logistic regression | 0.727 | 0.678 |
| Random forest | 0.779 | 0.702 |
| Gradient boosting | 0.791 | 0.694 |

- Random folds overstate the tree models by about 0.03 AUC. The logistic regression score does not change.
- Adding columns known only after the climb raises the score sharply (random forest reaches 0.995 with one such set), which shows how leakage inflates results.
- Scores fall on later years because the summit rate rose from 32.9% in the training years to 49.1% in the test years.
- In the final logistic model, supplemental oxygen has the largest odds ratio (19.3, adjusted for the other inputs). Odds ratios describe associations, not causes.

## Repository contents

| File | Description |
|---|---|
| `NOTEBOOK_FILENAME.ipynb` | Complete analysis: loading, cleaning, exploration, regression, prediction and both tests |
| `README.md` | This file |

## How to run

**In Google Colab (no installation):**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1tydiTYolxWk332YGcQYReIW4K1dfcw8r?usp=sharing )

Choose **Runtime, Run all**. The notebook loads the data from the TidyTuesday repository, so an internet connection is needed.

**Locally:**

```bash
git clone https://github.com/HizkiaSiregar/himalayan-summit-prediction.git
cd himalayan-summit-prediction
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
jupyter notebook NOTEBOOK_FILENAME.ipynb
```

## Tools

Python, pandas, NumPy, scikit-learn, statsmodels, matplotlib. Claude (Anthropic) assisted with the notebook code and report drafting, as stated in the GenAI declaration of the report.

## Limitations

The data cover only the Nepal Himalaya through spring 2019. Records come from interviews, trekking peaks are only partly covered, and the copy used here has no identifier linking a returning climber across expeditions. Odds ratios are associations. The results should not be read as advice on whether to attempt a climb.

## Acknowledgements

Data compiled by Elizabeth Hawley and Richard Salisbury (The Himalayan Database). TidyTuesday release prepared by Alex Cookson.
