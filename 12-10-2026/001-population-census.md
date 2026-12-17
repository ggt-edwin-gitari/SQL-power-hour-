# Population Census

> **Topic:** Basic Join<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/asian-population/problem?isFullScreen=true>

## Intuition / Approach

Approach:

TABLES: CITY & COUNTRY
COLUMNS: Population and CountryCode
ROWS: where continent is Asia
LOGIC: JOIN COUNTRY ON CITY.CountryCode = COUNTRY.CountryCode

## My Solution

```sql
SELECT SUM(a.Population)
FROM CITY a
JOIN COUNTRY b ON a.CountryCode = b.Code
WHERE b.Continent = 'Asia';
```

## Reflection

I learned to do basic joins
