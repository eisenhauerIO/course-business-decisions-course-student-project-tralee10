[![Run Notebook](https://github.com/eisenhauerIO/projects-businss-decisions/actions/workflows/run-notebook.yml/badge.svg)](https://github.com/eisenhauerIO/projects-businss-decisions/actions/workflows/run-notebook.yml)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)


# Replication Project: Incentives and Services for College Achievement

Travis Lee · ECON 481 Final Project · University of Washington

This project replicates selected results from:

**Angrist, Joshua D., Daniel Lang, and Philip Oreopoulos (2009).** "[Incentives and Services for College Achievement: Evidence from a Randomized Trial](https://economics.mit.edu/sites/default/files/publications/AEJ508.pdf)." *American Economic Journal: Applied Economics*, 1(1), 136–163.

The paper examines whether financial incentives and academic support services can improve college students' academic performance. Using a randomized controlled trial involving first-year university students, the authors evaluate the effects of different programs on academic outcomes.

## Background

The study evaluates three programs designed to improve academic achievement:

- **Student Support Program (SSP):** Provides students with academic support services.
- **Student Financial Incentives (SFP):** Offers financial incentives for achieving specified academic goals.
- **Student Support and Financial Incentives Program (SFSP):** Combines academic support services with financial incentives.

Students were randomly assigned to different treatment groups or a control group. This experimental design allows the authors to estimate the causal effects of being offered each program.

## Data

The replication uses the publicly available dataset, `STAR_public_use.dta`, provided with the original replication package.

The dataset contains information on 1,656 students, including:

- Treatment group assignment
- Student demographic characteristics
- High school academic performance
- Participation in program services
- First- and second-year GPA
- Academic probation and good standing
- Credits earned

The original Stata replication files are also included for reference.

## Methodology

The project replicates selected tables and figures from the original paper using Python.

The primary empirical approach is Ordinary Least Squares (OLS) regression.

The analysis focuses on the **Intent-to-Treat (ITT) effect**, which measures the effect of being assigned or offered a program, regardless of whether a student actually participated.

Robust standard errors are used to account for potential heteroskedasticity.

The replication includes:

1. Descriptive statistics of the experimental sample.
2. Replication of selected regression results from the original paper.
3. Analysis of academic outcomes, including GPA and other measures of academic performance.
4. Visualization of GPA distributions across treatment groups.
5. An extension examining whether the effects of the combined support and financial incentives program differ across student characteristics.

## Project Structure

```text
.
├── README.md
├── project.ipynb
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

## Tools and Technologies

- **Python:** Main programming language
- **Pandas:** Data cleaning and manipulation
- **NumPy:** Numerical computations
- **Statsmodels:** OLS regression analysis
- **Matplotlib and Seaborn:** Data visualization
- **SciPy:** Statistical analysis
- **Jupyter Notebook:** Reproducible analysis environment

## How to Run

1. Clone or download this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `project.ipynb` in Jupyter Notebook or Visual Studio Code.
4. Run the notebook cells in order.

Make sure the dataset is located in the `data/` directory before running the notebook.

## References

Angrist, J. D., Lang, D., & Oreopoulos, P. (2009). Incentives and services for college achievement: Evidence from a randomized trial. *American Economic Journal: Applied Economics, 1*(1), 136–163.

https://doi.org/10.1257/app.1.1.136

**Replication Materials and Data Source:**

MIT Economics. Joshua Angrist Data Archive.  
https://economics.mit.edu/people/faculty/josh-angrist/angrist-data-archive

