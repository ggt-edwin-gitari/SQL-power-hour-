# Show the extension

> **Topic:** SELECT names<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 15)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, the extra part of the capital
ROWS: capital starts with the name and has more after it
LOGIC: REPLACE the name inside the capital with '' to leave only the extension

## My Solution

```sql
SELECT name, REPLACE(capital, name, '') AS extension
FROM world
WHERE capital LIKE CONCAT(name, '_%');
```

## How to check

Open the SQLZoo link above, paste the query into question 15 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned REPLACE. Using '_%' after the name makes sure there is at least one more character. This one took me a few tries.
