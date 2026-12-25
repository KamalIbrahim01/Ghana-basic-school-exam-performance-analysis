# Basic-Class Mock Examination Performance Report

**Scope:** 20 students across Mock 1, Mock 2 and Mock 3  
**Purpose:** Describe performance patterns and inform the remaining four months of academic preparation  
**Privacy:** Student-level source and processed workbooks are excluded from the public project

## A. Executive Summary

This report analyses three mock examinations taken by 20 students. Class average performance was 47.37% in Mock 1, 47.05% in Mock 2 and 51.85% in Mock 3. The number of students scoring at or above the 50% analytical reference benchmark was 7, 7 and 11, respectively. The reference is used for comparison only; it is not asserted to be the school's official pass mark.

Eighteen students scored higher in Mock 3 than Mock 1. Eleven improved at both transitions, seven fluctuated and two declined at both transitions. Mathematics and Integrated Science improved between the first and third examinations but remained the most urgent learning areas by Mock 3, averaging 30.25 and 37.70 out of 100. A paired-samples test found a statistically significant difference between Mock 1 and Mock 3; the mean increase of 44.83 total-score points out of 1,000 is approximately 4.48 percentage points, not 44.83 percentage points.

The immediate school priority should be foundational learning recovery, especially in Mathematics and Integrated Science. The report recommends a four-month plan that extends remedial support across five days each week, strengthens basic skills, improves access to organised revision materials, uses sustainable practical instruction, and reviews progress monthly. The observed association does not establish that the teaching changes caused the score increase.

## B. Background and Objectives

Mock examinations provide periodic evidence of students' readiness and can help staff identify learning needs before the national examination. This analysis follows the same 20 students across three mock examinations and considers both overall results and subject-specific patterns. The examinations are treated as assessment occasions, not as interchangeable test forms.

The analysis addresses these questions:

1. How did the class averages and share at or above a 50% analytical reference change?
2. Which subjects showed stronger or weaker average results, and did Mathematics and Integrated Science improve?
3. How many students improved overall, and what were their trajectories across consecutive mocks?
4. How strongly were students' total scores associated across examinations?
5. Was the average paired difference between Mock 1 and Mock 3 distinguishable from zero, and how large and precise was the estimated difference?
6. What practical academic support is appropriate during the remaining four months?

## C. Data and Methodology

### Data

The source consists of three examination worksheets with 20 student records per examination and ten subject scores per student. Each subject mark is on a 0–100 scale; the total is the sum of ten marks, out of 1,000. A reported average score is on a 0–100 scale. The project retains the original source workbook locally for authorised cleaning, but that workbook contains direct identifiers and is not included in the published project. The cleaning workflow assigns consistent surrogate IDs across examination sheets and removes direct name fields; no identity key is exported. Student-level processed marks are also kept out of the public release because small-cohort results can still be re-identifiable.

### Preparation and analytical methods

The cleaning notebook standardises subject headings and removes unnecessary, unnamed and grade columns. It includes checks for missing values, duplicate records, negative marks, score ranges, and consistency of recorded totals, core totals and averages. The EDA notebook verifies examination structure, summarises distributions and uses the interquartile range (IQR) to flag potential outliers for review rather than automatically deleting them.

The analysis uses:

- **Descriptive statistics:** means, medians, standard deviations, minima and maxima for each examination and subject.
- **Subject comparisons:** mean subject marks across examinations and paired Mock 1-to-Mock 3 changes for the matched cohort.
- **Progress analysis:** matched total scores, net change, consecutive change and trajectory category for each student. Public figures omit student labels.
- **Benchmark analysis:** counts at or above 50% using average score. This is an analytical reference, not a confirmed official pass mark.
- **Correlation:** Pearson correlation coefficients between matched total scores across examinations. These describe linear association, not causation.
- **Inference:** two-sided paired-samples t-tests on within-student differences, with Shapiro–Wilk assessment of the primary difference distribution, Cohen's $d_z$, and a t-based 95% confidence interval.

For the primary comparison, each difference is defined as $d_i = \text{Mock 3}_i - \text{Mock 1}_i$. Thus a positive mean difference represents a higher Mock 3 total. The paired t-test assumes matched observations, independence of students' differences, and an approximately normal difference distribution without influential extreme outliers. With 20 students, assumption checks have limited power and results should be interpreted with the cohort context in mind.

