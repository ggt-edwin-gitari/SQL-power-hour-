# Winners from 1950

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 1)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: yr, subject, winner
ROWS: yr is 1950

## My Solution

```sql
SELECT yr, subject, winner
FROM nobel
WHERE yr = 1950;
```

## How to check

Open the SQLZoo link above, paste the query into question 1 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

New table: nobel(yr, subject, winner).
