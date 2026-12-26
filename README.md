![Title](title.png)

A 2D flood simulation of water pouring down Neretva Vallis into Jezero Crater (`18.38° N, 77.58° E`, the Perseverance landing site). It runs in Python on real 40 m/px USGS CTX elevation data using Martian gravity, then exports 3D meshes to ParaView for the render.

https://github.com/user-attachments/assets/e81cd7ff-2c84-4a8e-b19c-36b704b294a2

| Setup | Results (4 hr run) |
| :--- | :--- |
| Jezero Crater, Isidis Planitia (18.38° N, 77.58° E) | 241.7 min simulated (18,000 steps) |
| 756 × 798 grid at 40 m/px (USGS CTX DTM) | 304.2 km² flooded area |
| Mars gravity $g = 3.721\text{ m/s}^2$ (38% of Earth) | 3.53 km³ final basin volume |
| Manning $n = 0.04$, CFL = 0.4, $\theta = 0.9$ | 31.8 km east reach, 122.9 m max depth |

## The physics

Flood depth tops out around 120 m across a 30+ km basin, so 2D shallow water equations are a good fit. I used the local inertial version from Bates et al. (2010) with the flux weighting from de Almeida et al. (2012). Without that damping, the steep drop down the western crater wall blows up the math pretty quickly.

Water depth $h(x,y,t)$ updates at cell centers from face fluxes $(q_x, q_y)$ and a steady inflow $Q_{\text{in}}$ on a 400 m × 400 m patch inside Neretva Vallis:

$$\frac{\partial h}{\partial t} + \frac{\partial q_x}{\partial x} + \frac{\partial q_y}{\partial y} = Q_{\text{in}}$$

Face fluxes update with semi implicit Manning friction:

$$q_{i+1/2}^{t+\Delta t} = \frac{\tilde{q}_{i+1/2}^{t} - g \, h_{\text{flow}} \, \Delta t \, \frac{\partial \eta}{\partial x}}{1 + g \, \Delta t \, n^2 \frac{\vert{}\tilde{q}_{i+1/2}^{t}\vert{}}{h_{\text{flow}}^{7/3}}}$$

Here $\eta = z + h$ is the water surface height, $h_{\text{flow}} = \max(\eta_i, \eta_{i+1}) - \max(z_i, z_{i+1})$ is the flow depth between neighboring cells, and $\tilde{q} = \theta q_{i+1/2} + \frac{1-\theta}{2}(q_{i-1/2} + q_{i+3/2})$ smooths out checkerboard spikes on steep slopes.

Time steps adjust automatically using the CFL condition:

$$\Delta t = \text{CFL} \cdot \frac{\min(\Delta x, \Delta y)}{\sqrt{g \, h_{\max}}}$$

Since Martian gravity is only 38% of Earth's, gravity wave speed $\sqrt{gh}$ is about 62% of what you'd get on Earth for the same depth and slope.

## Flood plots

![Jezero Crater Flood Analysis](jezero_flow_analysis.png)

## Files & how to run it

Install the packages and open the notebook:

```bash
pip install -r requirements.txt
```

* `jezero_lake_sim.ipynb` loads the DEM, steps the NumPy solver (west edge closed so water goes east, other three edges open), writes `.vts` meshes with PyVista, makes the plots, and stitches the final MP4.
* `jezero_ctx_dtm.tif` is the USGS elevation map, included here so the notebook works right away.
* `paraview_flow_hq/flow_metrics.csv` has all 300 logged frames so you can replot without rerunning the solver. The `.vts` meshes are gitignored since they take a few GB.

**ParaView notes:** 5x vertical exaggeration is baked straight into the `.vts` files so scene scaling stays at `(1, 1, 1)`. To avoid blocky cell edges along the shoreline, I used a scalar clip at `water_depth_m > 0.2`. `TemporalInterpolator` doubles the 300 solver frames into 600 PNGs, which get encoded at 30 fps (`libx264`, CRF 17) into `jezero_paleolake_40m_slomo.mp4`.

## A few caveats

This runs on modern Jezero topography, so the ancient delta is already sitting there and there is no sediment erosion or deposition coupled to the flow. Inflow is kept constant instead of using a decaying breach curve, and evaporation or ground seepage are left out over the 4 hour window.

On the numerical side, clamping negative depths (`h = max(h + dh, 0)`) without a donor cell flux limiter adds artificial water mass on steep canyon walls, so the final basin volume (3.53 km³) ends up higher than the ~1.39 km³ injected at the inlet. Face speeds are also capped at a fixed 15 m/s instead of a local Froude limit ($\sqrt{gh}$), which allows localized supercritical flow down the western rim. Finally, the 3D video stretches elevation 5x vertically so the channels are easy to see, while all equations and graphs use true unscaled heights.

## Data & refs

* USGS Astrogeology Science Center, Mars 2020 TRN CTX DTM Mosaic (`jezero_ctx_dtm.tif`)
* Bates et al. (2010), *Journal of Hydrology*, 387(1/2), 33 to 45
* de Almeida et al. (2012), *Water Resources Research*, 48(5)
