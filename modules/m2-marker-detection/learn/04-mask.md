## What happens at the cutoff?

The robot uses a mask to mark bright pixels. Each 1 means keep this pixel. Each 0 means skip it.

**Try it.** Read the first two rows. Predict the last row before you look.

| Rule | 88 | 90 | 92 |
|---|---|---|---|
| Brighter than 90 | 0 | 0 | 1 |
| At least 90 | 0 | 1 | 1 |

**Check.** Only the middle pixel changes. It is exactly as bright as the cutoff. When two rules sound similar, try a pixel right at the limit.
