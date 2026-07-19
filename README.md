# Pressure Vessel FEA — Coupled Thermal-Structural Analysis

Coupled steady-state thermal + static structural finite element analysis of a horizontal, saddle-supported pressure vessel with top-mounted nozzles, solved in **ANSYS Workbench 2022 R1**.

**Author:** Aayushi Singh — Department of Mechanical Engineering, Motilal Nehru National Institute of Technology (MNNIT), Allahabad

---

## Overview

The vessel (cylindrical shell, domed end caps, two saddle brackets, two top nozzles) was analysed for combined:

- **Internal pressure** (ramped 0 → 2 Pa)
- **Self-weight** (standard Earth gravity, −Y)
- **Fixed supports** at the saddle brackets
- **Steady-state thermal load**, one-way coupled into the structural solve as an imported temperature body load

Material: ANSYS **Structural Steel** (linear elastic, isotropic) — density 7850 kg/m³, E = 200 GPa, ν = 0.30, yield strength 250 MPa, thermal conductivity 60.5 W/m·K.

## Repository Contents

| File | Description |
|---|---|
| `pressure_vessel.wbpj` | ANSYS Workbench project file (geometry, mesh, setup, solution) |
| `filestl.stl` | Exported vessel geometry (STL) |
| `Screenshot_*.png` | Raw Workbench screenshots — material data, geometry, boundary conditions, and contour results |
| `Pressure_Vessel_FEA_Report_Aayushi_Singh.docx` | Full write-up: methodology, governing equations (with numerical values matched to the solved results), results, and discussion |

## Key Results

| Output | Minimum | Maximum | Average | Unit |
|---|---|---|---|---|
| Total deformation | 0 | 2.346 × 10⁻³ | 7.204 × 10⁻⁴ | m |
| Equivalent (von-Mises) stress | 13 107 (0.013) | 5.7055 × 10⁸ (570.55) | 1.4778 × 10⁷ (14.78) | Pa (MPa) |
| Max. principal elastic strain | −7.272 × 10⁻⁵ | 1.594 × 10⁻³ | 4.758 × 10⁻⁵ | m/m |
| Steady-state temperature | 28.94 | 100.06 | 77.86 | °C |
| Total heat flux | 25.18 | 88 961 | 3885.6 | W/m² |

**Factor of safety:** ≈ 16.9 against the bulk/average stress; ≈ 0.44 against the localized peak stress — the peak is discussed in the report as a likely mesh-dependent stress singularity at the saddle-bracket junction rather than genuine bulk failure (see Section 4 of the report).

## Method Summary

1. Geometry imported into ANSYS Design Modeler from the CAD/STL export.
2. Structural Steel assigned via Engineering Data.
3. Meshed with solid, quadratic (10-node) tetrahedral elements.
4. Steady-State Thermal system solved and linked into a Static Structural system as an imported temperature load.
5. Structural loads applied: fixed support (saddle brackets), standard Earth gravity, internal pressure.
6. Post-processed for total deformation, equivalent stress, maximum principal elastic strain, temperature, and total heat flux.

## Limitations / Future Work

- Only a single mesh density was solved — a formal mesh-convergence study (several progressively refined meshes) is recommended to confirm whether the peak stress converges or reflects a true geometric singularity.
- A fillet radius at the saddle-bracket-to-shell junction would likely remove the artificial stress concentration.
- Exact thermal boundary condition values (surface temperature / convection coefficients) are set in `pressure_vessel.wbpj` and not separately re-listed in the report.
- No fatigue, transient, non-linear-material, or ASME Section VIII code-compliance check was performed — results are simulation-based only.

## Tools

- ANSYS Workbench 2022 R1 (Steady-State Thermal, Static Structural)
- SolidWorks / STL export for geometry

## License

For personal and academic reference use.
