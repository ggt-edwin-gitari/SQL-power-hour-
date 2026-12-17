# The capital is the country city

> **Topic:** SELECT names<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 12)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: capital = name + ' City'
LOGIC: use CONCAT to join the name and ' City'

## My Solution

```sql
SELECT name
FROM world
WHERE capital = CONCAT(name, ' City');
```

## How to check

Open the SQLZoo link above, paste the query into question 12 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned CONCAT joins strings together. Don't forget the space before City.
