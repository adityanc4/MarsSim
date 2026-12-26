# Jezero Crater Paleolake & Delta Hydrology Simulation

A 2D local-inertial shallow-water simulation of ancient megaflood inflow through **Neretva Vallis** into **Jezero Crater** (NASA Mars 2020 *Perseverance* landing site), solved on 40 m/px USGS CTX elevation data under Martian gravity and rendered in 3D with ParaView.

<!-- After pushing to GitHub, edit README.md on the web and drag-and-drop jezero_paleolake_40m_slomo.mp4 here to embed a playable video -->

## Simulation Highlights
* **Terrain:** USGS Mars 2020 CTX DTM Mosaic (`40 m/px`, `756 × 798` grid)
* **Physical Constants:** Martian gravity $g = 3.721\text{ m/s}^2$, Manning roughness $n = 0.04\text{ s/m}^{1/3}$
* **Simulated Duration:** `241.7 min` (~4.0 hours across `18,000` adaptive CFL steps)
* **Peak Wetted Area:** `304.2 km²`
* **Total Water Volume:** `3.53 km³`
* **Eastward Flood Reach:** `31.8 km` (full west-to-east crossing across the western delta fan into the crater floor)
* **Peak Basin Depth:** `122.9 m`

---

## How the Physics Works

Because flood depth ($h \sim 10^1\text{–}10^2\text{ m}$) is orders of magnitude smaller than the horizontal basin scale ($L \sim 30\text{ km}$), overland flow is governed by the **2D Shallow-Water Equations**. This solver implements the **local-inertial formulation** of Bates et al. (2010) with de Almeida et al. (2012) spatial flux damping to stay numerically stable across steep Martian crater rims:

1. **Mass Conservation (Continuity):**
   $$\frac{\partial h}{\partial t} + \frac{\partial q_x}{\partial x} + \frac{\partial q_y}{\partial y} = Q_{\text{in}}$$
   where $h(x,y,t)$ is water depth, $(q_x, q_y)$ are unit-width discharges ($\text{m}^2/\text{s}$), and $Q_{\text{in}}$ injects inflow across a `400 m × 400 m` patch inside Neretva Vallis.

2. **Momentum Update (Semi-Implicit Friction + Stabilization):**
   $$q_{i+1/2}^{t+\Delta t} = \frac{\tilde{q}_{i+1/2}^{t} - g \, h_{\text{flow}} \, \Delta t \, \frac{\partial \eta}{\partial x}}{1 + g \, \Delta t \, n^2 \frac{|\tilde{q}_{i+1/2}^{t}|}{h_{\text{flow}}^{7/3}}}$$
   where $\eta = z + h$ is the water surface elevation, $h_{\text{flow}} = \max(\eta_i, \eta_{i+1}) - \max(z_i, z_{i+1})$ is the face flow depth, and $\tilde{q} = \theta q_{i+1/2} + \frac{1-\theta}{2}(q_{i-1/2} + q_{i+3/2})$ with $\theta = 0.9$ suppresses checkerboard oscillations on steep slopes.

3. **Adaptive Time-Stepping (CFL Condition):**
   $$\Delta t = \text{CFL} \cdot \frac{\min(\Delta x, \Delta y)}{\sqrt{g \, h_{\max}}}, \quad \text{CFL} = 0.4$$
   Lower Martian gravity (~38% of Earth's) reduces gravity-wave celerity $\sqrt{gh}$, altering flood propagation speed relative to terrestrial basins of the same slope.

---

## How the Code Works

Everything runs sequentially inside `jezero_lake_sim.ipynb`:
1. **DEM Ingestion (`rasterio` + `numpy`):** Loads `jezero_ctx_dtm.tif`, downsamples to `40 m/px`, masks `nodata` borders, and orients the grid north-up (`+Y`).
2. **Staggered-Grid Solver:** Vectorized NumPy time-stepping with depth $h$ at cell centers and fluxes $(q_x, q_y)$ at cell faces. North, South, and East edges are open outflow boundaries; the West rim remains closed to channel discharge eastward into the crater.
3. **3D Mesh Export (`pyvista`):** Saves the static terrain (`flow_terrain.vts`) and 300 water surface frames (`flow_XXXX.vts`) with `5×` vertical exaggeration, along with per-frame telemetry in `paraview_flow_hq/flow_metrics.csv`.
4. **3D Rendering & Encoding (`ParaView` + `imageio`):** Scalar depth clipping (`water_depth_m > 0.2 m`) produces smooth shorelines; `TemporalInterpolator` expands `300 → 600` frames for slow-motion playback encoded to `jezero_paleolake_40m_slomo.mp4` (`libx264`, `crf 17`).

---

## Hydraulic Telemetry

![Jezero Crater Flood Analysis](jezero_flow_analysis.png)

## Quick Start
```bash
pip install -r requirements.txt