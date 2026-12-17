# South America In millions

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 4)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population / 1000000
ROWS: continent is South America

## My Solution

```sql
SELECT name, population / 1000000
FROM world
WHERE continent = 'South America';
```

## How to check

Open the SQLZoo link above, paste the query into question 4 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Dividing by 1000000 gives millions.
