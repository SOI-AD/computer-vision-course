# Image formation and processing

## The missing stripe

The robot finds its dock by looking for two stripes. In a dim workshop they look almost the same. Would turning up the lamp help?

A **frame** is one camera picture. Imagine it as a grid of tiny squares called **pixels**. Each pixel records light reflected from the paint. Our camera stores brightness as a whole number from 0 (black) to 255 (white).

At light level 2, the stripes read 100 and 160. The gap of 60 is their **contrast**. Try levels 3, 5 and 6. Watch the gap.

:::interactive{type="picture" id="m1-view-1"}
:::

At level 6 the readings would be 300 and 480. Both stop at 255. This is **clipping**. You’ll learn to spot lost detail, locate a stripe and remove stray specks.

## Which corner moved?

The robot tracks a corner of the stripe. Start at the top left, position `(0, 0)`. Read a point `(x, y)` in two steps.

1. Count `x` columns to the right.
2. Count `y` rows down.

Drag the dot one square right. Watch **Column**. Now change **Row**. Sliding both ends of a line the same distance in the same direction is a **translation**.

:::interactive{type="picture" id="m1-view-2"}
:::

Python stores a grid as a list of rows. To read point `(1, 0)`, open row 0 first. Which number is in column 1?

```python trace
grid = [[0, 6], [0, 9]]
row = grid[0]
print(row)
print(row[1])
```

You get `[0, 6]`, then `6`. A clockwise quarter turn about the top left sends `(x, y)` to `(-y, x)`. So `(1, 0)` turns to `(0, 1)`, directly below the starting corner of the grid.

## Correct one pixel

The stripe looks too dark. Try doubling each pixel. This multiplier is called **gain**. An **offset** adds a fixed number instead. For a reading of 12, a gain of 2 gives 24. An offset of 2 gives 14.

Both are **point operators**. You can work out each result from that pixel alone.

Which doubled reading will need clipping? Step through the loop. Each `append` saves one result.

```python trace
row = [12, 123, 140]
out = []
for sample in row:
    value = sample * 2
    if value > 255:
        value = 255
    out.append(value)
print(out)
```

You get `[24, 246, 255]`. Only 140 doubles past the limit. For the two camera frames, repeat the correction one row at a time. Count each value below 0 or above 255 before clipping it.

## Which neighbours matter?

A bright speck can fool the robot. Slide a **window** of three pixels along the row. Use those three numbers to estimate the centre pixel.

Start at 0. The window holds `[0, 1, 0]`.

- **Mean** means average. Add and divide by three to get about 0.33.
- **Median** means the middle value after sorting. In `[0, 0, 1]` it’s 0.

Move from start 3 to 4. Watch what happens at the stripe edge.

:::interactive{type="picture" id="m1-view-4"}
:::

The median jumps from 0 to 1. The mean blurs the edge. OpenCV’s `cv2.blur(image, (3, 1))` also averages three horizontal pixels. For `[6, 96, 6]` it gives `108 / 3 = 36`.

A **weighted mean** counts some pixels more often. Counting the centre twice gives `(6 + 96 + 96 + 6) / 4 = 51`.

## Repeating stripes

How can the robot tell a row of evenly spaced stripes from a single scratch? Count how often the pattern repeats.

One **cycle** runs from the start of a bright stripe to the start of the next. Suppose a row has 16 columns. If each cycle takes 8 columns, the row fits `16 / 8 = 2` cycles.

The number of cycles across this row is its **frequency**. A **Fourier transform** checks the strength of different frequencies. Here, a peak at bin 2 means a strong pattern that repeats twice.

Which spacing fits four cycles? Choose a card to check.

:::interactive{type="explore" id="m1-view-5"}
:::

Four columns per cycle gives four cycles. Halve the spacing again and the pattern repeats eight times.

## Details at different scales

The robot needs a small preview of the dock. What might disappear when the picture shrinks?

First smooth the picture by averaging nearby pixels. Then keep every other column and row. This is **subsampling**. Smoothing first helps prevent narrow stripes from looking like wide ones. Repeat both steps on each preview to build an image **pyramid**.

A simple **wavelet** calculation keeps two numbers for each pair of pixels. The average shows overall brightness. Half the difference records detail. Compare a scratch with the inside of a shadow. Can the average alone tell them apart?

:::interactive{type="compare" id="m1-view-6"}
:::

```python trace
for pair in [[30, 50], [40, 40]]:
    a, b = pair
    print((a+b)/2, (a-b)/2)
```

Both averages are 40. Only the scratch has detail. Add its detail of −10 to 40 to recover 30. Subtract it to recover 50.

## One correction for both stripes

The camera reads 30 and 60. The clean stripes should read 34 and 68. We can add just one offset to both readings.

Try adding 6. The first stripe reaches 36, which is 2 too bright. The second reaches 66, which is 2 too dark. Each miss counts. The **total error** is `2 + 2 = 4`. Python’s `abs` gives this distance even for a negative difference.

Try every offset from 0 to 10. Which settings give the lowest total error?

:::interactive{type="picture" id="m1-view-7"}
:::

Offsets 4 through 8 all score 4. Finding the best score across all allowed choices is **global optimization**.

:::interactive{type="check" id="m1-view-7-0"}
:::

- Check whether clipping hides the stripe.
- Use nearby pixels to spot a speck.
- Compare corrections by adding up all the misses.
