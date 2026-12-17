# One or the other (but not both)

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 8)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population, area
ROWS: big area or big population but NOT both
LOGIC: XOR is exclusive or

## My Solution

```sql
SELECT name, population, area
FROM world
WHERE area > 3000000
  XOR population > 250000000;
```

## How to check

Open the SQLZoo link above, paste the query into question 8 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned XOR. True when only one condition is true. China is removed because it is big in both.
