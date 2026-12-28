## How far off is too far?

A tracker expects a dot at column 30. Because it rounds positions, it allows an error of 2 pixels in either direction. That allowance is called the **tolerance**.

**Try it.** Draw a line from 28 to 32. Mark the readings 28, 31 and 34. Which one falls outside?

**Check.** At 28 the error is −2. Python's `abs(-2)` gives 2, the size of the error. That reading sits exactly on the allowed edge. At 31 the error is only 1. At 34 the error is 4, so only that reading needs inspection.
