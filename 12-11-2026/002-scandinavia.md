# Scandinavia

> **Topic:** SELECT basics<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_basics> (Question 2)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name, population
ROWS: Sweden, Norway and Denmark
LOGIC: use IN instead of writing OR three times

## My Solution

```sql
SELECT name, population
FROM world
WHERE name IN ('Sweden', 'Norway', 'Denmark');
```

## How to check

Open the SQLZoo link above, paste the query into question 2 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned IN checks if a value is in a list. Shorter than many ORs.
