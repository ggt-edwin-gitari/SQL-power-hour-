# Recent Peace Prizes

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 4)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: winner
ROWS: subject peace AND year 2000 or later

## My Solution

```sql
SELECT winner
FROM nobel
WHERE subject = 'peace'
  AND yr >= 2000;
```

## How to check

Open the SQLZoo link above, paste the query into question 4 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Including 2000 means >=.
