# SELECT Quiz

> **Topic:** SELECT basics (Multiple choice quiz)<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/SELECT_Quiz>

## Intuition / Approach

Approach:

For each question I checked the three things: which table (FROM), which columns (SELECT), which rows (WHERE). Then I removed the options with wrong syntax or the wrong order of clauses.

## My Answers

Options counted from the top: A = 1st option, B = 2nd, C = 3rd, D = 4th, E = 5th.

| Q | Answer | Why |
|---|--------|-----|
| 1 | C | `SELECT name, population FROM world WHERE population BETWEEN 1000000 AND 1250000`. The only one with SELECT, FROM, WHERE in the right order |
| 2 | E | Albania 3200000 and Algeria 32900000. `LIKE 'Al%'` matches both and we show name and population |
| 3 | E | `WHERE name LIKE '%a' OR name LIKE '%l'`. Ends with means % first, and OR because a name can't end in both |
| 4 | C | Italy, Malta, Spain. Benin and Egypt are not in Europe, France/Sweden have 6 letters |
| 5 | C | Andorra 936. Area is 468 so 468 * 2 = 936, and only Andorra has population 64000 |
| 6 | C | `WHERE area > 50000 AND population < 10000000` |
| 7 | C | `SELECT name, population/area ... WHERE name IN (...)`. Density is population divided by area, and lists need IN not LIKE |

**Score: 7/7**

## How to check

Open the quiz link above, pick the options in the table, then click **Score the test** at the bottom of the page.

## Reflection

I learned to read the options carefully. Many of them look right but have a small mistake like LIKE instead of IN, or area/population the wrong way round.
