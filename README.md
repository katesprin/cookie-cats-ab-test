# Should Cookie Cats Move Its First Gate? A/B Test Analysis

**A decision-focused analysis of a 90,189-player mobile game experiment: sample ratio mismatch, power, frequentist, bootstrap and Bayesian tests, a skewed guardrail metric, and a clear recommendation**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-stats-8CAAE6?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-tests%20%26%20power-1f77b4)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

In the mobile puzzle game *Cookie Cats*, players hit **gates** that force them to wait or pay before continuing. The team tested moving the first gate from **level 30 to level 40**, randomly assigning new players to each version. This project analyzes the experiment the way an experimentation team would: plan first, check that the experiment is trustworthy, then estimate effects with uncertainty and make a call.

📓 **[Notebook](notebooks/cookie_cats_ab_test.ipynb)** · 🌐 **[Notebook with all outputs (HTML)](reports/cookie_cats_ab_test.html)**

---

## Recommendation: keep the gate at level 30

| | Gate 30 | Gate 40 | Difference (95% CI) | *p* (Holm) |
|---|---|---|---|---|
| **7-day retention** (primary) | 19.02% | 18.20% | **−0.82 pp** (−1.33 to −0.31) | **0.003** |
| 1-day retention | 44.82% | 44.23% | −0.59 pp (−1.24 to +0.06) | 0.074 |
| Median rounds played (guardrail) | 17 | 16 | Mann–Whitney *p* = 0.05 | – |

- Moving the gate to level 40 **lowers 7-day retention by about 4% in relative terms**: roughly **820 fewer active players after a week per 100,000 installs**.
- A bootstrap and a Bayesian analysis agree, with a **99.9% probability** that gate 40 is worse.
- Neither 1-day retention nor engagement shows any offsetting benefit.

<p align="center">
  <img src="figures/effect_sizes.png" width="70%" alt="Effect of gate 40 on retention with 95% confidence intervals">
</p>

## What makes this analysis different

**1. It checks whether the experiment can be trusted.** The groups are 44,700 vs 45,489 players. A chi-square test flags this as a **sample ratio mismatch** (*p* = 0.009), which many write-ups of this dataset skip. The surplus sits mostly among players who quit within 0–29 rounds, which points to assignment or logging rather than the treatment.

**2. It stress-tests the conclusion against that problem.**

| Scenario | Gate 40 − gate 30 | *p* |
|---|---|---|
| Observed | −0.82 pp | 0.002 |
| 394 "missing" gate-30 players who never returned | −0.65 pp | 0.011 |
| 789 surplus gate-40 players treated as junk installs | −0.50 pp | 0.056 |

Under the harshest assumption the drop is no longer significant, but in no scenario does gate 40 come out ahead.

**3. It sizes the test before reading it.** With 44,700 players per group, the test has 80% power to detect a 0.73-point change in 7-day retention. The observed 0.82-point drop is just above that, which explains why the result is clear for day 7 and inconclusive for day 1.

**4. It handles a heavily skewed metric properly.** Game rounds range from 0 to almost 50,000 (median 16), so the guardrail uses medians, a rank test and a trimmed mean instead of a raw mean that a few extreme players would dominate.

**5. It avoids a common trap.** Comparing only players who "reached level 30" would condition on an outcome of the treatment and bias the comparison, so all players are analyzed as randomized.

<p align="center">
  <img src="figures/bootstrap_retention.png" width="90%" alt="Bootstrap distributions of the retention differences">
</p>

## Methods

- **Planning:** primary, secondary and guardrail metrics defined up front; α = 0.05 with Holm correction across the two retention metrics
- **Validity:** integrity checks, chi-square test for sample ratio mismatch, sensitivity analysis
- **Power:** minimum detectable effect at 80% power
- **Inference:** two-proportion z-tests with Wald confidence intervals; 10,000-sample bootstrap; Beta–Binomial posterior
- **Guardrail:** medians, Mann–Whitney U test, trimmed means, empirical distribution plots

## Data

[Cookie Cats A/B test data](https://www.kaggle.com/yufengsui/mobile-games-ab-testing), originally released by Tactile Entertainment through DataCamp. 90,189 players, one row each:

| Column | Meaning |
|---|---|
| `userid` | Player ID |
| `version` | `gate_30` (control) or `gate_40` (treatment) |
| `sum_gamerounds` | Game rounds played in the first 14 days |
| `retention_1` | Played again 1 day after install |
| `retention_7` | Played again 7 days after install |

## Repository structure

```
.
├── notebooks/
│   └── cookie_cats_ab_test.ipynb   # full analysis
├── reports/
│   └── cookie_cats_ab_test.html    # executed notebook
├── figures/
├── data/
│   └── cookie_cats.csv
└── requirements.txt
```

## Running it

```bash
pip install -r requirements.txt
jupyter lab notebooks/cookie_cats_ab_test.ipynb
```

Random seed 42 is used for the bootstrap and Bayesian simulations.

## Limitations

- No timestamps, so novelty effects and the risk of peeking cannot be assessed.
- No revenue data: a later gate might change purchases, which this test cannot measure.
- The cause of the sample ratio mismatch is unknown; in practice it should be investigated with engineering before relying on future tests.

## Author

**Kate Nikitina**

## License

Code is released under the [MIT License](LICENSE).
