# Albert Einstein

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 3)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: yr, subject
ROWS: winner is Albert Einstein

## My Solution

```sql
SELECT yr, subject
FROM nobel
WHERE winner = 'Albert Einstein';
```

## How to check

Open the SQLZoo link above, paste the query into question 3 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Simple WHERE on a name.
