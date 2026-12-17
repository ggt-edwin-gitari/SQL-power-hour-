# Exclude Chemists and Medics

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 9)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: yr, subject, winner
ROWS: year 1980, subject not chemistry and not medicine
LOGIC: NOT IN

## My Solution

```sql
SELECT yr, subject, winner
FROM nobel
WHERE yr = 1980
  AND subject NOT IN ('chemistry', 'medicine');
```

## How to check

Open the SQLZoo link above, paste the query into question 9 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned NOT IN.
