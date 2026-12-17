# Umlaut

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 11)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: all
ROWS: winner is PETER GRÜNBERG
LOGIC: type the Ü directly

## My Solution

```sql
SELECT *
FROM nobel
WHERE winner = 'PETER GRÜNBERG';
```

## How to check

Open the SQLZoo link above, paste the query into question 11 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Special characters like Ü can be typed straight in the string.
