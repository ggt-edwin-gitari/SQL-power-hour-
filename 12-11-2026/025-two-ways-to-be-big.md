# Two ways to be big

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 7)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population, area
ROWS: area > 3 million OR population > 250 million

## My Solution

```sql
SELECT name, population, area
FROM world
WHERE area > 3000000
   OR population > 250000000;
```

## How to check

Open the SQLZoo link above, paste the query into question 7 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

OR means only one of the conditions needs to be true.
