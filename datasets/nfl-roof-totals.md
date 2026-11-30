# Should a sportsbook trader treat games in domes and closed roofs differently from outdoor games when setting over/under lines?

## Who decides what
A sportsbook trader decides where to set over/under lines.

## Data
- Publisher: nflverse project
- Link: https://github.com/nflverse/nflverse-data/releases/tag/schedules
- Date accessed: 2026-11-22
- License or terms: CC BY 4.0
- Repo rule: LINK ONLY

## What one row means
One row is one NFL game, with its season, game type, home score, away score, roof type, and posted total line.

## What I did in my tool (Excel)
- Columns I kept: season, game_type, home_score, away_score, roof, total_line
- Filters: season 2015 and later; game_type REG only; home_score and away_score not blank
- Pivot: rows roof, columns season, values Average of total_line
- Rows after my filters: 3046
- Check pivot: I expected 3046 and found 3046
- Pivot file: analysis/nfl-roof-totals-pivot.csv

## What the numbers show
```
Average of total_line
Row Labels	2015	2016	2017	2018	2019	2020	2021	2022	2023	2024	2025	2026	Grand Total
closed	45.08928571	46.36666667	45.37142857	44.77777778	46.65714286	50.11627907	47.46666667	44.65625	44.46774194	45.88372093	45.61904762	47.85294118	46.20771144
dome	46.90625	47.640625	46.22916667	48.77083333	45.625	49.44791667	47.86734694	46.58653846			44.45	45.43137255	45.22	46.39655172	46.64086022
open	46.75	49.5	44.5	51.5	48.7	47.5		45.65	41.86363636	46.875	45.075		46.075
outdoors	44.765625	45.0703125	43.60677083	46.4609375	44.70052083	47.13939394	45.84340659	43.18644068	42.33611111	43.66573034	44.60555556	44.21134021	44.64369986
Grand Total	45.09960938	45.578125	44.11132813	46.51953125	45.1328125	48.07226563	46.45404412	44.10332103	42.94852941	44.34742647		44.875	45.12913907	45.18319107
```

## My finding
The NFL games are grouped by the roof types ranging from 2015 to 2026 with the dome average being 46.64, outdoors is 44.64 showing there is no significant change based on roof types.

## What this data cannot show
This pivot does not show why the totals are set where they are, or what other factors like weather, team strength, or injuries might affect the total line.

## What I checked
D4 checked the numbers in my finding sentence against the pivot. The dome average 46.64 and outdoors average 44.64 both passed, and the check pivot total 3046 matched the expected count. I corrected the dome number from 46.03 to 46.64, and removed the phrase about 2 points lower because 2 is not a pivot value.

## Number trail
See analysis/number-trail.md
