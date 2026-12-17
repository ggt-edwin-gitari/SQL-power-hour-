# Neighbours of Argentina and Australia

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 3)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, continent
ROWS: continent is the continent of Argentina or Australia
LOGIC: subquery returns 2 continents so use IN not =

## My Solution

```sql
SELECT name, continent
FROM world
WHERE continent IN (SELECT continent
                    FROM world
                    WHERE name IN ('Argentina', 'Australia'))
ORDER BY name;
```

## How to check

Open the SQLZoo link above, paste the query into question 3 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned to use IN when the subquery gives more than one value.
