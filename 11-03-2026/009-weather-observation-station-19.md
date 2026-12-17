# Weather Observation Station 19

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-19/problem?isFullScreen=true>

## Intuition / Approach

Approach:

1. TABLE: STATION
2. COLUMNS: LAT_N, LONG_W
3. Logic: calculate euclidean distance

## My Solution

```sql
SELECT ROUND(SQRT((POWER((MAX(LAT_N) - MIN(LAT_N)), 2) + (POWER((MAX(LONG_W) - MIN(LONG_W)), 2)))), 4)
FROM STATION;
```

## Reflection

I learned how to get the square root on a number and also how to raise a number to a power
