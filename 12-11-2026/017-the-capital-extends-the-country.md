# The capital extends the country

> **Topic:** SELECT names<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 14)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: capital, name
ROWS: capital contains the name but is not the same as the name
LOGIC: same as before plus capital <> name

## My Solution

```sql
SELECT capital, name
FROM world
WHERE capital LIKE CONCAT('%', name, '%')
  AND capital <> name;
```

## How to check

Open the SQLZoo link above, paste the query into question 14 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned <> means not equal. It removed Luxembourg.
