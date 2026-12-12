# Assignment 4: Student Performance EDA and Duka Board Report

Two engagements, one repository.

## Summary of both engagements
**Engagement 1: County education office.** A County Director of Education needs to know which learners are most at risk and what is associated with better results. `student_eda.ipynb` explores 1,200 synthetic students (seed 55) through Structure, Univariate, Bivariate, Multivariate and Hypotheses steps, adds `average_score` and `performance_band`, tests the school-type gap with pivot tables, fits a trend line of `average_score` on `study_hours`, and ends with Findings, Recommendations and Limitations.

**Engagement 2: Duka Electronics board.** The board needs a phone-readable, one-page report on H1 2026 and a focus for H2. `board_report.ipynb` holds the storyboard (audience, decision, Big Idea, SCR), five insight-titled charts, a before/after chart makeover, and the prepared dashboard data. The orders run from 1 Jan to 29 Jun 2026, so June is labelled as a partial month.

## How to run
```bash
pip install -r requirements.txt jupyter
python generate_data.py        # creates student_performance.csv
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace board_report.ipynb
```
`board_report.ipynb` reads `duka_sales.csv` (included) and writes `reports/duka_board_report.png`, `figures/before.png`, `figures/after.png` and `duka_dashboard_data.csv`.

### Five key EDA insights (student performance)
1. **Study time is the strongest non-subject correlate.** `study_hours` has r = 0.70 with `average_score`; the trend line gives +2.12 points per extra hour with R² = 0.495.
2. **Attendance is associated with scores, more weakly.** `attendance_rate` has r = 0.36 with `average_score`. (The three highest correlations overall, English 0.83, Science 0.82, Math 0.81, are the components of the average and say nothing new.)
3. **A school-type gap persists.** Private 76.0 vs Public 70.5 average points. At Risk share is 1.5% in Private (5 of 334) vs 10.9% in Public (94 of 866). Private leads in all three attendance bands (gaps 6.2, 6.3, 4.7) and all four study quartiles (gaps 5.7, 7.8, 5.0, 3.6).
4. **At Risk is a minority, and county differences are small.** 99 of 1,200 learners (8.2%) are At Risk. Nairobi has the highest share (9.2%) and Nakuru the lowest (6.4%), but each county has only about 184-212 learners, so these gaps could be partly chance.
5. **No gender gap.** Mean average score is 72.1 for girls and 71.9 for boys (0.2 points).

**Association vs causation:** every result above is an association in observational data. We cannot tell whether study time, attendance or school type drive scores, or whether something not in the data (such as household income, prior attainment or teacher quality) drives both.

## Board report (one page)
![Duka Electronics board report](reports/duka_board_report.png)

Live dashboard: see [dashboard.md](dashboard.md).

## Board Summary
Duka Electronics sold KES 71.8 million of goods across 1,000 orders between 1 January and 29 June 2026. Just two products do most of the work: laptops and tablets together bring in 85% of our revenue. Nairobi is our strongest branch, earning KES 26.1 million, almost twice as much as the next branch. There is a warning sign, though. Monthly sales peaked in April at KES 13.5 million and fell to KES 10.9 million in June, which only runs to the 29th. Nairobi has grown strongly since January, but the other four branches earned less in June than in January. Mombasa fell the most, by 36%. For the second half, we suggest three things: keep laptops and tablets well stocked, protect Nairobi's lead, and ask the Mombasa, Nakuru, Eldoret and Kisumu managers why sales are slipping. More than half of sales (57%) happen in store, so fixes should start there.
