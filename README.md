# treismans-glue

### Validation of a Gamified Selective Attention Task Against a Laboratory Standard
> **A Mixed-Design Behavioral Study**
> **Team 4rp3n4s** — Ananya Kasavajhala · Rohit Jeswanth · Vishak Kashyap K

> *Named after Anne Treisman's metaphor that attention acts as the "glue" binding individual features into perceived objects — the core theoretical foundation of this study.*

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Study Design](#study-design)
- [Key Findings](#key-findings)
- [Research Questions Summary](#research-questions-summary)
- [Methods & Statistical Pipeline](#methods--statistical-pipeline)
- [Results at a Glance](#results-at-a-glance)
- [Limitations](#limitations)
- [Future Directions](#future-directions)
- [Team Contributions](#team-contributions)
- [References](#references)

---

## Overview

Gamification is increasingly applied in cognitive assessments, but empirical validation against standard laboratory benchmarks remains limited. This study evaluates a newly developed **Selective Attention Game** by comparing its performance with a conventional **PsychoPy-based laboratory visual search task**.

A **2×2 mixed factorial design** was used:
- **Between-subjects factor:** Target Load (Single vs. Multiple)
- **Within-subjects factor:** Modality (Lab vs. Game)

**N = 37 participants** completed both modalities. Performance was measured using **Reaction Time (RT)** and **Accuracy**. Nine research questions were addressed using a comprehensive statistical battery including mixed ANOVA, t-tests, Pearson/Spearman correlations, ICC, linear and polynomial regression, repeated-measures ANOVA, IES analysis, MANOVA, chi-square tests, and reliability analysis.

---

## Repository Structure

```
BRSM-Project/
│
├── README.md                          # This file
│
├── notebooks/
│   ├── load_multiple_data.ipynb       # Full analysis pipeline (final version)
│   └── load_multiple_data_phase1.ipynb # Phase 1 analysis notebook
│
└── report/
    └── 4rp3n4s_report1.pdf            # Full written report with figures and tables
```

---

## Study Design

### Participants

| Group           | n  | PIDs   |
|-----------------|----|--------|
| Single Target   | 21 | 1–21   |
| Multiple Target | 16 | 22–37  |

All participants completed **both** modalities (Lab first, then Game).

### Tasks

| Task | Platform | Description |
|------|----------|-------------|
| **Lab Task** | PsychoPy3 | 15 trials per participant. Single-target: one target among distractors (feature search). Multi-target: five targets per trial (conjunction/high-load search). RT = latency of first click in ms. |
| **Game Task** | Adaptive video game | Single group: up to 15 levels. Multi group: up to 10 levels. Per-level RT (ms) and success rate (%) logged automatically. |

### Cognitive Framework

The study is grounded in **Feature Integration Theory** (Treisman & Gelade, 1980):

| Condition      | Search Type                     | Expected Performance           |
|----------------|---------------------------------|-------------------------------|
| Single Target  | Feature Search (1 target/trial) | Fast, near-ceiling accuracy   |
| Multiple Target| Conjunction/High-Load Search (5 targets/trial) | Slower, more error-prone |

---

## Key Findings

1. **No concurrent validity for RT (RQ1):** Lab and game RTs showed no meaningful correlation in either group (r < 0.30, all p > .07). Bland-Altman analysis revealed systematic bias — game RT was ~1400 ms higher for the Single condition, with wide limits of agreement.

2. **Strong factorial effects (RQ2 & RQ3):** Target Load, Modality, and their interaction significantly affected both RT (η²p = 0.55) and Accuracy (η²p = 0.49) — effects remained stable after Winsorization.

3. **Difficulty gradient only for Single-Target (RQ4):** Game level was a significant predictor of RT in the Single condition (β = +261 ms/level, quadratic fit preferred, p < .001) but not in the Multi condition (β = −25 ms, ns).

4. **Non-counterbalanced order (RQ5):** Lab was always administered first, confounding modality effects with practice order. A parity-proxy sensitivity check found no significant order differences, but formal between-order comparison was not possible.

5. **Efficiency reversal across modalities (RQ6):** Multi-Lab IES (M = 5890 ms) was far higher than Single-Lab IES (M = 2004 ms). This ordering reversed in the game modality, mirroring the disordinal interaction from RQ2/3.

6. **Partial multivariate validity (RQ7):** Game RT significantly predicted Lab Accuracy (R² = 0.335, p < .001) but not Lab RT (R² = 0.013, ns).

7. **Marginal slope effect (RQ8):** The game RT slope approached significance for Lab RT in the Single group (p = .082) but was not significant in the Multi group (p = .467).

8. **False-alarm-only errors (RQ9):** In Multi-Target Lab trials, 59.2% were false alarms and 0% were misses (χ²(1) = 142.00, p < .001), indicating a liberal response criterion.

---

## Research Questions Summary

| RQ | Question | Key Result |
|----|----------|------------|
| **RQ1** | Is there concurrent validity between Game RT and Lab RT? | No — correlations non-significant in both groups |
| **RQ2** | Does Target Load affect performance? | Yes — large effects for both RT and Accuracy |
| **RQ3** | Does Modality affect performance? | Yes — disordinal interaction with Target Load |
| **RQ4** | Does performance change across game levels? | Yes for Single (quadratic), not for Multi |
| **RQ5** | Are there order/practice effects? | Cannot be tested (non-counterbalanced design) |
| **RQ6** | Do groups differ in overall efficiency (IES)? | Yes — efficiency reversal across modalities |
| **RQ7** | Do game metrics jointly predict lab metrics? | Partially — Game RT predicts Lab Accuracy |
| **RQ8** | Does game RT slope predict Lab RT? | Marginal for Single group only |
| **RQ9** | What types of errors dominate Multi-Target Lab? | Exclusively false alarms (0% misses) |

---

## Methods & Statistical Pipeline

All analyses were performed in **Python 3** using `pingouin`, `scipy`, `statsmodels`, and `matplotlib`/`seaborn`.

### Derived Measures

| Measure | Formula | Purpose |
|---------|---------|---------|
| **RT (ms)** | Mean response latency per participant per modality | Speed |
| **Accuracy (%)** | Mean percent correct per participant per modality | Correctness |
| **IES** | RT / (Accuracy / 100) | Inverse Efficiency Score — combined speed-accuracy |
| **Slope** | OLS regression of RT on game level (ms/level) | Rate of RT increase across difficulty |

### Analysis Steps

1. **Descriptive statistics** — means, SDs, distribution visualizations
2. **Normality & homogeneity** — Shapiro-Wilk per cell, Levene's test between groups; Spearman ρ reported alongside Pearson r
3. **RQ1** — Pearson r, Spearman ρ, ICC(2,1) absolute agreement, Bland-Altman plots
4. **RQ2 & RQ3** — Mixed 2×2 ANOVA (Greenhouse-Geisser correction), Games-Howell post-hoc, Bonferroni-corrected paired/independent t-tests
5. **RQ4** — OLS regression of RT on level per group, quadratic vs. linear AIC comparison, repeated-measures ANOVA with Greenhouse-Geisser correction
6. **RQ5** — Order effect check under Lab-first and parity-proxy assumptions
7. **RQ6** — Independent t-tests on IES values, within-cell RT-Accuracy correlations
8. **RQ7** — MANOVA with game metrics as predictors and lab metrics as outcomes, followed by OLS regressions
9. **RQ8** — OLS regression of Lab RT on per-participant game RT slope
10. **RQ9** — Pooled chi-square test comparing false-alarm vs. miss frequencies
11. **Robustness check** — Winsorization at 5th/95th percentiles, re-run of mixed ANOVA
12. **95% CIs** — computed via `pg.ttest()` for all main comparisons; effect sizes as η²p (ANOVA), Cohen's d (t-tests), Pearson r (correlations)

---

## Results at a Glance

### Descriptive Statistics by Design Cell (M ± SD)

| Group    | Modality | RT (ms) | RT SD | Accuracy (%) | Accuracy SD |
|----------|----------|---------|-------|--------------|-------------|
| Single   | Lab      | 1565.4  | 236.5 | 82.54        | 19.72       |
| Single   | Game     | 2957.6  | 520.8 | 95.79        | 5.56        |
| Multiple | Lab      | 1605.0  | 273.6 | 40.83        | 21.06       |
| Multiple | Game     | 1856.5  | 507.3 | 96.37        | 2.53        |

### Mixed 2×2 ANOVA Results

| Source             | DV       | F(1,35) | p       | η²p  | Interpretation |
|--------------------|----------|---------|---------|------|----------------|
| Target Load (group)| RT       | 26.79   | <.001   | 0.43 | Large          |
| Modality           | RT       | 108.01  | <.001   | 0.76 | Very large     |
| Load × Modality    | RT       | 42.69   | <.001   | 0.55 | Very large     |
| Target Load (group)| Accuracy | 39.96   | <.001   | 0.53 | Very large     |
| Modality           | Accuracy | 76.46   | <.001   | 0.69 | Very large     |
| Load × Modality    | Accuracy | 33.75   | <.001   | 0.49 | Very large     |

---

## Limitations

- **Small sample size** (N = 37) limits statistical power for validity coefficients
- **Non-counterbalanced session order** — Lab always administered first, confounding modality effects with practice
- **Multi-Target Lab accuracy operationalisation** via `fb.stopped`, populated on only 59.2% of trials, may introduce misclassification
- **No false-alarm penalty** in Multi-Target Lab condition, resulting in a heavily biased response criterion
- **Poor reliability of Game RT** — Cronbach's alpha < 0.48 for both groups, limiting individual-difference analyses

---

## Future Directions

1. **Log session order** to enable proper counterbalancing analysis
2. **Increase sample size** to at least n = 30 per group for 80% power at r = 0.40
3. **Redesign Multi-Target game levels** to introduce a reliable difficulty progression and reduce false-alarm rates
4. **Add explicit false-alarm penalty** to the Multi-Target Lab task, or compute SDT indices (d′, β) for bias-free accuracy
5. **Compute Bayes Factors** (e.g., BF₁₀ via `pingouin`) to quantify evidence for null results in RQ1 and RQ5
6. **Add eye-tracking** to confirm visual search behaviour vs. pattern memorisation during the game task

---

## Team Contributions

| Member | Contributions |
|--------|--------------|
| **Ananya Kasavajhala** | Descriptive analysis, theory and interpretation of performance patterns, report integration |
| **Rohit Jeswanth** | Data preprocessing, feature extraction, inferential statistical analysis (correlation, ANOVA, t-tests), code and repository integration |
| **Vishak Kashyap K** | Level-wise analysis, reliability analysis, supporting visualisations, verification of statistical outputs |

---

## References

1. Aneni, K., Gomati de la Vega, I., Jiao, M.C.F., et al. (2023). Evaluating the validity of game-based assessments measuring cognitive function: A systematic review and meta-analysis. *Progress in Brain Research*. https://doi.org/10.1016/bs.pbr.2023.02.002

2. Cook, R.D. (1977). Detection of influential observation in linear regression. *Technometrics, 19*(1), 15–18. https://doi.org/10.2307/1268249

3. Lumsden, J., Edwards, E.A., Lawrence, N.S., Coyle, D. and Munafò, M.R. (2016). Gamification of cognitive assessment and cognitive training: A systematic review of applications and efficacy. *JMIR Serious Games, 4*(2), e11. https://doi.org/10.2196/games.5888

4. Posner, M.I. (1980). Orienting of attention. *Quarterly Journal of Experimental Psychology, 32*(1), 3–25. https://psycnet.apa.org/doi/10.1080/00335558008248231

5. Rouder, J.N., Speckman, P.L., Sun, D., Morey, R.D. and Iverson, G. (2009). Bayesian t-tests for accepting and rejecting the null hypothesis. *Psychonomic Bulletin & Review, 16*(2), 225–237. https://doi.org/10.3758/PBR.16.2.225

6. Townsend, J.T. and Ashby, F.G. (1983). *Stochastic information processing systems*. Cambridge University Press.

7. Treisman, A.M. and Gelade, G. (1980). A feature-integration theory of attention. *Cognitive Psychology, 12*(1), 97–136. https://doi.org/10.1016/0010-0285(80)90005-5

8. Wiley, K., Robinson, R.L. and Mandryk, R.L. (2021). The making and evaluation of digital games used for the assessment of attention: A systematic review. *JMIR Serious Games, 9*(3), e26449. https://doi.org/10.2196/26449

9. Wolfe, J.M. (1994). Guided Search 2.0: A revised model of visual search. *Psychonomic Bulletin & Review, 1*(2), 202–238. https://doi.org/10.3758/bf03207471

---

> *Analysis code available in the `notebooks/` directory. Full written report available in `report/`.*
