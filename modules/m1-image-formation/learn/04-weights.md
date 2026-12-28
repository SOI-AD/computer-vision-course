## Count the copies

Two neighbouring pixels both read 12. A filter gives the left pixel a weight of 3 and the right pixel a weight of 2. Think of each weight as the number of copies to include in the average.

**Try it.** Write the sum as `12 + 12 + 12 + 12 + 12`. What should you divide by to get back to 12?

**Check.** There are five copies. Their sum is 60, and `60 / 5 = 12`. To check your own divisor, try setting every pixel to 1. The answer should still be 1.
