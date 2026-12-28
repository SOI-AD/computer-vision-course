## Find the corners of a box

Read this mask one row at a time. Start counting at zero. A 1 marks paint.

| Row | Column 0 | Column 1 | Column 2 |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 |
| 2 | 1 | 1 | 0 |

**Try it.** Point to the first 1 in the top painted row. Then find the last 1 in the bottom painted row. Write each point as (column, row).

**Check.** The corners are (0, 1) and (1, 2). The box covers two columns and two rows. Count both ends, even when the box covers a single pixel.
