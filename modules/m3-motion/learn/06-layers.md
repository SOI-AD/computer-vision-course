## Find the middle shift

Five floor marks seem to shift by 4, 7, 5, 39 and 6 pixels. The tracker may have confused two tiles. One unusually large shift could pull the average away from the other readings.

**Try it.** Sort the shifts and cross out the smallest and largest. Repeat until one number remains. Now replace 39 with 90 and try again.

**Check.** The sorted list starts as `[4, 5, 6, 7, 39]`. Its middle value, the **median**, stays at 6 both times. Python counts positions from zero, so the middle of five entries is at index 2.
