# Average Population of Each Continent

> **Topic:** Basic Join<br>
> **Difficulty:** Easy<br>
> **HackerRank:** <https://www.hackerrank.com/challenges/average-population-of-each-continent/problem?isFullScreen=true>

## Intuition / Approach

Approach:

Get average of population joined with the continents and find the Floor (nearest integer)

## My Solution

```sql
SELECT b.Continent, FLOOR(AVG(a.Population)) AS average_pop
FROM CITY c
JOIN COUNTRY b ON a.CountryCode = b.Code
GROUP BY b.Continent;
```

## Reflection

I reminded myself Aggregation and Basic Joins.
