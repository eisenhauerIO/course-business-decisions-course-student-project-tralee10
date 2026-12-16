# Replication and Further Analysis of Angrist, Lang, and Oreopoulos (2009)

Travis Lee | Econ 481 Final Project | University of Washington

This project replicates selected findings from:

**Angrist, Joshua D., Daniel Lang, and Philip Oreopoulos (2009).** “[Incentives and Services for College Achievement: Evidence from a Randomized Trial](https://www.aeaweb.org/articles?id=10.1257/app.1.1.136).” *American Economic Journal: Applied Economics*, 1(1), 136–163.

The paper evaluates whether academic support services and financial incentives improve college students' academic performance using the Student Achievement and Retention (STAR) randomized field experiment.

## Research objectives

The notebook has three objectives:

1. **Replication:** Reproduce selected results from the paper, focusing on Tables 5 and 6 and the first-year GPA distributions in Figure 1.
2. **Robustness and further analysis:** Examine whether the main combined-program (SFSP) estimates change under alternative control specifications, robust standard-error estimators, and analysis samples. It also formally tests whether SFSP effects differ between women and men.
3. **Extension:** Investigate whether the SFSP effect on women's GPA varies across high-school GPA groups.

## Study background

The STAR experiment randomly assigned entering students to one of four groups:

- **Control:** No additional STAR intervention.
- **Student Support Program (SSP):** Academic support services, including peer advising and facilitated study groups.
- **Student Fellowship Program (SFP):** Financial incentives tied to academic performance.
- **Combined program (SFSP):** Both academic support services and financial incentives.

The primary estimates are **intention-to-treat (ITT) effects**: the effect of being offered a program, whether or not a student participated in its services or received an incentive. Because program assignment was randomized, comparisons by assigned group provide the basis for causal estimates.

## Data

The analysis uses the publicly available `STAR_public_use.dta` dataset from the authors' replication materials. The full dataset contains **1,656 students and 48 variables**. The authors' main analysis excludes 85 students identified as no-shows, leaving 1,571 students before outcome-specific missing-value restrictions. The number of observations therefore varies across regression outcomes.

The dataset includes treatment assignment, student characteristics, high-school academic performance, program participation, first- and second-year GPA, academic probation, good standing, and credits earned.

## Methods and analysis

The main empirical approach is ordinary least squares (OLS) regression with heteroskedasticity-robust standard errors. The primary replication specifications include the baseline controls used in the original paper. The notebook independently implements the analyses in Python; it does not execute the original Stata programs.

The notebook includes:

### Replication

- Descriptive statistics and randomized-group counts.
- A baseline-balance visualization using standardized mean differences.
- Replication of selected regression results from **Table 5** (first-year outcomes) and **Table 6** (first- and second-year outcomes).
- Comparisons of selected Python estimates with the corresponding published estimates.
- A replication diagnostic showing that the selected Table 6 SFSP coefficients, robust standard errors, and sample sizes match the published values to three decimal places.
- A Python recreation of the first-year GPA distribution analysis from **Figure 1**.

The notebook reports its own calculated results and compares them numerically with the paper. It does not rely on pasted screenshots of the original tables. The replication is selective rather than a reproduction of every table and figure in the article.

### Additional visualizations

- Number of students assigned to each randomized group.
- Baseline characteristics across assignment groups.
- Average GPA by assignment group, year, and gender.
- Academic probation rates by assignment group and year.
- SFSP regression estimates for GPA and probation outcomes, by gender and year.

### Robustness and further analysis

- Adjusted versus unadjusted specifications.
- HC1 versus HC3 heteroskedasticity-robust standard errors.
- Sensitivity to including students classified as no-shows.
- A pooled interaction model that directly tests whether the SFSP effect differs by gender.

### Extension: Effects by high-school GPA group

The extension estimates women's SFSP effects on first- and second-year GPA across the three high-school GPA groups and uses joint Wald tests to assess whether the effects differ across groups. The notebook treats this as exploratory subgroup analysis and interprets the joint tests rather than relying only on individual subgroup p-values.

## Main findings

- The Python implementation reproduces the selected published Table 6 SFSP estimates, robust standard errors, and sample sizes to three decimal places.
- The estimated SFSP effects for women are positive for GPA and negative for academic probation in both academic years.
- The formal gender interaction test finds a statistically significant women–men difference for **second-year GPA**, but not for first-year GPA or the probation outcomes.
- The main positive GPA pattern for women is broadly similar across the alternative specifications examined, although some probation results are close to conventional significance thresholds.
- The extension does not find statistically significant joint evidence that women's SFSP GPA effects differ across high-school GPA groups.

These findings concern the combined program offer. Because SFSP includes both academic support and financial incentives, this analysis cannot separately identify the contribution of each component. The notebook also discusses limitations involving subgroup precision, missing outcomes, generalizability, and interpretation of possible mechanisms.

## Project structure

The repository should be organized as follows:

```text
.
├── README.md
├── angrist_lang_oreopoulos_complete_project.ipynb
├── requirements.txt
├── data/
│   └── STAR_public_use.dta
└── files/
    ├── readme.txt
    ├── STAR_Figures.do
    ├── STAR_Table1.do
    ├── STAR_Table2.do
    ├── STAR_Table3.do
    ├── STAR_Table5.do
    ├── STAR_Table6.do
    ├── STAR_Table7.do
    └── STAR_Table8.do
```

The original Stata files are retained for documentation and comparison. They are not needed to run the Python notebook.

## Tools and technologies

- **Python** — primary programming language
- **Pandas** and **NumPy** — data manipulation and numerical operations
- **Statsmodels** — OLS regression and robust inference
- **SciPy** — statistical tests
- **Matplotlib** and **Seaborn** — visualizations
- **Jupyter Notebook** — reproducible analysis environment

## How to run

Run the notebook from the repository's root directory so that its relative data path resolves correctly.

1. Clone or download the repository.
2. Make sure `STAR_public_use.dta` is located at `data/STAR_public_use.dta`.
3. Open `angrist_lang_oreopoulos_complete_project.ipynb` in Visual Studio Code or Jupyter Notebook.
4. Select the Python environment you intend to use.
5. Install the required packages:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn statsmodels scipy
   ```

6. Run the notebook cells in order.

The notebook uses the dataset to generate its tables, statistical results, and figures. The saved notebook also contains outputs from the existing analysis, but running all cells from top to bottom is recommended to verify the results in your own environment.

## References and data source

Angrist, Joshua D., Daniel Lang, and Philip Oreopoulos. 2009. “[Incentives and Services for College Achievement: Evidence from a Randomized Trial](https://www.aeaweb.org/articles?id=10.1257/app.1.1.136).” *American Economic Journal: Applied Economics* 1(1): 136–163.

**Data and original replication materials:**  
MIT Economics, [Joshua Angrist Data Archive](https://economics.mit.edu/people/faculty/josh-angrist/angrist-data-archive).
