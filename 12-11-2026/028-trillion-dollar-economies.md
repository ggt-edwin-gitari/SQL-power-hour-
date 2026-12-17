# Trillion dollar economies

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 10)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, per capita gdp
ROWS: gdp at least 1 trillion (12 zeros)
LOGIC: round to nearest 1000 using -3

## My Solution

```sql
SELECT name, ROUND(gdp / population, -3)
FROM world
WHERE gdp >= 1000000000000;
```

## How to check

Open the SQLZoo link above, paste the query into question 10 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned ROUND with a negative number rounds to the left of the decimal. -3 means nearest 1000.
