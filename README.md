# Tech Innovators Inc.: Employee Performance and Benefits Analytics

An HR analytics project for Tech Innovators Inc., joining employee performance data with benefit usage and satisfaction for 244 employees. The analysis identifies where performance, training, and benefits need attention, while being explicit about what the data cannot prove.

## Business problem

HR and leadership needed one consistent view of performance ratings, training completion, attendance, engagement, project delivery, and benefit satisfaction by department, instead of fragmented extracts with unknown denominators.

## Data and grain

- **Employees:** 244
- **Benefit records:** 584, at employee plus benefit-type grain
- **Quality:** no missing values, exact duplicates, or unmatched IDs in the supplied fields
- **Dates, costs, and eligibility:** not supplied

## Tools

- **Excel:** HR workbook, reconciliation, and department summaries
- **Python:** validation, statistical testing, and benefit analysis
- **Looker Studio:** performance and benefits dashboards for HR monitoring

## Method and definitions

- Validated employee and benefit grains separately before joining, so benefit records do not inflate employee counts.
- Defined training completion, attendance, engagement, project delivery, and benefit satisfaction with explicit denominators.
- Compared rating change between training completers and non-completers with a Mann-Whitney test and Holm correction.
- Suppressed small groups in dashboard views rather than reporting unstable department slices as fact.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Employees | 244 | Employee grain |
| Benefit records | 584 | Employee plus benefit type |
| Current rating | 3.18 / 5 | Versus previous rating of 2.68 / 5 |
| Training completion | 119 / 244 = 48.77% | Employees completing training |
| Attendance | 90.63% | Recorded attendance rate |
| Engagement | 2.97 / 5 | Employee engagement score |
| Project delivery | 78.41% | Recorded delivery rate |
| Benefit satisfaction | 3.07 / 5 | Across benefit records |
| Highest department rating | Marketing, 3.63 / 5 | Current rating |
| Lowest department rating | Finance, 2.76 / 5 | Smallest gain, +0.28 |
| Finance training completion | 34.48% | Lowest department completion |

- Ratings improved overall, from 2.68/5 to 3.18/5, but Finance trails at 2.76/5 with the smallest gain and the lowest training completion at 34.48%.
- Training completers gained +0.89 rating points versus +0.14 for non-completers, a difference that remained significant after Holm correction. The groups also differed at baseline, so this does not prove training caused the gain.
- Gym is the most used benefit, with 481 recorded uses and satisfaction of 3.06/5. Health insurance has 417 uses and the strongest satisfaction at 4.07/5.
- Wellness is the investigation priority: 258 recorded uses but satisfaction of only 1.73/5.
- Paid time-off has only nine records and unknown eligibility, so its satisfaction score should not be compared directly with widely used benefits.

## Dashboard

![Tech Innovators dashboard view 1, employee performance](TechInnovators_View_1_Updated.png)

![Tech Innovators dashboard view 2, employee benefits](TechInnovators_View_2_Updated.png)

The Looker Studio dashboards track department performance, training, attendance, and benefit usage and satisfaction for HR review.

## Recommendations

1. Investigate the wellness benefit first: high recorded use with very low satisfaction suggests a design, access, or expectation problem worth diagnosing before renewal.
2. Support Finance with targeted training access and workload review, given low completion and the smallest rating gain.
3. Run training as a measured pilot with baseline matching before claiming performance impact.
4. Capture benefit eligibility, cost, and dates so future analysis can assess value properly instead of usage alone.

## Limitations and what was not claimed

- No causal claim that training improved ratings; baseline differences remain.
- No pay-equity, disciplinary, retention-prediction, or benefit ROI claims.
- No dates, costs, eligibility rules, or sampling documentation were supplied.
- Small department groups are unstable and were suppressed in dashboard views; this is not formal anonymization.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| Current rating | Latest performance rating, scored out of 5 |
| Training completion | Employees completing training, divided by 244 employees |
| Benefit record | One employee and benefit-type combination |
| Benefit satisfaction | Recorded satisfaction for a benefit, scored out of 5 |
| Rating gain | Current rating minus previous rating |

## Data-quality checks

- Missing-value, duplicate, and unmatched-ID checks across supplied fields.
- Grain separation between 244 employees and 584 benefit records.
- Department denominator review, including small-group suppression in dashboards.
- Baseline comparison between training completers and non-completers.
- Holm correction applied to the training-gain significance test.

## Deliverables

- Excel HR workbook with department and benefit summaries.
- Python validation and statistical analysis.
- Looker Studio performance and benefits dashboards.
- Data dictionary, quality log, and business insights report.

## How to read these results

Read department and benefit differences as prompts for investigation, not verdicts. The strongest actionable signal is the wellness benefit's combination of high use and low satisfaction; the training result needs a matched pilot before any impact claim.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
