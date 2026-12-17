# Somethingland

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 4)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name ends with land

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%land';
```

## How to check

Open the SQLZoo link above, paste the query into question 4 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Same as ending in y but with a word.
