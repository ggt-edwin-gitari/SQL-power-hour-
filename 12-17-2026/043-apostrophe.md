# Apostrophe

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 12)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: all
ROWS: winner is EUGENE O'NEILL
LOGIC: the ' breaks the string so write it twice ''

## My Solution

```sql
SELECT *
FROM nobel
WHERE winner = 'EUGENE O''NEILL';
```

## How to check

Open the SQLZoo link above, paste the query into question 12 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned to escape a single quote by writing two single quotes.
