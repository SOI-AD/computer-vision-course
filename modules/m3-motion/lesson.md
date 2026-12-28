# Feature-based alignment and motion estimation

## A moving floor?

The robot turns towards the dock. In the next photo, both a floor bolt and a cart wheel have moved across the image. Did the cart move across the floor?

A **feature** is a detail you can find again in the next frame, like the bolt. You'll use fixed features to line up two frames and spot motion the camera turn can't explain.

Look down at the yellow bolt. The blue line shows where the camera points. The orange dot shows where the bolt appears in the image. Set the turn to 0 degrees, then try 15.

:::interactive{type="picture" id="m3-view-1"}
:::

The orange dot slides left while the bolt stays put. That makes the bolt a useful reference for checking the cart.

## Fit the corners

The robot found three dock corners. Each pair gives a column and a row. Can the translation that fits the first corner predict where the other two will land?

Add 2 to each column and 1 to each row. The first corner goes from (2, 2) to (4, 3). Where will (4, 2) and (6, 2) land?

:::interactive{type="points" id="m3-view-2"}
:::

The predictions (6, 3) and (8, 3) match too. A quarter turn before the slide would make the row vertical.

A **residual** is the measured value minus the prediction. Try two less accurate predictions. Which misses by more?

```python trace
cost = 0
for predicted, seen in [(4, 5), (8, 6)]:
    error = seen - predicted
    cost += error ** 2
    print(cost)
```

The errors are 1 and −2. Squaring gives 1 and 4, so the running total prints 1 then 5. In 3D, include the squared depth error too.

## Inside or outside the camera?

The robot can slide sideways or zoom in. Both can change the column where a bolt appears.

**Pose** means where the camera is and which way it points. **Intrinsic calibration** tells us how the camera turns a direction into a pixel location.

Here the centre column is 100. The bolt is 2 units to the right and 4 units ahead. The focal length controls magnification. At 40 pixels, the bolt appears at column `100 + 40 * 2 / 4 = 120`.

Set Position to 1. The bolt is now only 1 unit to the right. Then set Focal pixels to 80.

:::interactive{type="picture" id="m3-view-3"}
:::

The column drops to 110, then returns to 120. Only the first change moved the camera along the rail.

## Two rays to one point

Both cameras photograph the dock at the same instant. Their images are lined up so the same corner appears on the same row. This is called **rectification**.

The corner appears in column 20 on the left and 15 on the right. The difference, called **disparity**, is `20 - 15 = 5` pixels.

Each coloured line shows a possible direction to the corner. The distance between the cameras is the **baseline**. Using that distance and the two directions to locate the corner is called **triangulation**.

Move Right column from 15 to 18. Watch where the lines meet.

:::interactive{type="picture" id="m3-view-4"}
:::

Disparity falls from 5 to 2 and relative depth grows from 80 to 200. At zero disparity the lines would be parallel, so we couldn't report a distance.

## Structure from tracks

One dock corner disappears behind the cart. Can we predict its column?

A **track** lists the same corner's positions across frames. Two views from different positions can reveal the dock's shape. Without a known length, we may still be unsure of its size.

Here we use a simpler camera model with parallel viewing lines, called **orthographic projection**. Subtract each frame's average column to measure positions from the middle of the group.

**Factorization** splits these centred measurements into two parts, camera motion and object shape. Both parts are supplied below. Multiply matching entries and add them. What does the camera row (0, 1, 0) pick out?

:::interactive{type="walkthrough" id="m3-view-5"}
:::

Only the second entry survives. The corner is 4 columns right of the average, so its column is `9 + 4 = 13`.

## Refine the fit

The robot measured offsets of 20 and 10 pixels in its two cameras. Can we adjust the camera and bolt positions to predict both readings?

The cameras stay 1 unit apart on a rail. This fixed distance is a **constraint**. Each unit sideways counts as 10 pixels here.

Start with Landmark at 4 and Camera origin at 1. The left camera sees a gap of 3 units, so it predicts 30 pixels. The right predicts 20. Each misses by 10, giving a squared cost of `100 + 100 = 200`.

Move Landmark to 3. Then try Landmark at 4 and Camera origin at 2.

:::interactive{type="picture" id="m3-view-6"}
:::

Both settings give zero error because the gaps stay the same. Adjusting cameras and landmarks together to reduce these errors is called **bundle adjustment**.

## Motion in layers

Did the cart move? **Optical flow** uses arrows to show how image features shift between frames. Right is positive and left is negative.

Three floor marks shift right by 1, 2 and 3 pixels. The cart beside the middle mark shifts by 8.

A **parametric model** predicts shifts from a few numbers. Translation predicts 2 everywhere. A **linear spline** joins the three floor readings with straight lines. Which fits the floor better?

:::interactive{type="compare" id="m3-view-7"}
:::

The spline fits every mark. Both predict 2 in the middle. Allow 1 pixel of error either way. Which arrow needs a closer look?

```python trace
for observed in [2, 8]:
    error = observed - 2
    if abs(error) > 1:
        print("inspect")
    else:
        print("floor")
```

The cart's extra 6 pixels suggest a separate motion layer. A poor match can also cause a large error.

:::interactive{type="check" id="m3-view-7-0"}
:::

- Estimate the shared shift from fixed marks.
- Compare cameras for disparity and times for motion.
- Check large errors for moving objects or bad matches.
