# Largest in each continent

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 7)

## Intuition / Approach

Approach:

TABLE: world (used twice, x and y)
COLUMNS: continent, name, area
ROWS: area is >= every area in the same continent
LOGIC: the inner query uses x.continent from the outer query (correlated subquery)

## My Solution

```sql
SELECT continent, name, area
FROM world x
WHERE area >= ALL (SELECT area
                   FROM world y
                   WHERE y.continent = x.continent
                     AND area > 0);
```

## How to check

Open the SQLZoo link above, paste the query into question 7 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned correlated subqueries. The inner query runs again for each row. This was confusing at first.
