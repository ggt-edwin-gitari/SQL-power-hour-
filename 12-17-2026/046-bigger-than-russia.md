# Bigger than Russia

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 1)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: population bigger than Russia's population
LOGIC: get Russia's population with a query inside the WHERE

## My Solution

```sql
SELECT name
FROM world
WHERE population > (SELECT population
                    FROM world
                    WHERE name = 'Russia');
```

## How to check

Open the SQLZoo link above, paste the query into question 1 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned subqueries. The inner query runs first and gives one number.
