# Nested SELECT Quiz

> **Topic:** SELECT within SELECT (Multiple choice quiz)<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/Nested_SELECT_Quiz>

## Intuition / Approach

Approach:

TABLE: bbc(name, region, area, population, gdp). For the correlated ones I looked for `y.region = x.region` so the inner query only looks at the same region.

## My Answers

Options counted from the top: A = 1st option, B = 2nd, C = 3rd, D = 4th, E = 5th.

| Q | Answer | Why |
|---|--------|-----|
| 1 | C | `population <= ALL (... WHERE y.region=x.region AND population>0)`. A misses population, B is not per region |
| 2 | B | `50000 < ALL (... WHERE x.region=y.region AND y.population>0)` |
| 3 | A | `population < ALL (SELECT population/3 ... same region AND y.name != x.name)` |
| 4 | D | Table-D: France, Germany, Russia, Turkey. Bigger than UK and in Europe, name only |
| 5 | B | `gdp > (SELECT MAX(gdp) FROM bbc WHERE region = 'Africa')`. MAX skips the NULLs |
| 6 | B | `population < Russia AND population > Denmark` |
| 7 | B | Table-B: Bangladesh, India, Pakistan. South Asia countries bigger than the biggest in Europe |

**Score: 7/7**

## How to check

Open the quiz link above, pick the options in the table, then click **Score the test** at the bottom of the page.

## Reflection

Question 5 was tricky. `> ALL` breaks when there are NULLs but MAX ignores NULLs so it works.
