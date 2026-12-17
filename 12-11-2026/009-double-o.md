# Double o

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 6)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name has oo

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%oo%';
```

## How to check

Open the SQLZoo link above, paste the query into question 6 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself % on both sides.
