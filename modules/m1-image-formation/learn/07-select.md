## Score two repairs

Suppose the clean stripe reads `[10, 20]`. Two filters suggest different repairs. Score each by counting how far each value is from its target.

| Repair | Distance from 10 | Distance from 20 | Total |
|---|---|---|---|
| `[8, 22]` | 2 | 2 | 4 |
| `[11, 20]` | 1 | 0 | 1 |

**Try it.** Add the signed differences for the first repair. Why does that give a misleading score?

**Check.** The differences are −2 and 2. They add to zero even though both pixels are wrong. Use `abs(8 - 10)` to count the first miss as 2. The second repair wins because its total distance is smaller.
