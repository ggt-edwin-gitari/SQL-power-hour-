# Four letter places

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 10)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name has exactly 4 characters
LOGIC: four underscores and no %

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '____';
```

## How to check

Open the SQLZoo link above, paste the query into question 10 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Without % the pattern has to match the whole name.
