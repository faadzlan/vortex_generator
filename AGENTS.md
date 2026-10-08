# Project Guidelines - Vortex Line Visualization

## Purpose
This repository is used to visualize vortex lines from an OpenFOAM simulation of a vortex generator using ParaView.

## Code and Data Management
1. **Simulation Data**: Do NOT commit large time-step directories of the OpenFOAM simulation to version control. Only configuration files (`system/`, `constant/`), custom scripts, and ParaView state files (`.pvsm`) should be tracked.
2. **Path Portability**: When saving ParaView state files (`.pvsm`), ensure that file paths are saved relative to the directory or case file, so that the visualization pipeline can be loaded on other machines or in different paths.
3. **Naming Conventions**:
   - Save screenshots of the visualization under `images/` or `visualizations/`.
   - The main ParaView state file for this case is saved in the workspace root as `vortex_generator_visualisation.pvsm`.
4. **Documentation**:
   - Maintain the case properties record in `documentation/simulation_properties.md`.
   - Add step-by-step guides for custom visualization procedures in `documentation/vortex_visualization_guide.org`.

## ParaView Visualization Steps

1. **Load OpenFOAM Case**: Create and load a dummy `.foam` file (e.g., `case.foam`) in ParaView. Select velocity `U` and pressure `p` fields.
2. **Compute Gradients & Vorticity/Q-Criterion**:
   - Apply the **Gradient Of Unstructured Dataset** filter to the velocity field `U`.
   - Check the options to compute Vorticity and Q-Criterion (or compute them using the **Calculator** filter if needed).
3. **Generate the Vortex Filament (Core Line)**:
   - *Option A (Parallel Vectors)*: Use the **Vortex Cores** filter (Filters -> Fluid Dynamics -> Vortex Cores). Set the Velocity Array to `U` and Vorticity Array to `Vorticity`. This automatically extracts the line representing the center of rotation.
   - *Option B (Targeted Streamline)*: Place a **Stream Tracer** with its seed point exactly at the vortex generator's tip/onset location where the core initiates. Since the core has minimal transverse velocity, this single streamline will trace the central filament.
   - *Option C (Isosurface Tube)*: Apply a **Contour** filter on `Q-Criterion` (with a high threshold) to isolate the tight tubular region of the core.
4. **Generate the Wrapper Spiral Streamlines**:
   - Create a second **Stream Tracer** filter.
   - Configure the seed source as a **Point Cloud** or **High Resolution Line Source** positioned in a ring or rake slightly offset from the vortex core center.
   - This ensures the tracer captures the swirl velocity component, wrapping streamlines around the central filament.
5. **Aesthetics & Styling**:
   - **Filament**: Apply the **Tube** filter to the vortex filament from Step 3. Set a moderate radius and color it with a solid color (e.g., bright orange/red) or solid colormap to make it look like a distinct core thread.
   - **Spirals**: Apply the **Tube** filter with a very small radius (or keep as thin lines) to the wrapper streamlines from Step 4. Color them by velocity magnitude `U` or helicity to show rotation direction and flow speed.
   - **Vortex Generator Geometry**: Set the opacity of the solid boundary surfaces (the delta wing or fins) to `0.3`–`0.5` so the internal/underlying vortex structures are visible.
6. **Export**: Save the ParaView state file (`.pvsm`) and export screenshots (1920x1080, transparent background) to the `images/` or `visualizations/` folder.

