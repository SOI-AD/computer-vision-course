## Slide one place at a time

Take the row `[8, 80, 10, 11]`. A window holds three neighbours. The slice `row[0:3]` takes positions 0, 1 and 2. It stops just before 3.

Sort a copy of those three values to get `[8, 10, 80]`. The middle number is 10.

**Try it.** Move one place right in the original row. What does `row[1:4]` contain? Which number is the median?

**Check.** The window holds `[80, 10, 11]`. Sorting gives `[10, 11, 80]`, so the median is 11. Four pixels gave two complete windows. There’s no room for a third.
