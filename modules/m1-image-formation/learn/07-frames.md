## Count only the changes at the limits

A tiny sensor stores values from 0 to 15. Add 3 to every reading in `[[-4, 6], [12, 14]]`. Start a fresh list for each row and keep one count for the whole grid.

The first row becomes `[-1, 9]`. Count one replacement and save `[0, 9]`.

**Try it.** What happens to the two readings in the second row? Do both count as replacements?

**Check.** Adding 3 gives `[15, 17]`. Only 17 exceeds the limit. The finished grid is `[[0, 9], [15, 15]]`. The two rows contribute one replacement each, for a total of two.
