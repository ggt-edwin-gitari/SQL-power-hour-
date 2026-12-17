# Bigger than every country in Europe

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 6)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: gdp bigger than ALL gdps in Europe
LOGIC: > ALL, and gdp > 0 to skip the NULLs

## My Solution

```sql
SELECT name
FROM world
WHERE gdp > ALL (SELECT gdp
                 FROM world
                 WHERE continent = 'Europe'
                   AND gdp > 0);
```

## How to check

Open the SQLZoo link above, paste the query into question 6 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned ALL. NULL values break it so I had to filter them out.