## D. Overall Performance Analysis

| Examination | Class average | Students at or above 50% | Students below 50% |
|---|---:|---:|---:|
| Mock 1 | 47.37% | 7 of 20 (35%) | 13 of 20 (65%) |
| Mock 2 | 47.05% | 7 of 20 (35%) | 13 of 20 (65%) |
| Mock 3 | 51.85% | 11 of 20 (55%) | 9 of 20 (45%) |

The average dipped by 0.32 percentage points from Mock 1 to Mock 2, then rose by 4.80 percentage points from Mock 2 to Mock 3. From Mock 1 to Mock 3, the net increase was approximately 4.48 percentage points. The shift above the 50% reference in Mock 3 is encouraging, but 9 students remained below it. The benchmark is a descriptive reference and should not be represented as an official pass standard without school confirmation.

![Class average comparison across mock examinations](../visualisations/overall_performance/class_average_comparison.png)

![Number of students at or above the 50% reference benchmark](../visualisations/overall_performance/benchmark_attainment.png)

## E. Subject-Level Analysis

The table gives the actual subject means from the EDA notebook. Scores are mean marks out of 100 for each examination; values are not estimates.

| Subject | Mock 1 | Mock 2 | Mock 3 | Change, Mock 1 to Mock 3 |
|---|---:|---:|---:|---:|
| English | 54.30 | 52.34 | 57.62 | +3.32 |
| Mathematics | 26.00 | 25.65 | 30.25 | +4.25 |
| Social Studies | 46.78 | 64.18 | 57.25 | +10.48 |
| Integrated Science | 29.35 | 31.20 | 37.70 | +8.35 |
| RME | 58.45 | 64.35 | 60.45 | +2.00 |
| Career Tech | 60.25 | 54.65 | 66.03 | +5.78 |
| Computing | 45.50 | 36.55 | 47.20 | +1.70 |
| Creative Arts | 53.60 | 51.50 | 56.65 | +3.05 |
| Akuapem Twi | 56.80 | 53.32 | 60.85 | +4.05 |
| French | 42.65 | 36.80 | 44.50 | +1.85 |

All ten subject averages were higher in Mock 3 than Mock 1, but the gains were uneven. Social Studies had the largest mean increase (+10.48), followed by Integrated Science (+8.35). Mathematics rose by 4.25 points, yet its Mock 3 mean was only 30.25. Integrated Science reached 37.70. These two subjects remained below 50 in all three examinations and should be treated as foundational recovery priorities, not as problems solved by the observed gains.

The change column is calculated from unrounded paired subject scores, so a displayed change may differ by 0.01 from subtracting the rounded means shown in the table.

![Mean subject scores across the three mock examinations](../visualisations/subject_analysis/subject_average_comparison.png)

## F. Individual Student Progress

All 20 students had matched results across the three examinations. Eighteen had a higher Mock 3 total than Mock 1, while two had a lower total. Across consecutive assessments:

| Trajectory | Students |
|---|---:|
| Consistent improvement at both transitions | 11 |
| Fluctuating performance | 7 |
| Consistent decline at both transitions | 2 |

The trajectory categories add to 20; there were no unchanged overall scores in the notebook's classification. Net improvement does not imply a smooth path: a student can improve from Mock 1 to Mock 3 after a decline in Mock 2. Monthly checks should therefore look at each student's topic-level strengths and gaps, not just class averages. Consistent improvers may need enrichment and continued practice; students with fluctuating results need diagnosis of specific content or assessment barriers; sustained declines merit early one-to-one review and coordinated support.

![Anonymous individual total-score trajectories across examinations](../visualisations/student_progress/individual_student_trajectories.png)

## G. Correlation Analysis

| Examination pair | Pearson $r$ |
|---|---:|
| Mock 1 and Mock 2 | 0.961 |
| Mock 1 and Mock 3 | 0.932 |
| Mock 2 and Mock 3 | 0.943 |

The correlations are strongly positive. Students with relatively higher scores in one mock tended also to have relatively higher scores in the other mocks. This describes consistency in relative performance; it does not mean individual scores were unchanged, and it does not show that one examination result caused another. With a cohort of 20, the coefficients are descriptive and may be influenced by individual observations.

![Pearson correlations between mock examination total scores](../visualisations/correlation_analysis/examination_correlation_heatmap.png)

## H. Statistical Analysis

### Mock 1 versus Mock 3

