# Spaced out o

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 9)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: o, then two characters, then o
LOGIC: '%o__o%' (two underscores)

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%o__o%';
```

## How to check

Open the SQLZoo link above, paste the query into question 9 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Two underscores = two characters. Mixing % and _ together.
