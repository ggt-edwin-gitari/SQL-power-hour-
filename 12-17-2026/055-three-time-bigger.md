# Three time bigger

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 10)

## Intuition / Approach

Approach:

TABLE: world x and world y
COLUMNS: name, continent
ROWS: population bigger than 3 times every other country in the same continent
LOGIC: y.name <> x.name so the country does not compare with itself

## My Solution

```sql
SELECT name, continent
FROM world x
WHERE population > ALL (SELECT population * 3
                        FROM world y
                        WHERE y.continent = x.continent
                          AND y.name <> x.name
                          AND population > 0);
```

## How to check

Open the SQLZoo link above, paste the query into question 10 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned to remove the country itself from the subquery, otherwise nothing comes back.
