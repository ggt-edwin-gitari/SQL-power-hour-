# Introducing the world table of countries

> **Topic:** SELECT basics<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_basics> (Question 1)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: population
ROWS: where name is Germany

## My Solution

```sql
SELECT population
FROM world
WHERE name = 'Germany';
```

## How to check

Open the SQLZoo link above, paste the query into question 1 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned that text like 'Germany' needs single quotes in the WHERE clause.
