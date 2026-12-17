# Countries ending in y

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 2)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name ends with y
LOGIC: put the % before the letter

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%y';
```

## How to check

Open the SQLZoo link above, paste the query into question 2 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Where you put the % changes everything. Before = ends with.