| Measure | Result |
|---|---:|
| Matched students | 20 |
| Mean paired change, Mock 3 minus Mock 1 | +44.83 total-score points out of 1,000 |
| Percentage-point equivalent | Approximately +4.48 points on the 0–100 average scale |
| Paired-samples test | $t(19)=5.2295$ |
| Two-sided $p$-value | 0.000048 |
| Cohen's $d_z$ | 1.169 |
| 95% CI for mean difference | 26.88 to 62.77 total-score points |
| Shapiro–Wilk test for paired differences | $p=0.1757$ |

The test provides evidence of a non-zero mean paired difference between these two assessment occasions. The estimated mean change was 44.83 points on the total-score scale out of 1,000, equivalent to about 4.48 percentage points because each total combines ten marks out of 100. The confidence interval corresponds to approximately 2.69 to 6.28 percentage points. It does **not** mean a 44.83 percentage-point change. Cohen's $d_z=1.169$ is large under common descriptive conventions, though effect-size labels do not establish educational importance on their own.

Shapiro–Wilk $p=0.1757$ did not detect a departure from normality of the paired differences. This is not proof of normality, particularly with a small sample. The test also relies on reasonable independence across students and absence of highly influential difference outliers.

![Q–Q diagnostic plot for Mock 3 minus Mock 1 paired differences](../visualisations/statistical_tests/mock1_mock3_difference_qq.png)

![Mock 1 to Mock 3 mean paired difference and 95% confidence interval](../visualisations/statistical_tests/mock1_mock3_mean_difference_ci.png)

### Consecutive comparisons and multiplicity

The Mock 1–Mock 2 mean change was −3.14 total-score points (about −0.31 percentage points), with $p=0.5788$ and $d_z=-0.1263$. It was not statistically significant. The Mock 2–Mock 3 mean change was +47.965 points (about +4.80 percentage points), with $p<0.001$ and $d_z=1.3842$. Because two consecutive comparisons were examined, the notebook applies a Bonferroni threshold of $0.05/2=0.025$; the Mock 2–Mock 3 comparison remains significant at that threshold.

These comparisons locate the observed increase mainly in the period between Mock 2 and Mock 3 in this dataset. They do not identify its cause, and the examinations may differ in content and difficulty.

## I. Interpretation in the Teaching Context

### Quantitative findings

The test results show higher average scores by Mock 3 and a statistically significant paired Mock 1–Mock 3 difference. Mathematics and Integrated Science remained comparatively low despite improvement. These are measurements from examination scores; they do not measure students' attitudes, teaching quality, resource use or intervention exposure.

### Informal classroom observations

Teachers reported that students entered the term with foundational learning gaps, particularly in Mathematics and Science, and initially showed weak attitudes towards these subjects. Some students lacked textbooks and kept incomplete or fragmented notes. During the term:

- Science instruction incorporated YouTube videos and interactive resources such as Orrery Space and Visualize Biology, while lessons became more practical and connected to everyday experiences.
- The Mathematics teacher introduced hands-on learning activities.
- Teachers enforced more consistent note-taking.
- The school organised two-hour remedial sessions three days per week.
- Teacher observations suggested greater attentiveness, participation, curiosity and willingness to attempt challenging questions.

These observations are informal classroom evidence, not systematically collected measures. ICT-supported teaching also faced internet data costs, electricity outages and projector faults. The learning context offers plausible explanations and useful planning considerations, but this study did not compare exposed and unexposed students or isolate intervention effects. Examination content, difficulty, recency of learning and growing familiarity with examinations may also have influenced results. No single intervention can be credited as the cause of the improvement.

## J. School Recommendations

Foundational learning recovery is the most urgent priority. Approximately four months remain before the national examination. The following plan uses existing staff, classroom materials and low-cost routines; it does not depend on new software or major equipment purchases.

### Four-month implementation plan

