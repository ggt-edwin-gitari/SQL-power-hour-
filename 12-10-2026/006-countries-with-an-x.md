# Countries with an x

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 3)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name has x anywhere
LOGIC: % on both sides

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%x%';
```

## How to check

Open the SQLZoo link above, paste the query into question 3 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

% on both sides means the letter can be anywhere in the name.
