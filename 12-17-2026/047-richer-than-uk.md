# Richer than UK

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 2)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: Europe AND gdp/population bigger than UK's gdp/population

## My Solution

```sql
SELECT name
FROM world
WHERE continent = 'Europe'
  AND gdp / population > (SELECT gdp / population
                          FROM world
                          WHERE name = 'United Kingdom');
```

## How to check

Open the SQLZoo link above, paste the query into question 2 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

The subquery can also do maths.
