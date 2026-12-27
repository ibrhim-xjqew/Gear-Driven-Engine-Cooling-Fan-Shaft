# Gear-driven engine cooling fan shaft

Large trucks cool their engines with a fan driven by the engine through a gear. The shaft in the middle carries all of that load. In this ME 301 (Machine Design) project at KFUPM, a teammate and I sized the shaft by hand, automated the design in Excel, modelled it in SolidWorks, and checked it with a stress simulation.

| The machine | The part we designed |
|:---:|:---:|
| <img src="images/fan-drive-assembly.png" width="330" alt="Fan drive assembly with a gear on one side and a fan hub on the other"> | <img src="images/shaft-cad-model.png" width="460" alt="CAD model of the stepped steel shaft"> |
| Gear-driven fan assembly (picture from the course project brief) | Our SolidWorks model of the shaft, 12.87 in (about 33 cm) long |

## Will it break?

No. The brief asked for a safety factor of at least 1.5, meaning the shaft can take 1.5 times its working load before it starts to yield. Our hand calculation gives 2.24 at the weakest point.

![Stress map of the loaded shaft](images/stress-von-mises.png)

Red marks the highest stress and blue the lowest. The hot spot is at the fan end, where the shaft is thinnest and carries the full twisting load. The bulge is exaggerated about 830 times so you can see it.

## How far does it move?

![Displacement map of the loaded shaft](images/displacement.png)

At most 0.0016 in (0.04 mm), less than the thickness of a sheet of paper.

## Results

| Check | Hand calculation | Simulation |
|---|---:|---:|
| Lowest safety factor against yielding | 2.24 | 4.28 |
| Lowest safety factor against fatigue | 3.15 | not run |
| Peak von Mises stress | 34.3 ksi | 17.98 ksi |
| Peak surface displacement | 0.001536 in | 0.001552 in |
| Total bearing reaction | 673.49 lbf | 673.49 lbf |

The two methods agree on displacement within 1% and on the location of the critical point. They disagree on peak stress because the simulation mesh is too coarse to resolve the sharp corner of the keyway, so we designed to the lower hand-calculated safety factor.

The workbook reports 2.70 for the same yielding check. It reduces the stress concentration factor for notch sensitivity (2.50), while the hand calculation uses the full value (3.0).

## Design details

<img src="images/shaft-dimensions.png" width="720" alt="Dimensioned drawing of the shaft with locations A to F marked">

- Load: 230 lbf radial and 633 lbf tangential on an 8 in gear, giving 2,532 lbf·in of torque
- Material: AISI 1045 cold-drawn steel
- Diameters D1 to D6: 1.25, 1.50, 2.00, 1.75, 1.625 and 1.50 in
- Simulation: SolidWorks Simulation 2025, linear static, about 64,000 elements

<details>
<summary>Bending, slope and deflection curves, and the simulation mesh</summary>

![Bending moment, slope and deflection along the shaft](images/bending-and-deflection.png)

![Simulation mesh](images/shaft-mesh.png)

</details>

## Files

- [Full report (PDF, handwritten)](report/gear-driven-engine-cooling-fan-shaft-report.pdf)
- [Design workbook (Excel)](calculations/shaft-design-formulation.xlsx): change the loads, material or safety factor and the shaft is re-checked
- [`cad/`](cad): SolidWorks part files. `ME301_Shaft_v2` is the one used in the simulation.
- [`figures/fea/`](figures/fea): plots from an earlier simulation setup (Model B in the report). Its forces did not balance, so the results above come from the corrected Model C.

My teammate's name and both student IDs have been removed from the public files.
