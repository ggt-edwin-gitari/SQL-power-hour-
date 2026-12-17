# Only Presidents

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 6)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: all
ROWS: the 4 presidents
LOGIC: IN with the list of names

## My Solution

```sql
SELECT *
FROM nobel
WHERE winner IN ('Theodore Roosevelt',
                 'Thomas Woodrow Wilson',
                 'Jimmy Carter',
                 'Barack Obama');
```

## How to check

Open the SQLZoo link above, paste the query into question 6 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

IN works with names too.
