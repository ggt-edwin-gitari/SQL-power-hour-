# Matching name and capital

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 12)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, capital
ROWS: first letter is the same but the words are not the same
LOGIC: LEFT(x, 1) gets the first letter

## My Solution

```sql
SELECT name, capital
FROM world
WHERE LEFT(name, 1) = LEFT(capital, 1)
  AND name <> capital;
```

## How to check

Open the SQLZoo link above, paste the query into question 12 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned the LEFT function.
