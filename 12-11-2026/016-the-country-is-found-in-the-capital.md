# The country is found in the capital

> **Topic:** SELECT names<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 13)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: capital, name
ROWS: capital contains the name
LOGIC: build the LIKE pattern with CONCAT('%', name, '%')

## My Solution

```sql
SELECT capital, name
FROM world
WHERE capital LIKE CONCAT('%', name, '%');
```

## How to check

Open the SQLZoo link above, paste the query into question 13 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned the LIKE pattern can be made from a column using CONCAT.
