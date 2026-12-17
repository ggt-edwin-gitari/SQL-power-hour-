# Weather Observation Station 16

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-16/problem?isFullScreen=true>

## Intuition / Approach

Approach:

1. TABLE: STATION
2. COLUMNS: LAT_N
3. ROWS: one which is greater than 38.7780
4. Logic: order the results in ascending order

## My Solution

```sql
SELECT ROUND(LAT_N, 4)
FROM STATION
WHERE LAT_N > 38.7780
ORDER BY LAT_N ASC
LIMIT 1;
```

## Reflection

Revised how to order results in ascending order.
