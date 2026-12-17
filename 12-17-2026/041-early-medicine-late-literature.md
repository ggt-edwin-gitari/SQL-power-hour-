# Early Medicine, Late Literature

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 10)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: yr, subject, winner
ROWS: (medicine before 1910) OR (literature 2004 and after)

## My Solution

```sql
SELECT yr, subject, winner
FROM nobel
WHERE (subject = 'Medicine' AND yr < 1910)
   OR (subject = 'Literature' AND yr >= 2004);
```

## How to check

Open the SQLZoo link above, paste the query into question 10 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Same idea as question 8. Before 1910 is <, from 2004 is >=.
