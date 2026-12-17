# First country of each continent (alphabetically)

> **Topic:** SELECT within SELECT<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial> (Question 8)

## Intuition / Approach

Approach:

TABLE: world x and world y
COLUMNS: continent, name
ROWS: name comes before or equal to all names in the same continent
LOGIC: same as the last one but with name instead of area

## My Solution

```sql
SELECT continent, name
FROM world x
WHERE name <= ALL (SELECT name
                   FROM world y
                   WHERE y.continent = x.continent);
```

## How to check

Open the SQLZoo link above, paste the query into question 8 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

<= works with text too. It compares alphabetically.
