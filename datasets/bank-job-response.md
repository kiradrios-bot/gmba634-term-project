# A bank campaign manager has time to phone only a few job groups next month. Which job groups should the team call first?

## Who decides what
A bank campaign manager decides which job groups to phone next month.

## Data
- Publisher: UCI Machine Learning Repository; data creators S. Moro, P. Rita, P. Cortez (2014)
- Link: https://archive.ics.uci.edu/dataset/222/bank+marketing
- Date accessed: 2026-11-30
- License or terms: CC BY 4.0, attribute S. Moro, P. Rita and P. Cortez, cite DOI 10.24432/C5K306
- Repo rule: LINK ONLY

## What one row means
One row is one bank client contacted by phone, with their job type and whether they subscribed to the term deposit.

## What I did in my tool (Excel)
- Columns I kept: job, y
- Filters: in the pivot, untick unknown on Row Labels
- Pivot: rows job, columns y, values Count of y as % of Row Total
- Rows after my filters: 45211
- Check pivot: I expected 44923 and found 44923
- Pivot file: analysis/bank-job-response-pivot.csv

## What the numbers show
```
Count of y	Column Labels		
Row Labels	no	yes	Grand Total
admin.	87.80%	12.20%	100.00%
blue-collar	92.73%	7.27%	100.00%
entrepreneur	91.73%	8.27%	100.00%
housemaid	91.21%	8.79%	100.00%
management	86.24%	13.76%	100.00%
retired	77.21%	22.79%	100.00%
self-employed	88.16%	11.84%	100.00%
services	91.12%	8.88%	100.00%
student	71.32%	28.68%	100.00%
technician	88.94%	11.06%	100.00%
unemployed	84.50%	15.50%	100.00%
Grand Total	88.30%	11.70%	100.00%
```

## My finding
After the bank offered different people a term deposit, students showed the highest success rate with 28.68% saying yes, while blue-collars showed the lowest rate with only 7.27% saying yes; however, only the grand total of yes's amounted to 11.70%.

## What this data cannot show
This pivot does not show why people said yes or no, or what other factors like age, balance, or call duration might affect the answer.

## What I checked
D4 checked the numbers in my finding sentence against the pivot. The student 28.68, blue-collar 7.27, and Grand Total 11.70 all passed, and the check pivot total 44923 matched the expected count. I removed the word all from the sentence because it is a forbidden word.

## Number trail
See analysis/number-trail.md
