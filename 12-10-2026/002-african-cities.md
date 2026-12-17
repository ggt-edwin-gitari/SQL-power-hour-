# African Cities

> **Topic:** Basic Join<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/african-cities/problem?isFullScreen=true>

## Intuition / Approach

TABLES: CITY & COUNTRY
COLUMNS: Name and CountryCode
ROWS: where continent is Africa
LOGIC: JOIN COUNTRY ON CITY.CountryCode = COUNTRY.CountryCode

## My Solution

```sql
SELECT a.Name
FROM CITY a
JOIN COUNTRY b ON a.CountryCode = b.Code
WHERE b.Continent = 'Africa';
```

## Reflection

I reminded myself basic joins
