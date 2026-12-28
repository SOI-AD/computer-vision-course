## Read a grid one row at a time

Imagine the camera records two rows of four pixels each.

| Row | Column 0 | Column 1 | Column 2 | Column 3 |
|---|---|---|---|---|
| 0 | 4 | 8 | 2 | 6 |
| 1 | 5 | 3 | 9 | 7 |

**Try it.** Find point `(3, 1)`. Cover the other row with your hand. Now count across from column 0.

**Check.** Row 1 is `[5, 3, 9, 7]`. Column 3 holds 7. In Python each pair of square brackets makes one selection. The first opens a whole row. The second picks one number from it. Trying to open row 3 would fail because this picture has only two rows.
