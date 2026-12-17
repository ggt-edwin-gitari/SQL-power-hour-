# Between Canada and Poland

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 4)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population
ROWS: population more than UK and less than Germany
LOGIC: two subqueries

## My Solution

```sql
SELECT name, population
FROM world
WHERE population > (SELECT population FROM world WHERE name = 'United Kingdom')
  AND population < (SELECT population FROM world WHERE name = 'Germany');
```

## How to check

Open the SQLZoo link above, paste the query into question 4 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

You can use more than one subquery in the same WHERE.
