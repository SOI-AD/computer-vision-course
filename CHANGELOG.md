# Changelog

## 1.0.0

- Image formation and processing. The report prints two corrected brightness grids and the number of clipped samples.
- Object detection and classification. Each frame gains a binary mask and a marker bounding box or a missing marker warning.
- Feature-based alignment and motion estimation. The report adds matched marker corners, horizontal stereo disparities and a separate moving region flag from successive left frames.
- 3D reconstruction. The report lists visible 3D points in metres, unknown samples and the nearest measured obstacle ahead of the dock.
- Image-based rendering and recognition. The final report adds a text preview, a dock identity or unknown label, a decision to wait or approach in simulation and held-out error counts.
