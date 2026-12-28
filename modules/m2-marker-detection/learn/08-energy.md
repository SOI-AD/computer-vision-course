## Count the changes

Imagine the robot reading a mask from left to right. Each time the label changes, it crosses a boundary.

**Try it.** Slide your finger along `0 0 1 1 0`. Stop whenever the next number differs. How many times do you stop?

**Check.** The row splits into three groups, `0 0 | 1 1 | 0`. You cross two boundaries. The first takes you onto the paint and the second takes you off it. If each crossing costs 4, the total cost is `2 * 4 = 8`.
