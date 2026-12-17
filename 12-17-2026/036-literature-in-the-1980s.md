# Literature in the 1980's

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 5)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: all (*)
ROWS: literature, 1980 to 1989

## My Solution

```sql
SELECT *
FROM nobel
WHERE subject = 'literature'
  AND yr BETWEEN 1980 AND 1989;
```

## How to check

Open the SQLZoo link above, paste the query into question 5 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself BETWEEN.
