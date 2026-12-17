# Weather Observation Station 18

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-18/problem?isFullScreen=true>

## Intuition / Approach

Approach:

1. TABLE: STATION
2. COLUMNS: LAT_N, LONG_W
3. Logic: get manhattan disatnce between P1 and P2 rounded off to 4 decimal places

## My Solution

```sql
SELECT ROUND((ABS(MIN(LAT_N) - MAX(LAT_N)) + ABS(MIN(LONG_W) - MAX(LONG_W))), 4)
FROM STATION;
```

## Reflection

Revised how to get the absolute value.
