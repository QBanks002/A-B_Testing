# A/B Test Analysis — Marketing Campaign Performance
**Tools:** Python · scipy · pandas · matplotlib · Jupyter  
**Data:** Marketing A/B Test Campaign Dataset (Kaggle)  
**Records Analyzed:** 59 daily observations across Control and Test campaigns (August 2019)

---

## Business Question
Does the Test campaign generate statistically significantly better conversion outcomes than the Control campaign — and does its click-through advantage translate into a lower cost per purchase at scale?

---

## Project Summary
Conducted a full A/B test analysis comparing a Control and Test marketing campaign across a 30-day experiment window. Engineered conversion funnel metrics including CTR, conversion rate, cost per click, and cost per purchase. Applied independent samples t-tests with Cohen's d effect size calculations across five key performance metrics. Delivered a structured business recommendation memo based on statistical findings and ROI comparison.

---

## Repository Structure
```
ab-test-marketing/
├── data/
│   └── raw/                              # control_group.csv, test_group.csv
├── notebooks/
│   └── ab_test_analysis.ipynb            # Full analysis notebook
├── outputs/
│   ├── chart1_funnel.png                 # Conversion funnel comparison
│   ├── chart2_trends.png                 # Daily trend and spend analysis
│   └── hypothesis_test_results.csv       # Statistical test results table
└── README.md
```

---

