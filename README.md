# 2D LiDAR SLAM Pipeline

A complete 2D LiDAR Simultaneous Localization and Mapping (SLAM) framework built within **MATLAB 2026a** using native robotics toolboxes. The pipeline processes raw structural sensor data, resolves geometric inconsistencies, tracks robot odometry, establishes loop closure constraints, and minimizes tracking drift via Pose Graph Optimization (PGO) to generate a high-resolution 2D occupancy grid map.

---

---

##Features & Pipeline Architecture

1. **Robust Dataset Ingestion:** Automatically extracts dataset layouts dynamically without hardcoded variables, handling sequential sensor streams smoothly.
2. **LiDAR Preprocessing & Filtering:** Normalizes coordinates into a standard right-handed Cartesian layout and filters out extreme noise, invalid reflections (`Inf`/`NaN`), and internal vehicle chassis interference.
3. **Front-End Odometry Tracking:** Estimates relative translation $(\Delta x, \Delta y)$ and rotation $(\Delta\theta)$ between successive frames to construct a running path trajectory.
4. **Back-End Loop Closure & Tuning:** Monitors historical positions to detect loop closure events, utilizing strict geometric thresholds to prevent false positives in symmetrical environments.
5. **Pose Graph Optimization (PGO):** Executes batch optimization routines across the trajectory graph to eliminate accumulated dead-reckoning drift.
6. **2D Occupancy Grid Generation:** Compiles clean spatial structures into a fine probabilistic grid utilizing ray-tracing execution routines.

---

## Key Parameter Configurations

The pipeline's accuracy relies on highly optimized parameters tuned to minimize spatial artifacts:

* **Grid Resolution:** `30 cells/meter` (yielding a discrete cell resolution of roughly $3.33\text{ cm} \times 3.33\text{ cm}$)
* **LiDAR Range Constraints:** `0.0m` (min) to `8.0m` (max) to drop near-field chassis reflections and high-error long-range vectors.
* **Loop Closure Threshold:** `360` (strict filter matching to avoid "ghost" closures in symmetrical corridors).
* **Loop Closure Search Radius:** `8.0 meters` around the current pose estimate.
* **Optimization Interval:** `10 steps` for incremental error correction during runtime.
