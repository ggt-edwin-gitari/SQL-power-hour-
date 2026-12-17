# Name and capital have the same length

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 11)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, capital
ROWS: LENGTH(name) = LENGTH(capital)

## My Solution

```sql
SELECT name, capital
FROM world
WHERE LENGTH(name) = LENGTH(capital);
```

## How to check

Open the SQLZoo link above, paste the query into question 11 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned LENGTH counts the characters. (In SQL Server it is LEN.)
