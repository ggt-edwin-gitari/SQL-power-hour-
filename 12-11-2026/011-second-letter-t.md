# Second letter t

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 8)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: second letter is t
LOGIC: _ is one character, so '_t%'

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '_t%'
ORDER BY name;
```

## How to check

Open the SQLZoo link above, paste the query into question 8 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned the underscore _ matches exactly one character.
