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
3. Open `project.ipynb` in Visual Studio Code or Jupyter Notebook.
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
