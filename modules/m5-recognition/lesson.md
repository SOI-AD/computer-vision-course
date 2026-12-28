# Image-based rendering and recognition

## Behind the cart

A cart hides part of the dock in the left camera. You will build a preview from a new position and decide whether the robot can identify its dock. View interpolation estimates an image between recorded viewpoints. Move the virtual camera right and a nearby cart appears to shift left faster than the distant stripe.

The drawing shows the resulting image above a camera rail. Compare the cart with the yellow paint. Track their positions separately before deciding what is visible.

:::interactive{type="picture" id="m5-view-1"}
:::

```python trace
for move in [0, 3, 6]:
    print(375-30*move, 375-15*move)
```

The nearer opaque surface wins wherever both land on the same ray. A newly revealed stripe needs evidence from another view.

## One pixel, two depths

A layered depth image keeps several samples along a ray, including measured background behind a foreground object. When the camera moves, project each layer separately. Subtract camera position from world X before applying the calibrated projection. Round down to assign a column if requested.

Slide the layers across the grid. The blue rear samples move one cell per step and orange foreground samples move two. Which columns gain a rear sample when the foreground leaves? Try the depth comparison in the trace.

:::interactive{type="picture" id="m5-view-2"}
:::

```python trace
best = None
for z in [7, 3, 5]:
    if best is None or z < best:
        best = z
    print(best)
```

A nearer measurement replaces a farther one at a collision. A location with no projected sample remains a gap, even when a neighbouring colour seems likely.

## Borrow a ray

How can a camera show a view it never recorded? A light field records light rays indexed by position and direction. A Lumigraph uses sampled rays and can use approximate scene geometry to guide their selection. Choose nearby rays that see the same surface before combining readings.

Suppose the requested direction is one quarter of the way from one recorded ray to another. Which one should carry more weight? Compare the angle choices and trace the weighted sum for two readings.

:::interactive{type="explore" id="m5-view-3"}
:::

```python trace
a, b = 40, 80
for angle in [2, 4, 8]:
    w = angle / 8
    print((1-w)*a + w*b)
```

The nearer direction contributes three quarters here. Blending through an occlusion, where one object hides another, would produce a ghost edge.

## Reflections in motion

A polished panel on the robot reflects the moving workshop door. Video rendering can borrow a patch from a nearby frame after alignment. A reflection may still change when the surroundings change. An environment matte records how surrounding regions contribute to the foreground appearance.

Imagine a panel that keeps a fixed contribution of 30 and adds half the brightness of one reflected patch. Swap the background between two frames. Which part of the panel needs updating? Trace the two contributions.

:::interactive{type="compare" id="m5-view-4"}
:::

```python trace
for background in [20, 100]:
    print(30 + background/2)
```

The panel outline stays aligned while its reflection brightens. Copying the old patch intact would show the previous door in the new frame.

## Which dock is it?

The robot sees a dock beside a charging cable. Detection locates an object. Category recognition names its kind. Instance recognition identifies a particular object by comparing it with stored examples called templates. Context such as the cable suggests a dock but cannot prove which one.

For a partial view compare only measured pixels. Use the sum of absolute differences as a score. Pick the lowest error and reject matches outside an allowed limit. What should happen if every sample is missing? Sort these claims, including a fictional face icon, then inspect the trace.

:::interactive{type="sort" id="m5-view-5"}
:::

```python trace
view = [None, 14]
errors = []
for i in range(2):
    if view[i] is not None:
        errors.append(abs(view[i]-[9, 11][i]))
print(errors)
```

No visible evidence means unknown. The same distinction separates locating a drawn face from matching its identity in a gallery.

## Which model helps?

Three tools offer to repair the dock preview. A convolutional neural network, or CNN, applies learned local filters to produce a feature map of responses. A Transformer uses attention weights to combine information from different patches. A generative model can propose plausible missing paint.

Which output helps locate an edge? Which links distant patches? Follow the supplied results and identify the proposed pixel that must stay outside the measured mask. No training is needed for this comparison.

:::interactive{type="walkthrough" id="m5-view-6"}
:::

```python trace
measured = [120, None, 90]
for value in measured:
    if value is None:
        print("gap")
    else:
        print(value)
```

The generated value can make a preview easier to read. Keep its status visible so an invented stripe cannot certify a dock identity.

## A fair test

Adjacent video frames often share nearly identical paint and lighting. Leakage happens when related test examples influence training. Reserve entire recording runs before choosing templates or thresholds. Use a database that records the run and true identity for each observation.

Move a strip between trays. In this illustration three related frames all pass while only two of three independent frames pass. Which score better estimates performance on another journey? Count false accepts of the assigned dock separately from missed arrivals.

:::interactive{type="picture" id="m5-view-7"}
:::

```python trace
false = missed = 0
for real, predicted in [(1, 0), (0, 1), (1, 1)]:
    false += int(real == 0 and predicted == 1)
    missed += int(real == 1 and predicted == 0)
print(false, missed)
```

:::interactive{type="check" id="m5-view-7-0"}
:::

The higher score uses related frames and can mislead.

- Render only supported measurements.
- Reject uncertain identities.
- Evaluate on independent recordings.
