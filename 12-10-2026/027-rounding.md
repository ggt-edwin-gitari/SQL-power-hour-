# Rounding

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 9)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population in millions, gdp in billions
ROWS: continent is South America
LOGIC: ROUND(..., 2) for 2 decimal places

## My Solution

```sql
SELECT name,
       ROUND(population / 1000000, 2),
       ROUND(gdp / 1000000000, 2)
FROM world
WHERE continent = 'South America';
```

## How to check

Open the SQLZoo link above, paste the query into question 9 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned ROUND(value, 2). Billions is 9 zeros.
