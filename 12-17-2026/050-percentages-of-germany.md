# Percentages of Germany

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 5)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population as % of Germany
ROWS: Europe
LOGIC: 100 * population / Germany's population, ROUND it, then CONCAT the % sign

## My Solution

```sql
SELECT name,
       CONCAT(ROUND(100 * population / (SELECT population
                                        FROM world
                                        WHERE name = 'Germany')), '%') AS percentage
FROM world
WHERE continent = 'Europe';
```

## How to check

Open the SQLZoo link above, paste the query into question 5 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned a subquery can go in the SELECT part too. ROUND with no number gives 0 decimal places.
