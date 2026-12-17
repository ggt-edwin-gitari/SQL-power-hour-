# Per capita GDP

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 3)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, gdp divided by population
ROWS: population at least 200 million

## My Solution

```sql
SELECT name, gdp / population
FROM world
WHERE population >= 200000000;
```

## How to check

Open the SQLZoo link above, paste the query into question 3 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned you can do maths inside the SELECT.
