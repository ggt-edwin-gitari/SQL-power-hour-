# The capital is the country

> **Topic:** SELECT names<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 11)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: where name is same as capital
LOGIC: compare the two columns

## My Solution

```sql
SELECT name
FROM world
WHERE name = capital;
```

## How to check

Open the SQLZoo link above, paste the query into question 11 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned you can compare one column with another column, not only with a value.
