# 3D reconstruction

## Can the robot reach the dock?

A dark shape stretches across the path to the dock. Is the robot seeing a raised block or a patch of paint? You will recover distances and mark parts of the approach that remain unseen. Shape from X means inferring geometry from a cue such as shading, motion or stereo.

Imagine a narrow lamp above a block of fixed height. The ray passing the top corner sets the far end of the shadow. Move the lamp sideways and compare the outline with the shadow.

:::interactive{type="picture" id="m4-view-1"}
:::

A long shadow can come from a low lighting angle. Without lighting information its length alone leaves the height uncertain.

## From shift to metres

With parallel calibrated cameras the robot can measure distance to the dock. Depth Z is distance forward along the optical axis. Multiply focal length in pixels by baseline in metres and divide by positive disparity in pixels. Convert a baseline given in millimetres by dividing by one thousand first.

Use a focal length of 60 pixels and a baseline of 0.2 metres. Try disparities of two and three, then five and six. Which one-pixel change makes the larger difference in depth?

:::interactive{type="picture" id="m4-view-2"}
:::

The first pair gives six and four metres. The second gives 2.4 and two. Distant estimates are more sensitive to pixel errors.

## Send out a pulse

A pulse sensor provides a second measurement of the central dock point. Active ranging sends out a signal and measures its return. Range follows the ray, so compare it directly with forward depth here only because the target is on the central axis.

Use a simulated signal travelling 0.3 metres per nanosecond. A nanosecond is one billionth of a second. The echo takes twenty nanoseconds to return. Will its range agree with a stereo depth of three metres? Step through the calculation.

:::interactive{type="walkthrough" id="m4-view-3"}
:::

The pulse travels six metres in total. Dividing the trip into two equal legs gives three metres to the target.

## A cloud of points

To map the path, turn each depth sample into a point in space. A point cloud is a collection of those positions. Subtract the centre column and row from the sample coordinates. Multiply each offset by depth divided by focal length to obtain horizontal X and downward Y. Keep depth as Z.

Here the centre is (3, 2), focal length is four pixels and depth is two metres. Move the sample down the grid. Which way does the point move in the side view?

:::interactive{type="picture" id="m4-view-4"}
:::

The side view plots forward distance horizontally and Y vertically. Changing column alone changes X, which this view hides.

## Connect or fill?

A gap in the dock scan might hide a wheel. A mesh describes a surface with connected faces, often triangles. Joining samples across an unseen gap can invent a surface. A voxel is a small volume cell. An occupancy grid of these cells can retain an explicit unknown state.

Compare five cells with observations only at the ends. Which representation tells you how many cells still need inspection? Run the trace to see why a second observation at the same location adds no coverage.

:::interactive{type="compare" id="m4-view-5"}
:::

```python trace
cells = ["?"] * 5
for i, z in [(0, 4), (4, 2), (0, 5)]:
    if z < 3:
        cells[i] = "#"
    elif cells[i] == "?":
        cells[i] = "."
    else:
        print("repeat")
print(cells.count("?"))
```

Three cells remain unknown. A clear observation describes only the region the sensor actually checked.

## Fit a known shape

The robot expects a flat dock face parallel to its camera. Model-based reconstruction uses an assumed shape to interpret incomplete data. Here the model is a plane at constant depth. A sample closer than that plane may indicate an obstacle protruding into the path.

Three trusted marks lie at depth eight. A fourth point lies at depth five. Which point should you keep out of the dock fit? Move that point onto the face and watch the fitted line change.

:::interactive{type="points" id="m4-view-6"}
:::

A fit using every point can tilt towards an obstacle. Estimate the dock from reliable marks before comparing approach depths with it.

## Colour or shadow?

A dark tile on the recovered dock might be shaded. A texture map stores appearance at surface locations. Project measured faces into a photograph, check which faces are visible, then copy their colours. Albedo describes the fraction of incoming light a surface reflects in a simplified diffuse model.

Here intensity equals albedo times illumination, without clipping. Slide the lamp between tiles. Divide each reading by its own positive illumination to estimate reflectance. Do the tiles still differ?

:::interactive{type="picture" id="m4-view-7"}
:::

:::interactive{type="check" id="m4-view-7-0"}
:::

Both corrected values are 0.6. This model ignores reflections from shiny surfaces.

- Convert calibration to metres.
- Preserve unseen cells.
- Separate lighting from surface colour.
