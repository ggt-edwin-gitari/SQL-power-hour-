# Top Earners

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/earnings-of-employees/problem?isFullScreen=true>

## Intuition / Approach

Approach:
1. TABLE: Employee
2. COLUMNS: months and salary
3. Logic: GROUP BY and ORDER BY

## My Solution

```sql
SELECT salary * months, COUNT(*)
FROM Employee
GROUP BY salary * months
ORDER BY (salary * months) DESC
LIMIT 1;
```

## Reflection

I learned how to group results by counting them.
