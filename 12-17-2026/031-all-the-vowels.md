# All the vowels

> **Topic:** SELECT from WORLD<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial> (Question 13)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: has a, e, i, o, u and no space
LOGIC: one LIKE for each vowel and NOT LIKE for the space

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%a%'
  AND name LIKE '%e%'
  AND name LIKE '%i%'
  AND name LIKE '%o%'
  AND name LIKE '%u%'
  AND name NOT LIKE '% %';
```

## How to check

Open the SQLZoo link above, paste the query into question 13 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

Long query but simple. NOT LIKE '% %' removes names with spaces.
