# Large Countries

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 2)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: population at least 200 million (>=)

## My Solution

```sql
SELECT name
FROM world
WHERE population >= 200000000;
```

## How to check

Open the SQLZoo link above, paste the query into question 2 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

At least means >=. Count the zeros carefully, 8 zeros.
