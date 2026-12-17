# Knights of the realm

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 13)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: winner, yr, subject
ROWS: winner starts with Sir
LOGIC: ORDER BY yr DESC first, then winner

## My Solution

```sql
SELECT winner, yr, subject
FROM nobel
WHERE winner LIKE 'Sir%'
ORDER BY yr DESC, winner;
```

## How to check

Open the SQLZoo link above, paste the query into question 13 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned ORDER BY with two columns and DESC for newest first.
