# Impact Evaluation of an In-Kind Education Subsidy

### Reproducibility Package — Randomized Controlled Trial Analysis

**Author:** Alokita Jha

A complete analysis behind the policy brief *"Does Subsidizing Education Keep Girls and Boys in School?"* — an evaluation of a three-year (2010–2012) in-kind education subsidy, assigned via a pairwise-matched, school-level randomized controlled trial.

The policy brief is included at the repo root: [`Policy_Brief_Education_Subsidy_RCT.pdf`](Policy_Brief_Education_Subsidy_RCT.pdf). This README describes how the analysis is organised and how to reproduce it.

---

## 1. What this repository shows

The analysis answers three policy-relevant questions:

1. **Were treatment and control schools, and student cohorts, comparable at baseline?** Nine school-level characteristics tested individually plus a joint F-test of the full set.
2. **What were the effects of the subsidy on school dropout, marriage, and teen pregnancy after 3 and 5 years?** Intent-to-treat regressions on a 9,689-student, two-round panel.
3. **Did the effect on school dropout differ between girls and boys?** Treatment × Female interaction, separately by round and pooled with a triple interaction.

**Methodologically**, the analysis demonstrates:

- Pairwise-matched cluster-randomized trial design respected throughout (stratum fixed effects, standard errors clustered at the school level, school as unit of observation where appropriate).
- Linear probability model for policy-interpretable percentage-point effects.
- Joint F-test for baseline balance across all nine school characteristics.
- Attrition regression as a validity check on the ITT estimand.
- Pooled panel specification with Treatment × Year5 interaction to test whether effects widen over time.
- Multicollinearity diagnostics with corrected specification after an initial misspecification.
- Honest interpretation: careful distinction between statistically significant, marginally significant, and not statistically distinguishable findings.

---

## 2. Headline results

| Outcome | Year | Control rate | ITT effect (pp) | p-value |
|---|---|---|---|---|
| Dropout | 3 | 18.5% | −3.15 | < 0.001 |
| Dropout | 5 | 30.0% | −4.69 | < 0.001 |
| Married | 3 |  7.5% | −1.55 | 0.003 |
| Married | 5 | 16.3% | −1.84 | 0.033 |
| Pregnant | 3 | 15.9% | −3.36 | 0.001 |
| Pregnant | 5 | 32.7% | −4.80 | 0.003 |

All three outcomes show significant reductions at both rounds, with point estimates growing larger at year 5. The widening itself is marginally significant for dropout (p = 0.063) and not statistically confirmed for the other two.

---

## 3. Repository structure

```
rct-education-subsidy/
│
├── README.md                              <- this file
├── Policy_Brief_Education_Subsidy_RCT.pdf <- final report (14 pages)
├── requirements.txt                       <- Python dependencies
├── LICENSE                                <- MIT License
├── .gitignore
│
├── notebooks/
│   ├── 01_data_inspection_and_cleaning.ipynb   <- documents the cleaning rules
│   ├── 02_merge_and_build_panel.ipynb          <- builds the analysis panel
│   └── 03_analysis.ipynb                       <- balance, ITT, heterogeneity, figures
│
├── data/
│   └── cleaned/
│       ├── schools_clean.csv
│       ├── student_baseline_clean.csv
│       ├── student_followups_clean.csv
│       ├── school_visits_clean.csv
│       └── impact_analysis_panel.csv      <- final analysis dataset
│
└── output/
    ├── tables/
    │   ├── school_balance_table.csv
    │   ├── cohort_balance_table.csv
    │   ├── itt_main_results.csv
    │   ├── year_interaction_robustness.csv
    │   └── gender_heterogeneity_dropout.csv
    └── figures/
        ├── fig1_balance_plot.png
        ├── fig2_dropout_by_treatment.png
        ├── fig3_itt_coefficient_plot.png
        ├── fig4_year_interaction.png
        ├── fig5_gender_heterogeneity.png
        └── fig6_outcome_trajectories.png
```

---

## 4. Reproducing the analysis

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the notebooks

Notebooks 02 and 03 run end-to-end from the cleaned data included in `data/cleaned/`. Notebook 01 documents the cleaning rules and requires raw data that is not redistributed here — see note in Section 5.

From the repo root:

```bash
jupyter nbconvert --to notebook --execute notebooks/02_merge_and_build_panel.ipynb --output 02_merge_and_build_panel.ipynb
jupyter nbconvert --to notebook --execute notebooks/03_analysis.ipynb --output 03_analysis.ipynb
```

Or open each notebook interactively in Jupyter and run top-to-bottom. Notebook 03 regenerates all tables in `output/tables/` and all figures in `output/figures/`.

| Notebook | Requires | Produces |
|---|---|---|
| `01_data_inspection_and_cleaning.ipynb` | Raw CSVs in `data/` (not included) | Four `*_clean.csv` files in `data/cleaned/` |
| `02_merge_and_build_panel.ipynb` | `*_clean.csv` files in `data/cleaned/` | `data/cleaned/impact_analysis_panel.csv` |
| `03_analysis.ipynb` | `impact_analysis_panel.csv` and `schools_clean.csv` | All tables and figures in `output/` |

---

## 5. Data notes

**On raw data.** The raw CSVs this analysis started from were provided as training data for an assignment and are not redistributed in this repository. The **cleaned versions** (one per source file, plus the merged analysis panel) **are** included under `data/cleaned/`, so notebooks 02 and 03 run end-to-end without the raw files. Notebook 01 documents the cleaning rules applied: sentinel missing values (`-99`) recoded to `NaN`, 669 placeholder birth years (`9999`) recoded to `NaN`, and one ambiguous student identifier (`student_id = 1260005`, appearing twice in the baseline file with conflicting sex) excluded at the merge stage, reducing the cohort from 9,691 to 9,689.

**Final panel structure.** 9,689 students × 2 follow-up rounds (year 3 and year 5) = 19,378 student-round observations, with no duplicate student-year records and no missing treatment status. Because dropout, marriage, and pregnancy outcomes carry different levels of item non-response (pregnancy, for instance, is recorded for essentially one sex only), the number of valid observations varies by outcome and round; each table and regression reports its applicable *N* rather than assuming a single cohort-wide *N*.

---

## 6. Software

All analysis is in Python (tested on 3.11). Dependencies:

- `pandas` — data handling
- `numpy` — numerical arrays
- `statsmodels` — OLS with cluster-robust and HC1 standard errors, stratum FE, interactions, joint F-tests
- `matplotlib` — figures
- `jupyter` + `notebook` — to open and run the notebooks

See `requirements.txt` for the full list. No specialised geospatial, econometric, or ML libraries are needed.

---

## 7. AI tool usage disclosure

This analysis was developed with assistance from large-language-model (LLM) assistants, used interactively for planning the analysis workflow, debugging code errors, and reviewing regression output. All statistical results, code, and figures in this package were generated by running the analysis code directly; LLM assistants did not have access to the raw data files, and all reported figures were verified against the notebooks' actual printed/rendered outputs before being included in the policy brief.

---

## 8. Author

Alokita Jha  
[github.com/alokitajha5-sys](https://github.com/alokitajha5-sys) · [alokitajha5@gmail.com](mailto:alokitajha5@gmail.com) · [LinkedIn](https://www.linkedin.com/in/alokita-jha-2304bb19b/)
