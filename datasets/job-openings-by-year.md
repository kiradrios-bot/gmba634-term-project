# In which years should an HR director plan the biggest hiring push, based on average job openings?

## Who decides what
An HR director decides in which years to plan the biggest hiring push.

## Data
- Publisher: U.S. Bureau of Labor Statistics, redistributed by the Federal Reserve Bank of St. Louis (FRED series JTSJOL)
- Link: https://fred.stlouisfed.org/series/JTSJOL
- Date accessed: 2026-11-30
- License or terms: Public domain: citation requested. FRED Services Terms of Use apply, cite FRED and keep any copyright notices that appear with the data.
- Repo rule: LINK ONLY

## What one row means
One row is one month, with the date and the number of job openings in the US that month.

## What I did in my tool (Excel)
- Columns I kept: observation_date, JTSJOL
- Filters: none. Added a Year column with =YEAR(A2) filled down.
- Pivot: rows Year, columns none, values Average of JTSJOL
- Rows after my filters: 310
- Check pivot: I expected 310 and found 310
- Pivot file: analysis/job-openings-by-year-pivot.csv

## What the numbers show
```
Row Labels	Average of JTSJOL
2000	5088
2001	4349.583333
2002	3452.833333
2003	3238.416667
2004	3642
2005	4107.916667
2006	4584.833333
2007	4687.666667
2008	3798.833333
2009	2501.416667
2010	2968.916667
2011	3430.166667
2012	3841
2013	4070.5
2014	4773.083333
2015	5563.833333
2016	5855.5
2017	6118.5
2018	7109.166667
2019	7159.833333
2020	6349.333333
2021	9979.416667
2022	11194.75
2023	9268
2024	7656.666667
2025	7081.666667
2026	7266.777778
Grand Total	5522.009677
```

## My finding
In 2022 the average was 11,194 job openings, in 2009 the average was 2,501 job openings.

## What this data cannot show
This pivot does not show why job openings rose or fell, or what other factors like the economy, industry, or region might affect hiring.

## What I checked
D4 checked the numbers in my finding sentence against the pivot. The 2022 average 11,194 and the 2009 average 2,501 both passed, and the check pivot total 310 matched the expected count. I removed the words highest, easiest, hardest, and difficult from the sentence because they are quality words.

## Number trail
See analysis/number-trail.md
