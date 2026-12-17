# 1962 Literature

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 2)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: winner
ROWS: year 1962 AND subject literature

## My Solution

```sql
SELECT winner
FROM nobel
WHERE yr = 1962
  AND subject = 'literature';
```

## How to check

Open the SQLZoo link above, paste the query into question 2 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself AND.
