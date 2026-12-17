# Weather Observation Station 13

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-13/problem?isFullScreen=true>

## Intuition / Approach

Approach:

1. TABLE: STATION
2. COLUMNS: LAT_N
3. ROWS: one which is less than 137.2345 and greater than 38.7880
3. Logic: truncate summation of LAT_N

## My Solution

```sql
SELECT TRUNCATE(SUM(LAT_N), 4)
FROM STATION
WHERE LAT_N > 38.7880 AND LAT_N < 137.2345;
```

## Reflection

Revised how to truncate.
