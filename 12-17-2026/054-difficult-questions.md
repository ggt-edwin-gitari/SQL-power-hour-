# Difficult Questions That Utilize Techniques Not Covered In Prior Sections

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 9)

## Intuition / Approach

Approach:

TABLE: world x and world y
COLUMNS: name, continent, population
ROWS: continents where ALL countries have population <= 25000000
LOGIC: 25000000 >= ALL populations in the same continent

## My Solution

```sql
SELECT name, continent, population
FROM world x
WHERE 25000000 >= ALL (SELECT population
                       FROM world y
                       WHERE y.continent = x.continent
                         AND population > 0);
```

## How to check

Open the SQLZoo link above, paste the query into question 9 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I flipped it around and put the number on the left. Took me a while.
