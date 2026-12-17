# Chemistry and Physics from different years

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 8)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: yr, subject, winner
ROWS: (physics and 1980) OR (chemistry and 1984)
LOGIC: brackets around each pair

## My Solution

```sql
SELECT yr, subject, winner
FROM nobel
WHERE (subject = 'physics' AND yr = 1980)
   OR (subject = 'chemistry' AND yr = 1984);
```

## How to check

Open the SQLZoo link above, paste the query into question 8 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned to use brackets when mixing AND and OR, otherwise the result is wrong.
