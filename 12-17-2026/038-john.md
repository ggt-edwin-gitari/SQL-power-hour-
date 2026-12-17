# John

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 7)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: winner
ROWS: first name John
LOGIC: starts with 'John '

## My Solution

```sql
SELECT winner
FROM nobel
WHERE winner LIKE 'John%';
```

## How to check

Open the SQLZoo link above, paste the query into question 7 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I reminded myself LIKE.
