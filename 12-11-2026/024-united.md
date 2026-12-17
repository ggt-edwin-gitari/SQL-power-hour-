# United

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 6)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name includes United

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%United%';
```

## How to check

Open the SQLZoo link above, paste the query into question 6 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself LIKE with % on both sides.
