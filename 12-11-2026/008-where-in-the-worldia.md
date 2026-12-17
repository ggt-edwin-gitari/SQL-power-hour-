# Where-in-the-worldia

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 5)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: starts with C and ends with ia
LOGIC: 'C%ia'

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE 'C%ia';
```

## How to check

Open the SQLZoo link above, paste the query into question 5 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned you can put the % in the middle of the pattern.
