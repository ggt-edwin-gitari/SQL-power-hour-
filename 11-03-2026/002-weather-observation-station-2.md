# Weather Observation Station 2

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-2/problem?isFullScreen=true>

## Intuition / Approach

Approach:

1. TABLE: STATION
2. COLUMNS: LAT_N and LONG_W
3. Logic: Use sum function to sum each column and round function to find the sum to the nearest 2 decimal places

## My Solution

```sql
SELECT ROUND(SUM(LAT_N), 2), ROUND(SUM(LONG_W), 2)
FROM STATION;
```

## Reflection

I revised how to round off to 2 decimals places and sum a column.
