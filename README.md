# Computer Vision

Engineering beginners use small camera grids to guide a simulated campus robot. You build a Python docking report and test what happens when a cart crosses the view or the marker disappears.

**Outcome.** Build and test a Python program that corrects stereo frames, locates and tracks a marker, reconstructs the approach in 3D and identifies the dock from a new view.

| Module | Topics | Project steps |
|---|---|---|
| 1. Image formation and processing | Exposure, coordinates, filters and stripe patterns | Prepare the frames |
| 2. Object detection and classification | Edges, segmentation and shape tests | Locate the marker |
| 3. Feature-based alignment and motion estimation | Camera alignment, stereo and motion layers | Track the dock |
| 4. 3D reconstruction | Depth, point clouds and unknown space | Map the approach |
| 5. Image-based rendering and recognition | View synthesis, identity and evaluation | Identify the dock |

## For learners

Install KGPractica, paste this repository's address on the welcome screen and choose the latest release.

Allow about 45 hours across the five modules. You should know basic Python lists, loops and functions. All assessed code uses standard Python. The OpenCV walkthroughs use supplied results.

Keep main.py across project steps. Enter 0 for a clear approach, 1 for a missing marker or 2 for a moving object near another dock. Cases 3 through 7 isolate motion, missing range, a closer obstacle, unknown paint and a different dock, respectively. These cases use synthetic data for simulation only.

## For trainers

- Releases are Git tags such as `v1.0.0`. Learners keep their progress when they update.
- Answer keys and tests are part of this repository, because the app marks work offline. Use the checkpoints for practice, not for high-stakes marks.
- This repository must never contain a `submissions/` folder.
