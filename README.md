# path-planning-validator

**Don’t just run your path-planning algorithm. Validate it.**

`path-planning-validator` is an interactive validation tool designed to rigorously assess the output of path-planning algorithms.

Your algorithm produced a path.  
But:

- Is it actually optimal?
- Is the cost computed correctly?
- Does a better alternative exist?
- Are discretization or interpolation errors affecting the result?

This project helps you answer those questions empirically.

---

## 🎯 Purpose

`path-planning-validator` provides an interactive environment where you can:

- Load a **cost map** (grid, raster, optionally georeferenced)
- Load a **computed path geometry** (LineString, polyline, etc.)
- Compute the true accumulated cost of that path
- Manually draw alternative paths
- Compare costs in real time
- Visually inspect local optimality issues

It is a debugging and validation tool for path-planning and routing algorithms.

---

## 🧠 Why This Exists

When developing path-planning algorithms (e.g. Dijkstra, A*, RRT*, custom heuristics):

- Visual inspection is often misleading.
- Cost accumulation may be implemented incorrectly.
- Heuristics may bias toward suboptimal solutions.
- Grid discretization may introduce artifacts.
- Interpolation across weighted cells may be inaccurate.

Traditional unit tests rarely detect these issues.

This tool provides an interactive validation layer between algorithm output and theoretical optimality.

---

## 🗺️ Supported Inputs

### 1️⃣ Cost Map

- 2D grid (matrix-based cost surface)
- Raster formats (e.g. GeoTIFF)
- Optional georeferencing (CRS-aware)
- Arbitrary cost semantics:
  - Time
  - Energy
  - Risk
  - Elevation penalty
  - Friction surface
  - Custom multi-layer cost aggregation

### 2️⃣ Path Geometry

- LineString / polyline
- Cartesian or geographic coordinates
- Direct output from your planner

---

## ⚙️ Core Features

- Interactive rendering of cost maps
- Overlay of computed path
- Accurate cost integration along the geometry
- Manual drawing of alternative routes
- Real-time cost comparison
- Visual highlighting of high-cost regions
- Support for georeferenced layers
- Precision control for sampling resolution along the path

---

## 🔍 Validation Capabilities

`path-planning-validator` helps you detect:

- Suboptimal solutions
- Incorrect heuristic behavior
- Cost integration errors
- Edge-case artifacts
- Discretization bias
- Grid-alignment artifacts
- Smoothing-induced cost distortions
- Geometry projection mismatches (CRS issues)

---

## 🧪 Typical Workflow

1. Run your path-planning algorithm.
2. Export:
   - The cost map
   - The resulting path geometry
3. Load both into `path-planning-validator`.
4. Inspect:
   - Total accumulated cost
   - Cost distribution along the path
5. Draw alternative candidate paths.
6. Compare costs.
7. Confirm optimality — or identify failure cases.

---

## 📦 Intended Users

This tool is designed for developers and researchers working in:

- Robotics
- Autonomous navigation
- GIS routing
- Mobility optimization
- Drone path planning
- Game AI navigation
- Operations research
- Spatial AI systems

---

## 🚀 Roadmap

Planned extensions:

- Automatic comparison between multiple candidate paths
- Batch validation mode
- Multi-objective cost validation
- Integration hooks for common planners
- Sensitivity analysis (cost perturbation testing)
- Statistical validation over randomized maps
- Optimality gap estimation

---

## 🧭 Philosophy

A path that "looks correct" is not evidence of optimality.

Validation requires:

- Independent cost recomputation
- Alternative exploration
- Visual + quantitative inspection

`path-planning-validator` is designed to provide that missing validation layer.

---

If you build path-planning algorithms, this project gives you something most pipelines lack:

**A way to prove your result is correct — not just assume it is.**
