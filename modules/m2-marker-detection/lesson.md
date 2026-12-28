# Object detection and classification

## Which patch is the dock?

The robot sees two bright things on the floor. One is the painted dock marker. The other is glare, a reflection from a lamp. How can you tell them apart?

One bright pixel could belong to either the marker or the glare. Look at the pattern around it. A **patch** is a small group of pixels you can inspect together.

Slide the orange window from 0 to 5. Read across the middle of the window. Count each switch from dark to bright or bright to dark. The picture calls these switches **transitions**.

:::interactive{type="picture" id="m2-view-1"}
:::

The reflection gives two switches. The two painted bars give four because of the dark gap. You can use that pattern to find the marker, then draw a box around it.

## From edges to lines

Each sharp change in brightness marks an **edge**. Read across a stripe from left to right.

| Pair of pixels | Change (second minus first) | Strength |
|---|---|---|
| 20 then 70 | 70 − 20 = 50 | 50 |
| 70 then 20 | 20 − 70 = −50 | 50 |

The sign tells you whether the image gets brighter or darker. Strength tells you how big the change is.

Do the edges in different rows line up? Each dot below marks an edge at a point `(x, y)`. Read the column first and the row second. On this diagonal, the row should be one more than the column.

:::interactive{type="points" id="m2-view-2"}
:::

At column 9, you need row 10. Move the dot from (9, 3) to (9, 10). Now one straight line passes through all four dots.

## A floor mask

Which pixels might be paint? Make a **mask**, a grid with a 1 for each selected pixel and a 0 everywhere else. Giving each pixel a label like this is called **segmentation**.

Try a brightness cutoff of 48. Choose only pixels **above** it. What happens to 48 itself?

Step through the example from OpenCV, an image processing library. It uses one row of pixels, `[34, 48, 61]`. Then follow the same comparison in Python. Here `int` turns `True` into 1 and `False` into 0.

:::interactive{type="walkthrough" id="m2-view-3"}
:::

```python trace
labels = []
for light in [34, 48, 61]:
    labels.append(int(light > 48))
print(labels)
```

Python prints `[0, 0, 1]`. OpenCV shows `[[0, 0, 1]]` because the image contains a list of rows. With a rule that includes the cutoff, the middle label would change to 1.

## Moving a boundary

The robot needs an outline around the paint. Imagine stretching a rubber band around it. If you stretch too far, you catch a reflection too.

An **active contour** is a loop that moves in small steps. Start with a rough loop. Try several nearby moves. Give each move a cost for missing the edge and another for sharp bends. Add the costs and take the move with the lowest total.

Drag the orange handle. Watch the number change when the loop reaches the yellow dot's centre.

:::interactive{type="picture" id="m2-view-4"}
:::

Now imagine the paint and glare are two separate white islands in a mask. How many outlines will OpenCV trace?

:::interactive{type="walkthrough" id="m2-view-4-0"}
:::

The moving loop can surround both objects. Tracing the separate islands gives two outlines, one for each object.

## Joining regions

Should two nearby patches count as one stripe? First measure the **spread**, the brightest reading minus the darkest. The **tolerance** is the largest spread you allow.

Split a patch if its spread is too large. To join two patches, test all their pixels together.

| Pixels | Spread |
|---|---|
| 40, 43 | 43 − 40 = 3 |
| 50, 51 | 51 − 50 = 1 |
| All four | 51 − 40 = 11 |

At a tolerance of 5, both patches pass on their own. Can you join them? Try each card, then trace the code.

:::interactive{type="explore" id="m2-view-5"}
:::

```python trace
block = [40, 43, 50, 51]
for limit in [2, 5, 11]:
    print(max(block)-min(block) <= limit)
```

The program prints `False`, `False`, then `True`. Only the last limit allows a spread of 11. This keeps two different shades apart at the smaller limits.

## Finding a peak

Which brightness values cluster together? Picture the readings 2, 4, 6 and 7 on a number line. Start at 3 and look up to 3 units in either direction. That includes 0 through 6.

**Mean shift** moves your starting point to the average of the nearby readings. Repeat to find a cluster of readings around a peak, also called a **mode**.

The chart shows the first three readings. Follow the horizontal axis. Try moving 2 to 3, then put it back. Which reading joins the group after the first step?

:::interactive{type="points" id="m2-view-6"}
:::

```python trace
centre = 3
for step in range(2):
    near = []
    for value in [2, 4, 6, 7]:
        if abs(value-centre) <= 3:
            near.append(value)
    centre = sum(near)/len(near)
    print(centre)
```

The first average is `4.0`. Now the window reaches 7, so all four readings count. Their average is `4.75`. Another step keeps the same four readings and gives the same result.

## Cutting a graph

Where should the robot separate paint from floor? The four dots are pixels. Together with their links they form a **graph**. Each number tells you the cost of cutting that link.

Move the red line between the middle dots. Lower scores win.

:::interactive{type="picture" id="m2-view-7"}
:::

**Normalized cut** compares the cut cost with the total at each side. Add the weights touching each dot to get 4, 5, 4 and 3. Cutting in the middle gives `1/9 + 1/7`, about 0.25.

**Label and boundary cost** charges 3 for each extra dot marked as paint. Only the first dot should be paint. The middle cut costs `1 + 3 = 4`. Cutting after the first dot also costs 4. They tie.

:::interactive{type="check" id="m2-view-7-0"}
:::

- Look for a gap between bright bars.
- Mark likely paint with a mask.
- Count each cut once when comparing masks.
