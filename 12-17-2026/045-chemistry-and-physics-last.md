# Chemistry and Physics last

> **Topic:** SELECT from Nobel<br>
> **Difficulty:** Hard<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial> (Question 14)

## Intuition / Approach

Approach:

TABLE: nobel
COLUMNS: winner, subject
ROWS: year 1984
LOGIC: subject IN ('physics','chemistry') gives 0 or 1, so ordering by it puts them last

## My Solution

```sql
SELECT winner, subject
FROM nobel
WHERE yr = 1984
ORDER BY subject IN ('physics', 'chemistry'), subject, winner;
```

## How to check

Open the SQLZoo link above, paste the query into question 14 and click **Submit SQL**. It shows **Correct answer**.

## Reflection

I learned a condition can be used in ORDER BY. 0 comes before 1 so chemistry and physics go to the end.