## Data Source
| Dataset | Source | Records | Granularity |
|---|---|---|---|
| A/B Test Marketing Campaign | [Kaggle — rohankulakarni](https://www.kaggle.com/datasets/rohankulakarni/ab-test-marketing-campaign-dataset) | 59 rows (29 Control + 30 Test) | Daily campaign metrics |

---

## Engineered Features
Raw data contained spend, impressions, reach, clicks, searches, view content, add to cart, and purchase counts. The following metrics were calculated:

| Metric | Formula |
|---|---|
| Click-Through Rate (CTR) | Website Clicks / Impressions × 100 |
| Conversion Rate | Purchases / Website Clicks × 100 |
| Cost Per Click | Spend / Website Clicks |
| Cost Per Purchase | Spend / Purchases |
| Add to Cart Rate | Add to Cart / Website Clicks × 100 |

---

## Descriptive Statistics

| Metric | Control Mean | Test Mean | % Change |
|---|---|---|---|
| Impressions | 109,559 | 74,585 | -31.92% |
| Reach | 88,845 | 53,492 | -39.79% |
| Website Clicks | 5,321 | 6,032 | +13.37% |
| Purchases | 522.79 | 521.23 | -0.30% |
| CTR (%) | 5.10 | 10.24 | +100.78% |
| Conversion Rate (%) | 11.48 | 9.23 | -19.60% |
| Cost Per Click ($) | 0.49 | 0.47 | -4.08% |
| Cost Per Purchase ($) | 5.05 | 5.90 | +16.83% |

---

## Hypothesis Testing Results
**Method:** Independent samples t-test (two-tailed) | **Alpha:** 0.05  
**Effect size:** Cohen's d — Negligible (<0.2), Small (0.2–0.5), Medium (0.5–0.8), Large (>0.8)

| Metric | Control Mean | Test Mean | p-value | Significant | Cohen's d | Magnitude |
|---|---|---|---|---|---|---|
| Purchase | 522.79 | 521.23 | 0.9761 | NO | -0.0079 | Negligible |
| Website Clicks | 5,320.79 | 6,032.33 | 0.1204 | NO | 0.4105 | Small |
| Conversion Rate | 11.48% | 9.23% | 0.1390 | NO | -0.3893 | Small |
| **CTR** | **5.10%** | **10.24%** | **0.0002** | **YES ✓** | **1.0288** | **Large** |
| Cost/Purchase | $5.05 | $5.90 | 0.1963 | NO | 0.3413 | Small |

**Only CTR showed a statistically significant difference** — the Test campaign doubled click-through rate with a large effect size (d=1.03, p=0.0002). All other metrics including purchases, conversion rate, and cost per purchase showed no statistically significant difference at α=0.05.

---

## Business Recommendation Memo

```
Experiment Period : August 1–30, 2019
Control Group     : 29 days observed
Test Group        : 30 days observed

Total Spend:
  Control : $66,818.00
  Test    : $76,892.00  (+$10,074)

Total Purchases:
  Control : 15,161
  Test    : 15,637  (+476)

Cost Per Purchase:
  Control : $4.41
  Test    : $4.92  (+$0.51 per purchase)

RECOMMENDATION: NO GO — Do not scale Test campaign at this time.

Rationale:
  1. Control campaign delivers a lower cost per purchase ($4.41 vs $4.92)
  2. Purchase volume difference is statistically negligible (p=0.9761)
  3. Test campaign spent $10,074 more to generate only 476 additional 
     purchases — an incremental cost of $21.16 per additional purchase

However — the Test campaign's CTR advantage is statistically significant 
and large in magnitude (p=0.0002, d=1.03). The Test ad is dramatically 
more compelling to audiences who see it, but the post-click experience 
is not converting that interest into purchases at an equivalent rate.

Next Steps:
  1. Investigate landing page experience for Test campaign traffic
  2. Extend experiment to 90 days to increase statistical power
  3. A/B test landing page variants separately from ad creative
  4. Consider hybrid approach: Test ad creative with Control landing page
```

---

## Key Findings

- **CTR was the only statistically significant metric** — Test campaign doubled click-through rate (10.24% vs 5.10%, p=0.0002) with a large effect size, confirming the Test ad creative is significantly more engaging
- **The CTR advantage did not translate to purchase lift** — despite 2x more clicks per impression, Test generated virtually identical purchases (15,637 vs 15,161, p=0.9761, negligible effect)
- **Control campaign is more cost-efficient** — $4.41 vs $4.92 cost per purchase; Test spent $10,074 more over the experiment window for a negligible purchase gain
- **Conversion rate favored Control** — 11.48% vs 9.23%, suggesting Test campaign attracts higher-volume but lower-intent clicks, pointing to an audience targeting or landing page misalignment
- **The scatter plot confirmed weak spend-to-purchase correlation for Test** — Control showed a tighter cluster indicating more predictable ROI per dollar spent
- **Recommendation: NO GO on scaling** — but the Test ad creative warrants further investigation paired with landing page optimization before being ruled out entirely

---

## Visualizations

### Chart 1 — Conversion Funnel & Key Rate Comparison
![Chart 1](outputs/chart1_funnel.png)

### Chart 2 — Daily Trends & Spend Analysis
![Chart 2](outputs/chart2_trends.png)

---

## How to Reproduce

**1 — Install dependencies**
```bash
pip install pandas scipy matplotlib
```

**2 — Run the notebook**
```bash
jupyter notebook notebooks/ab_test_analysis.ipynb
```

**3 — Outputs**
- `chart1_funnel.png` — funnel and rate comparison
- `chart2_trends.png` — daily trend analysis
- `hypothesis_test_results.csv` — full statistical test results

---

## Limitations & Future Work
- **Small sample size:** 29–30 daily observations per group limits statistical power — a longer experiment window would increase confidence in non-significant results
- **No demographic segmentation:** Dataset lacks age/gender breakdowns — subgroup analysis could reveal whether Test outperforms Control for specific audience segments
- **Single experiment window:** One month in August may not represent year-round performance — seasonal effects cannot be controlled for
- **Multiple comparisons:** Testing five metrics simultaneously increases Type I error risk — a Bonferroni correction would set alpha at 0.01 per test

---

## Resume Bullet
*"Conducted a full A/B test analysis on a 30-day marketing campaign experiment, engineering 5 conversion funnel metrics, applying independent samples t-tests with Cohen's d effect size calculations, and delivering a structured go/no-go business recommendation memo identifying a statistically significant CTR advantage (p=0.0002, d=1.03) that failed to translate into purchase lift."*

---

## Author
**Quinton Banks** | [GitHub: QBanks002](https://github.com/QBanks002)  
MS Data Analytics | Business Management
