# Nobel Quiz

> **Topic:** SELECT from Nobel (Multiple choice quiz)<br>
> **Difficulty:** Medium<br>
> **SQLZoo:** <https://sqlzoo.net/wiki/Nobel_Quiz>

## Intuition / Approach

Approach:

TABLE: nobel(yr, subject, winner). There is no `name` column, so any option that selects `name` is wrong. Some questions use COUNT and subqueries which we see later, so I took my time on those.

## My Answers

Options counted from the top: A = 1st option, B = 2nd, C = 3rd, D = 4th, E = 5th.

| Q | Answer | Why |
|---|--------|-----|
| 1 | E | `SELECT winner FROM nobel WHERE winner LIKE 'C%' AND winner LIKE '%n'` |
| 2 | C | `... AND yr BETWEEN 1950 and 1960`. BETWEEN needs the column and no brackets |
| 3 | B | `SELECT COUNT(DISTINCT yr) ... WHERE yr NOT IN (years that had Medicine)` |
| 4 | C | Medicine, Sir John Eccles / Medicine, Sir Frank Macfarlane Burnet. The names keep the "Sir" |
| 5 | C | `WHERE yr NOT IN (SELECT yr FROM nobel WHERE subject IN ('Chemistry','Physics'))` |
| 6 | C | Medicine years, `yr NOT IN` Literature years `AND yr NOT IN` Peace years |
| 7 | D | Chemistry 1, Literature 1, Medicine 2, Peace 1, Physics 1. 1960 had two medicine winners |

**Score: 7/7**

## How to check

Open the quiz link above, pick the options in the table, then click **Score the test** at the bottom of the page.

## Reflection

I learned to check the table columns first, it removed many wrong answers fast. NOT IN with a subquery was new for me.