| Month | Priorities and actions | Practical monitoring indicators |
|---|---|---|
| **1 — Diagnose and organise** | Extend remedial support from three to five days per week. To manage staff workload, distribute the current weekly time across the five days (for example, two longer teaching sessions and three shorter guided-practice/check-in sessions). Use short baseline checks to identify prerequisite gaps in Mathematics and Integrated Science; group students by skill need, not a permanent ability label. Assemble shared topic notes, worked examples and revision packs. | Baseline topic-check results; remedial attendance by day; starting note/material access; brief student confidence pulse; list of priority prerequisite skills. |
| **2 — Recover foundations** | Teach a small number of prerequisite skills explicitly, then use worked examples, guided practice, retrieval questions and feedback. Keep Mathematics hands-on. Connect Science explanations to familiar experiences and practical demonstrations. Use printed/board-based alternatives when ICT is unavailable. | Weekly short quizzes by skill; attendance and participation; exercise-book checks for complete notes and corrections; teacher log of reteaching needs. |
| **3 — Apply and consolidate** | Revisit difficult concepts cumulatively. Use mixed practice, paired explanation, low-stakes timed questions and error-correction routines. Regroup students as evidence changes; provide targeted support to fluctuating and declining students while extending appropriately for students mastering content. | Monthly common skill checks compared with Month 1; number of students needing reteaching by topic; remedial attendance; work completion and confidence pulse. |
| **4 — Targeted revision and readiness** | Prioritise high-need topics from recent checks. Practise examination instructions, time management and question interpretation without sacrificing subject understanding. Review each student's progress and agree final support actions with teachers. Retain low-tech backups for power, data or projector disruptions. | Final topic-check comparison with baseline; completion of revision packs and correction logs; mock/practice question review; attendance and participation; documented next steps for students still needing support. |

### Practical recommendations and monitoring

1. **Increase frequency of remedial support.** Move from three to five days each week, while distributing the school's available remedial time sustainably. Record attendance and missed sessions so that non-attendance is not mistaken for lack of ability.
2. **Prioritise foundational Mathematics and Integrated Science.** Start with prerequisite diagnostics, then use explicit instruction, worked examples, hands-on problems and practical science demonstrations. Short weekly checks should determine what to reteach.
3. **Build confidence and motivation.** Use achievable learning goals, low-stakes practice, specific feedback and opportunities for students to explain their reasoning. Track confidence with a short, consistent check-in rather than relying only on general impressions.
4. **Improve access to organised learning materials.** Prepare concise teacher-made notes, worked examples and revision sheets that can be copied or shared in class. Create a simple routine for checking notebooks and completing missing notes; avoid assuming every learner can purchase a textbook.
5. **Continue practical and contextualised teaching with resilient ICT use.** Use available video and interactive resources selectively, download or prepare permitted materials in advance where feasible, and maintain board, print and physical-demonstration alternatives for data, electricity and projector disruptions.
6. **Hold monthly academic progress reviews.** Teachers should compare skill-level checks with the Month 1 baseline, review attendance and work completion, note students who need targeted follow-up, and adjust groups or lessons. Use an internal school record with appropriate access controls; do not publish student names or identifiable marks.

Targets should be set by the school after Month 1 establishes a baseline. Useful indicators are: remedial attendance, mastery of selected prerequisite skills, completion and organisation of notes, participation in practice, student confidence, and the number of learners requiring reteaching by topic. The 50% analytical reference can be monitored for continuity, but it should not be used as an official pass classification unless school policy confirms that interpretation.

## K. Limitations

- The cohort is small (20 students) and comes from one class context; the findings should not be generalised to other classes or schools without additional evidence.
- Mock examinations may have differed in content coverage, difficulty, marking or recency of instruction. Mean changes therefore combine learning with possible test-form differences.
- The analysis is observational and has no comparison group, random assignment or measured intervention exposure. It cannot establish that any teaching practice caused the score increase.
- Classroom observations about motivation, participation, resources and teaching changes are informal and were not captured with a validated instrument or systematic observation protocol.
- Pearson correlations describe association in this cohort; they do not establish causality and may be sensitive to individual scores.
- The paired t-test's inference depends on assumptions about matched differences. Shapiro–Wilk did not flag non-normality, but a small sample offers limited diagnostic power.
- The 50% threshold is an analytical reference only. The report does not verify that it is the school's or national examination's official pass mark.

## L. Conclusion

Class average performance was higher in Mock 3 than in Mock 1, and 18 of 20 students improved overall. However, the improvement was not uniform: seven students fluctuated, two declined consistently, and Mathematics and Integrated Science remained weak. The evidence supports continued, targeted foundational learning recovery and monthly monitoring—not a claim that the observed teaching changes alone caused the gains. A low-cost, five-day remedial rhythm, organised materials, practical instruction and responsive follow-up provide a realistic focus for the remaining four months.
