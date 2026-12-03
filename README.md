# A/B Test Analysis: Cookie Cats Gate Placement

**Stack:** Python, pandas, SciPy, statsmodels, seaborn
**Data:** Cookie Cats mobile game A/B test (90,189 players; gate at level 30 vs level 40)

## Result: keep the gate at level 30
| Metric | gate_30 | gate_40 | Change | Verdict |
|---|---|---|---|---|
| 1-day retention | 44.8% | 44.2% | -0.59 pp (p=0.074) | Not significant |
| 7-day retention | 19.0% | 18.2% | -0.82 pp (p=0.0016) | Significant |
| Median rounds | 17 | 16 | p=0.051 | Not significant |

- 7-day retention drop of 4.3% relative; 95% CI [-1.33, -0.31] pp; survives Bonferroni correction (adj. p=0.0031) and a bootstrap check
- Drop is concentrated in players with ~16-200 rounds
- Caveats: SRM flag (49.6/50.4 split, p=0.009), no revenue data, one outlier user removed

## Resume bullets (copy/paste)
- Analyzed an A/B test on 90,000+ mobile game players using Python (SciPy, statsmodels); showed that moving the progression gate from level 30 to 40 reduced 7-day retention by 0.82 pp (-4.3% relative, p=0.0016) and recommended against shipping.
- Validated experiment integrity with a sample ratio mismatch check, outlier handling, and power analysis; confirmed results with bootstrap CIs and Bonferroni correction.
- Segmented retention by engagement level to locate the drop among moderately engaged players, and wrote a decision-ready summary with caveats and next-step experiments.

## Run it
pip install pandas numpy scipy statsmodels seaborn matplotlib jupyter
Place cookie_cats.csv next to the notebook, then open AB_Test_Cookie_Cats.ipynb.
