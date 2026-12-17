# France, Germany, Italy

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 5)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population
ROWS: France, Germany, Italy
LOGIC: IN

## My Solution

```sql
SELECT name, population
FROM world
WHERE name IN ('France', 'Germany', 'Italy');
```

## How to check

Open the SQLZoo link above, paste the query into question 5 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself IN.
