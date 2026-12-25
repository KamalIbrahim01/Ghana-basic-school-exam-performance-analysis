# Basic-Class Mock Examination Performance Analysis

An educational data analysis project examining three mock examinations for a cohort of 20 students. The project uses anonymised/pseudonymous student records to describe class averages, subject strengths and needs, individual progress, score correlations and paired changes. Its purpose is to inform practical academic support—not to evaluate intervention causality.

## Educational problem

School leaders need a clear picture of whether performance is changing, which subject areas need foundational recovery, and which students may need different forms of follow-up. This analysis compares three assessment occasions while recognising that the examinations may differ in content, difficulty and recency.

## Objectives

- Compare class performance and the proportion at or above a 50% **analytical reference benchmark**.
- Identify subject-level patterns, especially in Mathematics and Integrated Science.
- Describe matched student trajectories across all three mocks.
- Examine correlations between examination totals without implying causation.
- Test the Mock 1–Mock 3 paired difference and report effect size and confidence interval.
- Translate the findings into a low-resource, four-month academic recovery plan.

## Dataset

The source workbook contains three examination worksheets, with 20 student records per mock and ten subject marks per student. Each subject mark is out of 100; the total is out of 1,000. The original workbook is retained locally in `data/raw/` and is ignored by Git because it contains direct identifiers. The cleaning notebook replaces names with consistent surrogate IDs for analysis, but student-level processed marks are also kept local and ignored. No identity lookup key is exported.

## Tools and methods

Python, Jupyter, pandas, NumPy, Matplotlib, seaborn, SciPy and openpyxl. Methods include structural and data-quality checks, descriptive statistics, subject comparisons, matched progress summaries, Pearson correlations, paired-samples t-tests, Shapiro–Wilk assessment of paired-difference normality, Cohen's $d_z$, and a 95% confidence interval. See the [full examination performance report](reports/examination_performance_report.md) for definitions, caveats, results and recommendations.

## Key findings

- Class averages were 47.37%, 47.05% and 51.85% across Mock 1, Mock 2 and Mock 3.
- Students at or above the 50% analytical reference numbered 7, 7 and 11. The reference is **not** presented as the school's official pass mark.
- Eighteen of 20 students improved overall from Mock 1 to Mock 3; 11 improved at both transitions, 7 fluctuated, and 2 declined at both transitions.
- Mathematics and Integrated Science improved, but their Mock 3 averages remained 30.25 and 37.70 out of 100.
- The Mock 1–Mock 3 paired test found a difference, $t(19)=5.2295$, $p=0.000048$, with $d_z=1.169$ and a 95% confidence interval of 26.88–62.77 total-score points. These are points out of 1,000, not percentage points; the mean change is approximately 4.48 percentage points.

## Main recommendation

Prioritise foundational learning recovery over new technology purchases. Over the four months remaining before the national examination, distribute remedial support across five days per week, strengthen Mathematics and Integrated Science foundations, organise accessible notes and revision packs, use practical/contextualised teaching with low-tech backups, and review progress monthly.

## Project structure

```text
.
├── data/
│   ├── raw/                         # private, Git-ignored source workbook
│   └── processed/                   # private, Git-ignored student-level workbook
├── notebooks/
│   ├── Data_cleaning.ipynb           # existing cleaning and validation workflow
│   └── Exploratory_Data_Analysis.ipynb
├── visualisations/
│   ├── overall_performance/
│   ├── subject_analysis/
│   ├── student_progress/
│   ├── correlation_analysis/
│   └── statistical_tests/
├── reports/
│   └── examination_performance_report.md
├── .gitignore
└── requirements.txt
```

The two existing notebooks are retained rather than duplicated or renamed. Their workflow order is described below.

## Run the analysis

1. Use an authorised local copy of the source workbook and place it at `data/raw/DRS FORM 3.xlsx`. Do not commit this file.
2. Use Python 3.10 or later. Create and activate a virtual environment, then install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows PowerShell: .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   jupyter lab
   ```

3. Run `notebooks/Data_cleaning.ipynb` from top to bottom. It writes the locally ignored processed workbook under `data/processed/`.
4. Run `notebooks/Exploratory_Data_Analysis.ipynb` from top to bottom. The last export cell writes the report-ready figures into `visualisations/`.

The EDA notebook locates the project root from the current directory, so it can be launched from the project root or the `notebooks/` directory. Do not run only later cells in a fresh kernel; earlier cells construct the variables they depend on.

## Privacy and anonymisation

The raw workbook contains direct identifiers and is excluded from version control. Processed records use consistent surrogate IDs, but pseudonymisation does not eliminate re-identification risk—particularly for a small cohort—so the processed student-level workbook is also excluded. Do not publish a name-to-ID key, student-level result tables, or identifiable source files. The report and exported cohort-level figures are intended for sharing only after the school has approved release.
