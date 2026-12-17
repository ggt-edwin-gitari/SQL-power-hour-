# Beginning with y

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 1)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name starts with Y
LOGIC: LIKE 'Y%' , % means any characters after

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE 'Y%';
```

## How to check

Open the SQLZoo link above, paste the query into question 1 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned LIKE and the % wildcard.
