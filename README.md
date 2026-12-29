<div align="center">

# PolyFlux

**Independently Developed C++20 / MPI Distributed Polyhedral Finite-Volume CFD Solver**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](docs/benchmarks.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20MPI-0f766e.svg)](docs/architecture.md)
[![Method](https://img.shields.io/badge/method-Polyhedral%20FVM-0f766e.svg)](docs/architecture.md)
[![Tests](https://img.shields.io/badge/CTest-233%2F233%20passed-16a34a.svg)](docs/benchmarks.md)
[![Version](https://img.shields.io/badge/version-v13.4-64748b.svg)](docs/benchmarks.md)
[![Core Solver](https://img.shields.io/badge/core%20solver-proprietary%20(closed--source)-334155.svg)](#known-boundaries)

</div>

> **Public Technical Showcase** — This repository presents the architecture, numerical methods, engineering benchmarks, and simulation gallery of **PolyFlux v13.4**. The solver core is proprietary. Neither the source code nor pre-built binaries are distributed through this repository.

---

PolyFlux is a distributed unstructured polyhedral finite-volume CFD solver written in C++20 and MPI. It supports arbitrary polyhedral and poly-hexcore meshes, steady and transient `4x4` pressure-velocity block-coupled solvers alongside segregated SIMPLE/PISO/PIMPLE schemes, rotating machinery (MRF, non-conformal AMI, rigid-body sliding mesh, mixing plane), multi-region conformal conjugate heat transfer (CHT) with solid-solid thermal contact resistance and Boussinesq buoyancy, and two-phase VOF.

[![Coolant paths over the 1.59M-cell liquid-cooled heat sink](assets/coolant-paths.webp)](assets/polyflux-cover.png)

For offline playback of all MP4 clips and full-resolution figures, open [`assets/index.html`](assets/index.html) locally.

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

The `v13.4` codebase comprises ~78.4k lines of core C++20 organized into 46 self-contained public headers and 38 static libraries, with 233/233 CTest passing under `-Wall -Wextra -Werror`. Detailed layering, block-coupled solver workflow, contact conductance equations, and checkpoint invariants are documented in [`docs/architecture.md`](docs/architecture.md).

---

## Simulation Gallery

All figures and animations below are generated directly from saved PolyFlux solution fields. Shaded surface colors interpolate adjacent cell values at mesh vertices; cross-section plots interpolate within each material; streamlines and tracer particles are integrated from saved velocity fields.

### Liquid-Cooled Microchannel Heat Sink (1.59M Cells, Conformal CHT)

Steady coupled conjugate heat transfer across 1,586,921 orthogonal hexahedral cells (fluid + aluminum solid, `250 kW/m^2` base flux, `0.25 m/s` inlet at `300 K`). The plane scan sweeps `120 mm` along the channel length; solid regions are masked in grey on the speed plot.

![Cross-section scan through the liquid-cooled heat sink](assets/cooling-scan.webp)

Links: [Cover PNG](assets/polyflux-cover.png) | [Cover MP4](assets/coolant-paths.mp4) | [Transverse Section PNG](assets/liquid-cooling.png) | [Scan MP4](assets/cooling-scan.mp4)

### NREL Phase VI Wind Turbine (1.65M Cells, 3-AMI Sliding Mesh)

Unsteady 72-step full revolution (`5 deg/step`, `7 m/s` inflow, `~72 rpm`, `1,648,601` cells, three non-conformal AMI interfaces). Thrust and torque curves plot the recorded 72-step simulation history; blade colors display the `360 deg` pressure snapshot throughout the rotation.

![NREL Phase VI full revolution and recorded aerodynamic loads](assets/rotor-loads.webp)

![Comparison of steady MRF and 360-degree sliding-mesh axial velocity wake](assets/rotor-wake.png)

Links: [Turbine Loads PNG](assets/wind-turbine.png) | [Loads MP4](assets/rotor-loads.mp4) | [Wake Comparison PNG](assets/rotor-wake.png)

### Buoyancy-Driven Circulation and Mixed Convection

Left: `Ra = 1e6` differentially heated cavity (`96 x 96`, wall-averaged `Nu = 8.8334`, tracer advection rendered at `8x` simulated speed). Right: `Ri = 1` mixed-convection CHT channel coupling a heated solid base to the fluid above.

![Buoyancy-driven circulation in a differentially heated cavity](assets/buoyant-flow.webp)

![Mixed-convection conjugate heat transfer channel](assets/mixed-convection.png)

Links: [Natural Convection PNG](assets/natural-convection.png) | [Circulation MP4](assets/buoyant-flow.mp4) | [Mixed Convection PNG](assets/mixed-convection.png)

### Solid-Solid Thermal Contact and Multi-Region Package

Left: three-region cold plate comparing ideal contact (`R" = 0`) against finite interfacial resistance (`R" = 2e-4 m^2 K/W`); the area-weighted wall temperature jump rises from `0` to `5.32 K` and interface heat transfer drops from `32.21` to `3.19 W`. Right: five-region dual-chip package (two heat sources, encapsulant, spreader, coolant) reaching peak chip temperatures of `320.49 K` and `319.65 K`.

![Solid-solid thermal contact resistance comparison](assets/thermal-contact.png)

![Exploded view of a five-region dual-chip package](assets/dual-chip.png)

---

## Numerical Validation

Quantitative benchmark curves directly from archived verification runs comparing block-coupled (`4x4` CPR-AMG / Block-DILU) vs. segregated SIMPLE/PIMPLE baselines, commercial reference solutions, and experimental tap stations.

### CPR-AMG Preconditioner Mesh-Independence Scaling

Driven-cavity mesh refinement (`8 x 8` to `64 x 64`, `MPI-4`, relative inner tolerance `1e-6`). `P2` (`CPR + Block-DILU`) keeps mean `FGMRES` iterations nearly flat (`13.2` to `19.8`) across all refinement levels, whereas `P1` (`Block-DILU` alone) hits the `120`-iteration cap on `64 x 64`.

![CPR-AMG vs. Block-DILU mesh-independence scaling on MPI-4](assets/validation-cpr-amg-scaling.png)

### Steady Aerodynamic and Wall-Shear Benchmarks

**NASA TMR 2DZP Turbulent Flat Plate**: Local skin friction (`Cf x 1000`) and integrated drag (`Cd x 1000`) histories on two grids (`G2`, `G4`). Coupled (`P1`, `P2`) and segregated `SIMPLE` endpoint curves overlap to within `3.93e-7` relative difference while converging in substantially fewer outer iterations.

![Turbulent flat plate local skin friction and integrated drag convergence](assets/validation-flat-plate-cf.png)

**NACA 0012 Airfoil (`10 deg`, `k-omega SST`)**: Cold-start `Cl`, `Cd`, and `Cm` convergence trajectories on two grids (`G1`, `G3`) comparing `SIMPLE`, `Block-DILU` (`P1`), and `CPR + Block-DILU` (`P2`).

![NACA 0012 10-degree lift, drag, and moment convergence](assets/validation-naca0012-loads.png)

### Transient Temporal Order and Sliding-Mesh Block Coupling

**Rotating-Annulus Temporal Refinement (`MPI-4`)**: Volume-weighted rotor velocity RMS error across `dt = 0.04, 0.02, 0.01 s` against `0.0025 s` reference trajectories. Both segregated `PIMPLE` and `4x4` block-coupled paths overlap identically, recovering first-order `Euler` (`1.010 / 1.005`) and second-order `Backward (BDF2)` (`1.939 / 2.005`) convergence.

![Euler and BDF2 temporal refinement on a rotating annulus](assets/validation-temporal-order.png)

**Transient Centrifugal Pump Sliding Mesh (`5 deg` to `60 deg`)**: Phase-resolved total pressure rise, rotor torque, outer corrections per step (`20` down to `6`), and wall time per step comparing segregated `PIMPLE` against `4x4` block coupling. The plotted single-run trace records `3.39x` speedup (`1.27x` peak RSS); the production 3-pair median reaches `3.67x` (`1.24x` peak RSS).

![Centrifugal pump sliding-mesh transient comparison between PIMPLE and 4x4 block coupling](assets/validation-pump-sliding.png)

### Buoyancy-Driven Natural Convection Profiles (`Ra = 10^3` to `10^6`)

Hot-wall local Nusselt number (`Nu`) and mid-cavity dimensionless vertical velocity (`vL/alpha`) on a `48 x 48` stretched grid (`Pr = 0.71`, `MPI-4`), confirming exact curve agreement between coupled and segregated `SIMPLE` solutions across three orders of magnitude in Rayleigh number (`Mean Nu = 1.11740`, `4.52219`, `8.85907`; refined `96 x 96` `Ra = 10^6` reaches `Nu = 8.8334`, `0.186%` vs. de Vahl Davis `8.817`).

![Differentially heated cavity local Nusselt number and vertical velocity profiles](assets/validation-natural-convection-profiles.png)

### NREL Phase VI Blade Pressure (`110` Taps) and Phase Outer-Sweep Convergence

**Five-Station Spanwise Pressure Coefficient (`r/R = 30.0%` to `95.0%`)**: Chordwise `Cp` across 110 NREL Table B-1 tap locations comparing PolyFlux steady MRF, `360 deg` sliding-mesh snapshot, and Fluent steady reference.

![NREL Phase VI blade pressure coefficient across five radial stations](assets/validation-nrel-cp-taps.png)

**First `35 deg` Sliding-Mesh Outer-Sweep Sensitivity vs. Fluent**: Thrust, shaft torque, end-of-step residual, and `L1` mass defect from the same MRF start (`S0`: 20 sweeps at `5 deg`, `S1`: 60 sweeps at `5 deg`, `S2b`: relaxed 20 sweeps, `S3`: 20 sweeps at `2.5 deg`, `A5`: Fluent reference). Increasing outer sweeps (`S1`) recovers `35 deg` torque to `759.66 N m` vs. `766.40 N m` (`-0.88%`).

![NREL Phase VI first 35-degree sliding-mesh outer-sweep sensitivity versus Fluent](assets/validation-nrel-phase-sweeps.png)

---

## Representative Benchmark Summary

Full tables, convergence tolerances, memory ratios, and verification notes are available in [`docs/benchmarks.md`](docs/benchmarks.md).

### Steady Block-Coupled vs. Segregated SIMPLE

| Case | Mesh / Parallelism | Wall-Clock Speedup | Peak RSS Ratio | Key Accuracy / Conservation Metric |
|---|---|---:|---:|---|
| Liquid-cooled microchannel heat sink (CHT) | 1.59M hex, MPI-16 | `3.03x` (`5,630 -> 1,861 s`) | `1.25x` | `dT_max = 0.016 K`, `dPt = +0.056%`, interface imbalance `3.29e-15` |
| Coarse liquid-cooled heat sink (CHT) | 357k poly, MPI-16 | `5.35x` (`1,762 -> 329 s`) | `1.22x` | `dT_max = 0.006 K`, `dPt = -0.111%`, interface imbalance `2.72e-15` |
| High-conductivity-ratio heat sink (CHT) | 14k poly, MPI-4 | `5.90x-6.09x` | `1.00x-1.01x` | `dT_max = 1.57e-5 K`, interface imbalance `9.43e-16` |
| Isothermal heat sink fluid domain | 1.18M hex, MPI-16 | `2.85x` (`2,362 -> 829 s`) | `1.54x` | `dPt` and `y+` relative difference `<= 0.089%` |
| NASA TMR 2DZP flat plate (two grids) | 2D SST, MPI-4 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | `Cf / Cd / y+` max relative difference `<= 3.84e-7` |
| NACA 0012 airfoil (10 deg, two grids) | 2D SST, MPI-4 | `3.44x` / `7.76x` | `1.18x` / `1.15x` | Deep fixed-point `Cm` difference `0.00778%` |
| Natural convection cavity (`Ra = 1e6`) | `96 x 96`, MPI-1 / MPI-4 | `2.50x` / `1.79x` | `1.15x` / `1.03x` | Wall-averaged `Nu = 8.8334` (`0.186%` vs. de Vahl Davis `8.817`) |
| Dual-AMI axial fan (MRF) | 139k cells, MPI-8 | `1.95x` (`1,963 -> 1,006 s`) | - | Load difference `<= 0.445%`, AMI flux error `7.11e-15 kg/s` |
| High-head centrifugal pump (MRF) | 144k cells, MPI-8 | `1.56x` equal-step / `3.08x` window | - | Converges in 539 steps (segregated hit 1,500-step limit) |

### Transient Block-Coupled BDF2 vs. Segregated PIMPLE

| Case | Parallelism | Median Speedup (3-pair) | Worst RSS Ratio | Key Metric |
|---|---|---:|---:|---|
| Rotating-shell temporal order check | MPI-4 | - | - | Euler order `1.005-1.010`, BDF2 order `1.939-2.005`, `GCL = 3.29e-15` |
| Driven cavity (36 steps) | MPI-1 / MPI-4 | `2.13x` / `2.04x` | `1.18x` / `1.07x` | Mean outer sweeps `8 -> 3.14`, `uL2 <= 0.094%` |
| Centrifugal pump sliding (12 steps) | MPI-8 | `3.67x` (`2.30x` strict) | `1.24x` | `dPt = 0.085%`, torque `0.325%`, AMI `3.55e-15 kg/s`, `GCL = 2.06e-16` |
| 3-AMI rotor sliding (12 steps) | MPI-8 | `1.81x` (`1.45x` strict) | `1.25x` | Thrust `0.188%`, torque `0.487%`, AMI `1.78e-15 kg/s`, `GCL = 3.24e-16` |

### Cross-Checks Against Commercial Software and Experiments

- **1.59M-cell liquid-cooled heat sink vs. Fluent 22.1 (identical mesh and physics)**: Global outlet bulk temperature rise matches within `0.00027%` (`1.437254 K` vs. `1.437250 K`) and channel wall `y+` P95 matches within `0.03%` (`1.37965` vs. `1.37919`). Baseplate peak temperature differs by `+7.421 K` (`408.119 K` vs. `400.698 K`); single-factor attribution links `90.1%` (`+6.686 K`) to near-wall `k-omega SST` `omega` treatment affecting turbulent thermal diffusion.
- **NREL Phase VI 72-step revolution vs. Fluent / experiment**: All `72/72` steps accepted with zero rejections, max dynamic `GCL = 7.87e-16`, and net mass-flux errors `<= 1.14e-13 kg/s` across the three AMI interfaces. On the `35 deg` phase check against Fluent, increasing outer sweeps from `20` to `60` shifts shaft torque from `683.92` to `759.66 N m` (vs. `766.40 N m`, `-0.88%`). One revolution has not yet reached full periodic steady state (mean thrust `996.9 N` vs. measured `1,150.0 N`).

---

## Known Boundaries

- **Scope limits**: Open-external large-rotor steady block coupling (`steadyCoupled`), rotating CHT, non-conformal thermal block coupling, radiation, variable properties, and compressible flows are outside the current qualified scope.
- **High-head pump equal-budget qualification**: On a 259k-cell extreme-pressure pump case, coupled vs. segregated runs complete 1,500 equal-budget steps with `1.34% / 1.27%` pressure-rise/torque window difference, while local peak `k` and eddy-viscosity clipping remain elevated and are tracked separately from bulk load agreement.
