# BBC Quiz

> **Topic:** SELECT from WORLD (Multiple choice quiz)<br>
> **Difficulty:** Easy<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/BBC_QUIZ>

## Intuition / Approach

Approach:

Same as the tutorial: FROM which table, SELECT which columns, WHERE which rows. For the "what is the result" questions I ran the query in my head on the sample rows at the top of the page.

## My Answers

Options counted from the top: A = 1st option, B = 2nd, C = 3rd, D = 4th, E = 5th.

| Q | Answer | Why |
|---|--------|-----|
| 1 | E | `WHERE name LIKE 'U%'`. Starts with U means the % goes after |
| 2 | D | `SELECT population FROM world WHERE name = 'United Kingdom'` |
| 3 | B | `'name'` should be `name`. With quotes it is just the text "name", not the column |
| 4 | D | Nauru 990. Only Nauru has population under 10000, and 9900 / 10 = 990 |
| 5 | B | `SELECT name, population ... WHERE continent IN ('Europe', 'Asia')` |
| 6 | D | `WHERE name IN ('Cuba', 'Togo')`. Using AND would give 0 rows because a name can't be both |
| 7 | C | Brazil, Colombia. Both are South America with population over 40 million, and we only SELECT name |

**Score: 7/7**

## How to check

Open the quiz link above, pick the options in the table, then click **Score the test** at the bottom of the page.

## Reflection

Question 3 was a good one. I learned that putting a column name in single quotes turns it into text.
