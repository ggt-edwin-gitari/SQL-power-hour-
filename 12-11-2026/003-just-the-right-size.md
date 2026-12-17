# Just the right size

> **Topic:** SELECT basics<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_basics> (Question 3)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, area
ROWS: area between 200000 and 250000

## My Solution

```sql
SELECT name, area
FROM world
WHERE area BETWEEN 200000 AND 250000;
```

## How to check

Open the SQLZoo link above, paste the query into question 3 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned BETWEEN includes both the start and end values.
