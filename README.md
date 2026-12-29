<div align="center">

# PolyFlux

**Independently Developed C++20 / MPI Distributed Polyhedral Finite-Volume CFD Solver**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](#public-status)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20MPI-0f766e.svg)](docs/architecture.md)
[![Method](https://img.shields.io/badge/method-Polyhedral%20FVM-0f766e.svg)](#core-capabilities)
[![Tests](https://img.shields.io/badge/CTest-233%2F233%20passed-16a34a.svg)](docs/benchmarks.md#1-build-matrix-and-regression-integrity-v134)
[![Version](https://img.shields.io/badge/version-v13.4-64748b.svg)](#architecture-overview)
[![Core Solver](https://img.shields.io/badge/core%20solver-proprietary%20(closed--source)-334155.svg)](#public-status)

</div>

<a id="public-status"></a>

> **Public Technical Showcase** — This repository presents the architecture, numerical methods, engineering benchmarks, and simulation gallery of **PolyFlux v13.4**. The solver core is proprietary. Neither the source code nor pre-built binaries are distributed through this repository.

---

PolyFlux is a distributed unstructured polyhedral finite-volume CFD solver written in C++20 and MPI. It supports arbitrary polyhedral and poly-hexcore meshes, steady and transient `4x4` pressure-velocity block-coupled solvers alongside segregated SIMPLE/PISO/PIMPLE schemes, rotating machinery (MRF, non-conformal AMI, rigid-body sliding mesh, mixing plane), multi-region conformal conjugate heat transfer (CHT) with solid-solid thermal contact resistance and Boussinesq buoyancy, and two-phase VOF.

[![Coolant paths over the 1.59M-cell liquid-cooled heat sink](assets/coolant-paths.webp)](assets/polyflux-cover.png)

For offline playback of all MP4 clips and full-resolution browsing of the simulation gallery, geometry/mesh plates, and verification curves, clone or download the full repository and open [`assets/index.html`](assets/index.html) locally in a browser.

---

## Core Capabilities

| Domain | Implemented Features | Scope Notes |
|---|---|---|
| Steady block-coupled (`steadyCoupled`) | `4x4` pressure-velocity block system with `CPR-AMG` / `Block-DILU` preconditioning, `FGMRES`, and mass-budget-driven adaptive inner tolerance | Supports laminar and `k-omega SST`, stationary conformal isothermal/thermal, MRF (implicit `3x3` Coriolis), and verified internal static `plane` / `coaxialCylinder` AMI |
| Transient block-coupled (`transientBlock`) | `4x4` block-coupled BDF2 / Euler time integration under `transientPimple` | Supports conformal domains and rigid-body rotating sliding meshes with dynamic GCL; single-phase isothermal scope |
| Segregated baseline solvers | `steadySimple` (with point coupling, pseudo-transient scaling, bad-cell pressure protection), `transientPiso`, `transientPimple` | Preserved with byte-exact regression checks across releases |
| Rotating machinery & interfaces | Frozen MRF, static non-conformal AMI (plane / coaxial cylinder), rigid-body sliding mesh (ALE + minimum-norm sparse GCL), axisymmetric mixing plane | Dynamic GCL and net AMI mass-flux errors reach `1e-16` to `1e-15` rounding levels |
| Heat transfer & multiphase | Multi-region conformal CHT (fluid-solid, solid-solid with finite contact resistance `R"`), fluid energy, Boussinesq buoyancy, two-phase VOF | Thermal block path covers stationary single-phase constant-property steady problems; moving/rotating CHT and radiation remain outside current scope |
| Turbulence & discretization | `k-omega SST` with `y+`-adaptive `Automatic` wall treatment, harmonic diffusivity interpolation, WLSQ gradients, Venkatakrishnan / Barth-Jespersen limiters, `linearUpwind` convection | Consistent treatment across viscous-sublayer and log-law wall spacing |
| Interoperability & restart | Native Fluent 22.1/22.2 ASCII `.msh`/`.cas` (XF) and HDF5 `.msh.h5`/`.cas.h5` (CFF) readers, `strict` / `stabilised` geometry admission, `CFDRST1` distributed binary checkpoints | Bit-exact suffix restart and cross-mode `warmStart` with control-state fingerprint checks |

---

## Architecture Overview

PolyFlux enforces a strict acyclic **L0-L12** dependency hierarchy:

```mermaid
flowchart LR
    L0["L0-L3<br/>Types, PolyMesh,<br/>Fields, LDU Matrix"] --> L4["L4-L6<br/>SIMPLE/PISO/PIMPLE,<br/>WLSQ, High-Order,<br/>k-omega SST"]
    L4 --> L7["L7<br/>MPI Mesh, Exchange,<br/>AMG & Krylov, VTK"]
    L7 --> L8["L8-L10<br/>MRF, Energy/CHT,<br/>Contact, VOF"]
    L8 --> L11["L11-L12<br/>XF/CFF Import,<br/>AMI/Sliding, 4x4 BSR<br/>CPR-AMG & FGMRES"]
```

The `v13.4` codebase comprises ~78.4k lines of core C++20 organized into 46 independently compilable public headers and 38 static libraries, with 233/233 CTest passing under `-Wall -Wextra -Werror`. Detailed layering, block-coupled solver workflow, contact conductance equations, and checkpoint invariants are documented in [`docs/architecture.md`](docs/architecture.md).

---

## Simulation Gallery

All figures and animations below are generated directly from saved PolyFlux solution fields. Shaded surface colors interpolate adjacent cell values at mesh vertices; cross-section plots interpolate within each material; streamlines and tracer particles are integrated from saved velocity fields.

### Liquid-Cooled Microchannel Heat Sink (1.59M Cells, Conformal CHT)

Steady coupled conjugate heat transfer across 1,586,921 orthogonal hexahedral cells (fluid + aluminum solid, `250 kW/m^2` base flux, `0.25 m/s` inlet at `300 K`). The plane scan sweeps `120 mm` along the channel length; solid regions are masked in grey on the speed plot.

![Cross-section scan through the liquid-cooled heat sink](assets/cooling-scan.webp)

Links: [Cover PNG](assets/polyflux-cover.png) | [Cover MP4](assets/coolant-paths.mp4) | [Transverse Section PNG](assets/liquid-cooling.png) | [Scan MP4](assets/cooling-scan.mp4)

Mesh generated by [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public): `1,176,678` coolant + `410,243` aluminum orthogonal hexahedral cells sharing `40,783` conformal interface faces.

<details>
<summary>Geometry & Conformal Hexahedral Mesh Details (PolyPrism)</summary>

![Liquid-cooled microchannel heat sink geometry and conformal hexahedral mesh](assets/mesh-microchannel-heat-sink.png)

</details>

### NREL Phase VI Wind Turbine (1.65M Cells, 3-AMI Sliding Mesh)

Unsteady 72-step full revolution (`5 deg/step`, `7 m/s` inflow, `~72 rpm`, `1,648,601` cells, three non-conformal AMI interfaces). Thrust and torque curves plot the recorded 72-step simulation history; blade colors display the `360 deg` pressure snapshot throughout the rotation.

![NREL Phase VI full revolution and recorded aerodynamic loads](assets/rotor-loads.webp)

![Comparison of steady MRF and 360-degree sliding-mesh axial velocity wake](assets/rotor-wake.png)

Links: [Turbine Loads PNG](assets/wind-turbine.png) | [Loads MP4](assets/rotor-loads.mp4) | [Wake Comparison PNG](assets/rotor-wake.png)

### Buoyancy-Driven Circulation and Mixed Convection

**Differentially Heated Cavity (`Ra = 1e6`)**: `96 x 96` cavity grid, wall-averaged `Nu = 8.8334`, with tracer advection rendered at `8x` simulated speed.

![Buoyancy-driven circulation in a differentially heated cavity](assets/buoyant-flow.webp)

**Mixed-Convection CHT Channel (`Ri = 1`)**: Two-region channel coupling a heated solid base to the fluid above (`1,920` cells).

![Mixed-convection conjugate heat transfer channel](assets/mixed-convection.png)

Links: [Natural Convection PNG](assets/natural-convection.png) | [Circulation MP4](assets/buoyant-flow.mp4) | [Mixed Convection PNG](assets/mixed-convection.png)

### Solid-Solid Thermal Contact and Multi-Region Package

**Three-Region Cold Plate Contact Comparison**: Ideal contact (`R" = 0`) vs. finite interfacial resistance (`R" = 2e-4 m^2 K/W`). The area-weighted wall temperature jump rises from `0` to `5.32 K` and heat transfer across the aluminum-copper interface drops from `32.21` to `3.19 W`.

![Solid-solid thermal contact resistance comparison](assets/thermal-contact.png)

**Five-Region Dual-Chip Package**: Exploded view of two heat sources (`55` and `32 kW/m^2`), encapsulant, heat spreader, and coolant (`3,456` cells), reaching peak chip temperatures of `320.49 K` and `319.65 K`.

![Exploded view of a five-region dual-chip package](assets/dual-chip.png)

---

## Numerical Verification & Validation

Quantitative results directly from archived runs, grouped explicitly by scope: **Method Verification** (temporal order), **Preconditioner Scaling**, **Solver Parity** (`4x4` block-coupled vs. segregated `SIMPLE`/`PIMPLE`), **External Numerical Benchmarks**, and **Commercial Reference Comparisons** (experimental integrated load comparisons are reported in the cross-checks section below). Mesh provenance is stated explicitly for each benchmark.

### CPR-AMG Preconditioner Scaling Under Mesh Refinement

*Category: Preconditioner Scaling.* Driven-cavity mesh refinement (`8 x 8` to `64 x 64`, `MPI-4`, relative inner tolerance `1e-6`, structured Cartesian cavity grids). `P2` (`CPR + Block-DILU`) keeps mean `FGMRES` iterations between `13.2` and `19.8` across this refinement range, whereas `P1` (`Block-DILU` alone) hits the `120`-iteration cap on `64 x 64`.

![CPR-AMG vs. Block-DILU scaling under mesh refinement on MPI-4](assets/validation-cpr-amg-scaling.png)

### Steady Aerodynamic and Wall-Shear Benchmarks *(Solver Parity & Near-Wall Resolution)*

**NASA TMR 2DZP Turbulent Flat Plate** *(Mesh source: derived from public NASA TMR 2DZP 2D structured benchmark grids; `8,704` cells per grid, varying first-layer height — `0.12 mm` vs. `1.50 mm`, nominal `y+ ~ 11` / `~ 141`, computed area-averaged `y+ = 11.23` / `141.08`; derived setup uses `pressureOutlet` at `p = 0` on the top boundary)*: Streamwise distributions of the local skin-friction coefficient (`Cf x 1000` vs. `x (m)`) and convergence histories of the integrated drag coefficient (`Cd x 1000` vs. outer iteration) on two grids (`G2`, `G4`; plot label `C2` denotes the flat-plate suite, `P1` is `Block-DILU`, and `P2` is `CPR + Block-DILU`). Across `Cf`, `Cd`, and area-averaged `y+`, the plotted prototype `P1`/`P2` runs agree with segregated `SIMPLE` within `3.93e-7` relative difference (`3.922e-7` max), and the production `steadyCoupled` solver agrees within `3.84e-7` (`3.838e-7` max), while converging in substantially fewer outer iterations at `MPI-1`.

<details>
<summary>Computational Domain, Boundary Conditions & Near-Wall Grid Comparison (NASA TMR 2DZP)</summary>

![NASA TMR 2DZP flat plate boundary conditions and near-wall mesh spacing](assets/mesh-flat-plate.png)

</details>

![Streamwise Cf distribution and Cd convergence history on the turbulent flat plate](assets/validation-flat-plate-cf.png)

**NACA 0012 Airfoil (`10 deg`, `k-omega SST`)** *(Mesh source: derived from public NASA TMR 2DN00 2D structured C-grids; `28,896` cells per grid — near-wall spacing study with fixed cell count, not global refinement; nominal `y+ ~ 1` fine vs. `~ 50` coarse, computed `y+ = 0.94` vs. `46.52` at `10 deg`)*: Cold-start `Cl`, `Cd`, and `Cm` convergence trajectories comparing `SIMPLE`, `Block-DILU` (`P1`), and `CPR + Block-DILU` (`P2`). Plot label `C3` denotes the airfoil suite, and `G1` / `G3` denote the fine / coarse near-wall grids.

![NACA 0012 farfield C-grid, wake topology, and leading/trailing-edge mesh](assets/mesh-naca-0012-domain.png)

<details>
<summary>Matched-Scale Leading-Edge Near-Wall Spacing Comparison (nominal y+ ~ 1 vs. y+ ~ 50)</summary>

![NACA 0012 fine versus coarse near-wall spacing comparison](assets/mesh-naca-0012-wall-spacing.png)

</details>

![NACA 0012 10-degree lift, drag, and moment convergence](assets/validation-naca0012-loads.png)

### Transient Temporal Verification and Sliding-Mesh Block Coupling *(Method Verification & Solver Parity)*

**Rotating Annulus Temporal Refinement (`MPI-4`, *Method Verification*)**: Volume-weighted rotor velocity RMS error across `dt = 0.04, 0.02, 0.01 s` against `0.0025 s` reference trajectories (plot header `S1` denotes this transient verification suite, distinct from NREL sweep `S1` below). Segregated `PIMPLE` and `4x4` block-coupled RMS errors agree within `2e-10 m/s` (relative difference `< 3e-6`), with freestream preservation `<= 4.14e-14 m/s` and `GCL <= 3.29e-15`, recovering first-order `Euler` (`1.010 / 1.005`) and second-order `Backward (BDF2)` (`1.939 / 2.005`) convergence.

![Euler and BDF2 temporal refinement on a rotating annulus](assets/validation-temporal-order.png)

**Transient Centrifugal Pump Sliding Mesh (`5 deg` to `60 deg`, *Solver Parity*)** *(Mesh source: generated by [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public); `144,227` polyhedral cells — `78,650` impeller + `65,577` volute — coupled across a non-conformal cylindrical AMI with `2,443` impeller-side and `2,802` volute-side faces; plot header `S3` denotes this transient pump suite, distinct from NREL step-size run `S3` below)*: Phase-resolved total pressure rise, rotor torque, outer corrections per step (`20` down to `6`), and wall time per step comparing segregated `PIMPLE` against `4x4` block coupling. The plotted single-run trace records `3.39x` speedup (`1.27x` peak RSS); the production 3-pair median reaches `3.67x` (`1.24x` peak RSS).

![Centrifugal pump 3D fluid envelope, impeller/volute zones, and AMI mesh section](assets/mesh-centrifugal-pump.png)

<details>
<summary>Non-Conformal Cylindrical AMI Mesh Unwrapping & Superposition (PolyPrism)</summary>

![Centrifugal pump unwrapped cylindrical AMI interface mesh superposition](assets/mesh-centrifugal-pump-interface.png)

</details>

![Centrifugal pump sliding-mesh transient comparison between PIMPLE and 4x4 block coupling](assets/validation-pump-sliding.png)

### Buoyancy-Driven Natural Convection Profiles (`Ra = 10^3` to `10^6`) *(Solver Parity & External Benchmark)*

Hot-wall local Nusselt number (`Nu`) and mid-cavity dimensionless vertical velocity (`vL/alpha`) on a `48 x 48` stretched structured cavity grid (`Pr = 0.71`, `MPI-4`). Coupled and same-grid `SIMPLE` wall-averaged `Nu` agree within `<= 5.7e-7` relative difference (`+0.000057%`, `+0.000042%`, `+0.000025%`; mean `Nu = 1.11740`, `4.52219`, `8.85907`). Against the external de Vahl Davis benchmark (`8.817` at `Ra = 10^6`), the refined `96 x 96` grid achieves `Nu = 8.8334` (relative difference `+0.186%`).

![Differentially heated cavity local Nusselt number and vertical velocity profiles](assets/validation-natural-convection-profiles.png)

### NREL Phase VI Wind Turbine: Domain, Tap Stations, and Commercial Comparison

*Category: Commercial Reference Comparison.* *(Mesh source: generated in ANSYS Fluent Meshing Watertight Geometry workflow — `1,648,601` cells with three non-conformal AMI interfaces: rotor-side counts of `3,355` front, `3,401` cylinder, and `3,379` rear faces — imported natively by PolyFlux via HDF5 `.cas.h5`.)*

![NREL Phase VI computational domain and exploded three-AMI rotor interfaces](assets/mesh-wind-turbine-domain.png)

![NREL Phase VI blade surface mesh, five radial tap stations, and near-wall section zoom](assets/mesh-wind-turbine-blade.png)

<details>
<summary>All Five Radial Blade Sections & 110 Projected Tap Coordinates (r/R = 30.0% to 95.0%)</summary>

![NREL Phase VI five radial blade sections with 110 pressure-tap locations](assets/mesh-wind-turbine-pressure-stations.png)

</details>

**Chordwise Pressure Distributions at Five Radial Stations**: Pressure coefficients sampled at 110 experimental pressure-tap coordinates (`r/R = 30.0%, 46.6%, 63.3%, 80.0%, 95.0%`, NREL Table B-1 locations), comparing three numerical solutions: PolyFlux steady MRF (`Native B1`), PolyFlux `360 deg` sliding-mesh snapshot, and Fluent steady reference. Experimental `Cp` scatter is not overlaid in this figure; integrated experimental load comparisons are reported below.

![NREL Phase VI chordwise pressure distributions sampled at 110 experimental tap locations](assets/validation-nrel-cp-taps.png)

**First `35 deg` Sliding-Mesh Outer-Sweep Sensitivity vs. Fluent**: Thrust, shaft torque, end-of-step residual, and `L1` mass defect. All PolyFlux sensitivity runs (`S0`: 20 sweeps at `5 deg`, `S1`: 60 sweeps at `5 deg`, `S2b`: adjusted relaxation with 20 sweeps, `S3`: 20 sweeps at `2.5 deg`) start from a common native MRF checkpoint (`G1915`, `0 deg: 1,236.1 N / 789.4 N m`). The Fluent reference (`A5`, `0 deg: 1,170.5 N / 732.8 N m`) starts from its independently computed MRF field. Increasing outer sweeps (`S1`) yields a `35 deg` torque of `759.66 N m` vs. `766.40 N m` (relative difference `-0.88%`).

![NREL Phase VI first 35-degree sliding-mesh outer-sweep sensitivity versus Fluent](assets/validation-nrel-phase-sweeps.png)

---

## Representative Benchmark Summary

Full benchmark tables, build and regression summaries, memory ratios, and verification disclosures are available in [`docs/benchmarks.md`](docs/benchmarks.md).

### Steady Block-Coupled vs. Segregated SIMPLE

| Case | Mesh / Parallelism | Wall-Clock Speedup | Peak RSS Ratio | Key Accuracy / Conservation Metric |
|---|---|---:|---:|---|
| Liquid-cooled microchannel heat sink (CHT) | 1.59M hex, MPI-16 | `3.03x` (`5,630 -> 1,861 s`) | `1.25x` | `dT_max = 0.016 K`, `dPt = +0.056%`, interface imbalance `3.29e-15` |
| Coarse liquid-cooled heat sink (CHT) | 357k poly, MPI-16 | `5.35x` (`1,762 -> 329 s`) | `1.22x` | `dT_max = 0.006 K`, `dPt = -0.111%`, interface imbalance `2.72e-15` |
| High-conductivity-ratio heat sink (CHT) | 14k poly, MPI-4 | `5.90x-6.09x` | `1.00x-1.01x` | `dT_max = 1.57e-5 K`, interface imbalance `9.43e-16` |
| Isothermal heat sink fluid domain | 1.18M hex, MPI-16 | `2.85x` (`2,362 -> 829 s`) | `1.54x` | `dPt` and `y+` relative difference `<= 0.089%` |
| NASA TMR 2DZP flat plate (two grids) | 2D SST, MPI-1 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | `Cf / Cd / y+` max relative difference `<= 3.84e-7` (production) |
| NACA 0012 airfoil (10 deg, two grids) | 2D SST, MPI-4 | `3.44x` / `7.76x` (research gate) | `1.18x` / `1.15x` | Matched-residual (`Rk20 ~ 6e-7`) `Cm` difference `0.00778%` |
| Natural convection cavity (`Ra = 1e6`) | `96 x 96`, MPI-1 / MPI-4 | `2.50x` / `1.79x` | `1.15x` / `1.03x` | Wall-averaged `Nu = 8.8334` (`0.186%` vs. de Vahl Davis `8.817`) |
| Dual-AMI axial fan (MRF) | 139k cells, MPI-8 | `1.95x` (`1,963 -> 1,006 s`) | - | Load difference `<= 0.445%`, AMI flux error `7.11e-15 kg/s` |
| High-head centrifugal pump (MRF) | 144k cells, MPI-8 | `1.56x` equal-step / `3.08x` window | - | Converges in 539 steps (segregated hit 1,500-step limit) |

### Transient Block-Coupled BDF2 vs. Segregated PIMPLE

| Case | Parallelism | Median Speedup (3-pair) | Worst RSS Ratio | Key Metric |
|---|---|---:|---:|---|
| Rotating annulus temporal order check | MPI-4 | - | - | Euler order `1.005-1.010`, BDF2 order `1.939-2.005`, `GCL = 3.29e-15` |
| Driven cavity (36 steps) | MPI-1 / MPI-4 | `2.13x` / `2.04x` | `1.18x` / `1.07x` | Mean outer sweeps `8 -> 3.14`, `uL2 <= 0.094%` |
| Centrifugal pump sliding (12 steps) | MPI-8 | `3.67x` (`2.30x` strict) | `1.24x` | `dPt = 0.085%`, torque `0.325%`, AMI `3.55e-15 kg/s`, `GCL = 2.06e-16` |
| 3-AMI rotor sliding (12 steps) | MPI-8 | `1.81x` (`1.45x` strict) | `1.25x` | Thrust `0.188%`, torque `0.487%`, AMI `1.78e-15 kg/s`, `GCL = 3.24e-16` |

### Cross-Checks Against Commercial Software and Experiments

- **1.59M-cell liquid-cooled heat sink vs. Fluent 22.1 (identical mesh and physics)**: Outlet mass-weighted temperature rise agrees with a relative difference of approximately `+0.000272%` (`1.437254 K` vs. `1.437250 K`), and channel wall `y+` P95 differs by approximately `+0.033%` (`1.37965` vs. `1.37919`). Baseplate peak temperature differs by `+7.421 K` (`408.119 K` vs. `400.698 K`, `+7.369%` relative to the `100.698 K` rise above `300 K`); single-factor attribution links `90.1%` (`+6.686 K`) to near-wall `k-omega SST` `omega` treatment affecting interior turbulent thermal diffusion.
- **NREL Phase VI 72-step revolution vs. Fluent / experiment**: All `72/72` steps are accepted with zero rejections, maximum dynamic `GCL = 7.87e-16`, and net mass-flux errors `<= 1.14e-13 kg/s` across the three AMI interfaces. Three distinct comparisons must be kept separate:
  1. *Instantaneous `35 deg` phase vs. Fluent (separate MRF starts)*: Increasing PolyFlux outer sweeps from `20` to `60` yields shaft torque `759.66 N m` vs. Fluent `766.40 N m` (`-0.88%`). This applies only to that single rotor phase under the tested settings and does not represent cycle-averaged or experimental error.
  2. *PolyFlux first-revolution mean loads (`5 deg`-`360 deg`)*: Mean thrust is `996.85 N` and mean torque is `473.30 N m`.
  3. *Experimental steady loads*: Measured thrust is `1,150.0 N` (first-revolution deviation approximately `-13.32%`) and measured torque is `796.0 N m` (first-revolution deviation approximately `-40.54%`). Only one revolution has been computed and a periodic wake state has not yet been established; current results are therefore insufficient to confirm cycle-averaged experimental load accuracy. Incomplete periodicity may contribute to the offset, though other numerical and modeling differences cannot be ruled out without further runs.

---

## Known Boundaries

- **Scope limits**: Open-external large-rotor steady block coupling (`steadyCoupled`), rotating CHT, non-conformal thermal block coupling, radiation, variable properties, and compressible flows are outside the current qualified scope.
- **High-head pump equal-budget qualification**: On a 259k-cell extreme-pressure pump case, coupled vs. segregated runs complete 1,500 equal-budget steps with `1.34% / 1.27%` pressure-rise/torque window difference, while local peak `k` and eddy-viscosity clipping remain elevated and are tracked separately from bulk load agreement.
