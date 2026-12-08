# 3D Ground-Penetrating Radar B-Scan

This gprMax model sets up a 3D finite-difference time-domain (FDTD) simulation of a ground-penetrating radar scan over a conducting cylinder buried in homogeneous soil. A transmitter and receiver move together along the x-axis. The recorded electric-field traces form a B-scan, a plot of return time versus scan position.

## Model parameters

| Parameter | Input setting |
| --- | --- |
| Domain (x × y × z) | 0.60 × 0.30 × 0.60 m |
| Grid and recording window | 2 mm cubic cells, 30 ns per trace |
| Soil | Surface at y = 0.170 m, relative permittivity 4, conductivity 0.001 S/m |
| Target | Perfect electric conductor (PEC) cylinder, 25 mm radius, axis along x at y = 0.080 m and z = 0.200 m |
| Target depth | 90 mm to the axis and 65 mm to the top of the cylinder |
| Transmitter | z-polarized Hertzian dipole driven by a 1.5 GHz Ricker pulse |
| Acquisition | 60 mm Tx–Rx offset, 2 mm steps along +x, nominally 25 mm above the soil |

## Run the simulation

Install [gprMax v4](https://docs.gprmax.org/en/latest/inc_README.html) in your Python environment. From the root of this repo, run a single trace first to check the setup:

```sh
python -m gprMax model/B-Scan.in
```

Then run a B-scan and plot the z-component of the receiver electric field:

```sh
python -m gprMax model/B-Scan.in -n 101
python -m gprMax.toolboxes.Utilities.outputfiles_merge model/B-Scan
python -m gprMax.toolboxes.Plotting.plot_Bscan model/B-Scan_merged.h5 Ez
```

With 101 traces, the scan covers 100 steps and 0.20 m of travel. The transmitter runs from x = 0.10 to 0.30 m and the receiver from x = 0.16 to 0.36 m. A 3D run at this resolution can take substantial compute time. Use a smaller multi-trace run for a quick check. Move older numbered output files aside before rerunning with a different trace count so the merge uses only the intended traces. See the [gprMax B-scan example](https://github.com/gprMax/gprMax/blob/master/docs/source/examples_simple_2D.rst#b-scan-from-a-metal-cylinder) for the run-and-merge workflow.

## Results

See [results/README.md](results/README.md) for the plot location and caption guidance.

<!-- Add the plot when available: ![Simulated Ez B-scan](results/b-scan-ez.png) -->

The scan runs **parallel to the cylinder axis** at the same z coordinate. Over the interior of the model, the target distance changes little along the scan, so a target-related arrival could stay at roughly constant time. A textbook hyperbola is more typical when crossing a cylinder perpendicular to its axis or passing a localized target. Direct coupling and the soil-surface reflection can also produce arrivals. Comparing with a soil-only run helps isolate the cylinder response. The cylinder reaches the x-domain faces, so boundary effects should be considered when interpreting the image.

## Repository contents

- [model/B-Scan.in](model/B-Scan.in) — original gprMax input model.
- [results/](results/) — place for exported simulation figures and acquisition details.
