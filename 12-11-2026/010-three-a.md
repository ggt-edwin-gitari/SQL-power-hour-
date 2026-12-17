# Three a

> **Topic:** SELECT names<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_names> (Question 7)

## Intuition / Approach

Approach:

TABLE: world
COLUMNS: name
ROWS: name has a at least 3 times
LOGIC: put a % between each a

## My Solution

```sql
SELECT name
FROM world
WHERE name LIKE '%a%a%a%';
```

## How to check

Open the SQLZoo link above, paste the query into question 7 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned you can repeat the letter with % in between to count it.
