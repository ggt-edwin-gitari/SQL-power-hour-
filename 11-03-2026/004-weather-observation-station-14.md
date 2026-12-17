# Weather Observation Station 14

> **Topic:** Aggreagation<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/weather-observation-station-14/problem?isFullScreen=true>

## Intuition / Approach

Approach:
1. TABLE: STATION
2. COLUMNS: LAT_N
3. ROWS: one which is less than 137.2345
4, Logic: get max value with MAX

## My Solution

```sql
SELECT TRUNCATE(MAX(LAT_N), 4)
FROM STATION
WHERE LAT_N < 137.2345;
```

## Reflection

I revised how to get maximum/greatest values.
