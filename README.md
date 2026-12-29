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

## Overview

PolyFlux is a distributed unstructured polyhedral finite-volume CFD solver written in C++20 and MPI. It supports arbitrary polyhedral and poly-hexcore meshes, steady and transient `4x4` pressure-velocity block-coupled solvers alongside segregated SIMPLE/PISO/PIMPLE schemes, rotating machinery (MRF, non-conformal AMI, rigid-body sliding mesh, mixing plane), multi-region conformal conjugate heat transfer (CHT) with solid-solid thermal contact resistance and Boussinesq buoyancy, and two-phase VOF.

[![Coolant paths over the 1.59M-cell liquid-cooled heat sink](assets/coolant-paths.webp)](assets/polyflux-cover.png)

For offline playback of all MP4 clips and full-resolution browsing of all case setups, geometry/mesh plates, physical fields, and verification curves, clone or download the full repository and open [`assets/index.html`](assets/index.html) locally in a browser.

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

## Engineering Cases & Numerical Verification and Validation

All visual and quantitative evidence below is organized by physical domain and individual case. Geometry/mesh plates are rendered directly from actual mesh exports; physical-field figures and animations are rendered from saved PolyFlux solution fields (with vertex interpolation on shaded surfaces, within-material interpolation on section plots, and streamlines/tracers integrated from saved velocities); quantitative plots come directly from archived verification records.

### Case Navigation

| Case | Physics | Mesh | Results & Validation |
|---|---|---|---|
| [NREL Phase VI Wind Turbine](#nrel-phase-vi-wind-turbine) | Unsteady 3-AMI sliding mesh / MRF | `1,648,601` cells (Fluent Meshing) | 3-AMI/blade meshes, 72-step animation, wake, 110-tap `Cp`, Fluent & experimental load comparison |
| [Centrifugal Pump](#centrifugal-pump) | Rotating machinery, non-conformal AMI | `144,227` polyhedral ([PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public)) | Envelope/AMI mesh, steady MRF pressure/velocity fields, transient `4x4` block vs. `PIMPLE` (`3.67x`) |
| [Liquid-Cooled Microchannel Heat Sink](#liquid-cooled-microchannel-heat-sink) | Multi-region conformal CHT | `1,586,921` hex ([PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public)) | Conformal hex mesh, cover/scan animations, `3.03x` CHT speedup, Fluent cross-check |
| [Multi-Region Dual-Chip Package](#multi-region-dual-chip-package) | 5-region solid-fluid CHT | `3,456` hex (`24 x 4.5 x 4.0 mm`) | 5-region conformal hex mesh, exploded thermal field (`320.49 K` / `319.65 K`) |
| [Solid-Solid Thermal Contact Resistance](#solid-solid-thermal-contact-resistance) | 3-region CHT with finite `R"` | Polyhedral/prism ([PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public)) | Interface mesh, ideal vs. finite `R"` temperature jump (`0 -> 5.32 K`), discrete normal profile & flux conservation |
| [Mixed-Convection CHT Channel](#mixed-convection-cht-channel) | `Ri = 1` buoyancy + CHT | `1,920` cells (2 regions) | Domain/BCs & conformal mesh, coupled thermal/velocity fields, block-coupled speedup: `1.31x` (`T_peak` diff `7.14e-8 K`; split-solid `1.03e-7 K`) |
| [NACA 0012 Airfoil](#naca-0012-airfoil) | External aerodynamics (`10 deg`, SST) | `28,896` C-grid (NASA TMR 2DN00) | C-grid & near-wall spacing, `Cp`/velocity/wake fields, `Cl`/`Cd`/`Cm` coupled vs. `SIMPLE` |
| [NASA TMR 2DZP Turbulent Flat Plate](#nasa-tmr-2dzp-turbulent-flat-plate) | Zero-pressure-gradient TBL (SST) | `8,704` structured (NASA TMR 2DZP) | Near-wall BCs, boundary-layer & law-of-the-wall fields, `Cf` & `Cd` parity (`<= 3.84e-7`, `MPI-1`) |
| [Differentially Heated Cavity](#differentially-heated-cavity) | Buoyancy-driven natural convection | `48 x 48` & `96 x 96` stretched | Stretched cavity grids, circulation animation, `Ra = 10^3–10^6` profiles, de Vahl Davis (`+0.186%`) |
| [Lid-Driven Cavity](#lid-driven-cavity) | Laminar benchmark (`Re = 1000`) | `16 x 16` field; `8 x 8` to `64 x 64` scaling | Grid ladder, `16 x 16` `Re = 1000` fixed-point field & centerline profiles, [CPR-AMG Scaling](#cpr-amg-preconditioner-scaling) |
| [Rotating Annulus](#rotating-annulus) | Dynamic sliding-mesh temporal order | `76` cells, concentric AMI (`MPI-4`) | Sliding-mesh setup, `Euler` (`1.010/1.005`), `BDF2` (`1.939/2.005`), `GCL <= 3.29e-15` |

---

### Rotating Machinery

#### NREL Phase VI Wind Turbine

This case evaluates PolyFlux on unsteady large-rotor rotation with three non-conformal sliding-mesh interfaces, wake transport, and aerodynamic load comparison against Fluent and experimental steady loads.

| Parameter | Value |
|---|---|
| Mesh & source | `1,648,601` cells generated in ANSYS Fluent Meshing (Watertight Geometry workflow), imported natively via HDF5 `.cas.h5` (CFF) |
| Non-conformal interfaces | Three AMI interfaces — rotor-side face counts: front `3,355`, cylinder `3,401`, rear `3,379` |
| Operating point | `7 m/s` inflow, `~72 rpm`, `k-omega SST`, unsteady sliding mesh `5 deg/step` (`72` steps = `1` revolution, `0.834 s`) |
| Conservation | `72/72` steps accepted (`0` rejections), max dynamic `GCL = 7.87e-16`, AMI net mass-flux errors `1.14e-13`, `1.14e-13`, and `7.11e-15 kg/s` |

**Geometry, Three-AMI Domain & Blade Instrumentation**:

<details>
<summary>Computational Domain, Exploded Three-AMI Interfaces & Blade Mesh (ANSYS Fluent Meshing)</summary>

![NREL Phase VI computational domain and exploded three-AMI rotor interfaces](assets/mesh-wind-turbine-domain.png)

![NREL Phase VI blade surface mesh, five radial tap stations, and near-wall section zoom](assets/mesh-wind-turbine-blade.png)

![NREL Phase VI five radial blade sections with 110 pressure-tap locations](assets/mesh-wind-turbine-pressure-stations.png)

</details>

**Simulation Results (Full-Revolution Animation & Wake Comparison)**: Thrust and torque curves plot the recorded 72-step simulation history; blade colors display the `360 deg` pressure snapshot throughout the rotation.

![NREL Phase VI full revolution and recorded aerodynamic loads](assets/rotor-loads.webp)

![Comparison of steady MRF and 360-degree sliding-mesh axial velocity wake](assets/rotor-wake.png)

Links: [Turbine Loads PNG](assets/wind-turbine.png) | [Loads MP4](assets/rotor-loads.mp4) | [Wake Comparison PNG](assets/rotor-wake.png)

**Chordwise Pressure Distributions at Five Radial Stations**: Pressure coefficients sampled at 110 experimental pressure-tap coordinates (`r/R = 30.0%, 46.6%, 63.3%, 80.0%, 95.0%`, NREL Table B-1 locations), comparing three numerical solutions: PolyFlux steady MRF (`Native B1`), PolyFlux `360 deg` sliding-mesh snapshot, and Fluent steady reference. Experimental `Cp` scatter is not overlaid in this figure; experimental `Cp` curve validation is not claimed.

![NREL Phase VI chordwise pressure distributions sampled at 110 experimental tap locations](assets/validation-nrel-cp-taps.png)

**First `35 deg` Sliding-Mesh Outer-Sweep Sensitivity vs. Fluent**: Thrust, shaft torque, end-of-step residual, and `L1` mass defect. All PolyFlux sensitivity runs (`S0`: 20 sweeps at `5 deg`, `S1`: 60 sweeps at `5 deg`, `S2b`: adjusted relaxation with 20 sweeps, `S3`: 20 sweeps at `2.5 deg`) start from a common native MRF checkpoint (`G1915`, `0 deg: 1,236.1 N / 789.4 N m`). The Fluent reference (`A5`, `0 deg: 1,170.5 N / 732.8 N m`) starts from its independently computed MRF field.

![NREL Phase VI first 35-degree sliding-mesh outer-sweep sensitivity versus Fluent](assets/validation-nrel-phase-sweeps.png)

**Comparison with Fluent and Experimental Loads (Findings & Limitations)**: Three distinct comparisons must be kept separate:
1. *Instantaneous `35 deg` phase vs. Fluent (separate MRF initial fields)*: Under strong under-relaxation, increasing PolyFlux outer sweeps from `20` (`S0: 683.92 N m`, `-10.76%`) to `60` (`S1: 759.66 N m`, `-0.88%` vs. Fluent `766.40 N m`) eliminates `91.8%` of the phase torque offset. This applies only to that single rotor phase under the tested settings and does not represent cycle-averaged or experimental error.
2. *PolyFlux first-revolution mean loads (`5 deg`–`360 deg`)*: Mean thrust is `996.85 N` and mean torque is `473.30 N m`.
3. *Experimental steady loads*: Measured thrust is `1,150.0 N` (first-revolution deviation approximately `-13.32%`) and measured torque is `796.0 N m` (first-revolution deviation approximately `-40.54%`). Only one revolution has been computed and a periodic wake state has not yet been established; current results are therefore insufficient to confirm cycle-averaged experimental load accuracy. Incomplete periodicity may contribute to the offset, though other numerical and modeling differences cannot be ruled out without multi-revolution continuation.

---

#### Centrifugal Pump

This case verifies pressure-velocity coupling, non-conformal sliding-interface mass conservation, and transient solver efficiency on an unstructured polyhedral rotating-machinery mesh.

| Parameter | Value |
|---|---|
| Mesh & source | `144,227` polyhedral cells (`78,650` impeller + `65,577` volute) generated by [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public) |
| Non-conformal interface | Cylindrical AMI (`2,443` impeller-side / `2,802` volute-side faces, radius `143.85 mm`) |
| Transient comparison (`S3`) | `12` steps (`5 deg` to `60 deg`), `MPI-8`; `PIMPLE` (`20` sweeps) vs. `4x4` block coupling (`6` sweeps) |
| Performance & conservation | Plotted single run: `3.39x` speedup (`1.27x` RSS); median of three paired runs (`v13.3`): `3.67x` (`2.30x` under strict step tolerances, `1.24x` maximum peak RSS ratio); `dPt = 0.085%`, torque `0.325%`, AMI `3.55e-15 kg/s`, `GCL = 2.06e-16` |

*(Distinct from the `259k`-cell extreme-pressure pump listed under [Known Boundaries](#known-boundaries); images and metrics of the two pumps are never mixed.)*

**Geometry, Polyhedral Mesh & Cylindrical AMI Interface**:

<details>
<summary>3D Fluid Envelope, Impeller/Volute Zones & Unwrapped Cylindrical AMI Mesh (PolyPrism)</summary>

![Centrifugal pump 3D fluid envelope, impeller/volute zones, and AMI mesh section](assets/mesh-centrifugal-pump.png)

![Centrifugal pump unwrapped cylindrical AMI interface mesh superposition](assets/mesh-centrifugal-pump-interface.png)

</details>

**Steady MRF Flow Field (`1,450 rpm`, `2.0 m/s` Water Inlet)**: Mid-impeller axial cut (`x = 9 mm`) rendered from the converged steady MRF checkpoint, showing static gauge pressure (`kPa`), stationary-frame absolute velocity `|U|` with streamlines, rotating-frame impeller relative velocity `|W| = |U - omega x r|`, and cell-centered pressure and velocity distributions across the non-conformal cylindrical AMI interface (`R = 143.85 mm`). Quantitative interface conservation is verified independently by the AMI net mass-flux error (`3.55e-15 kg/s`) and dynamic `GCL` (`2.06e-16`).

![Centrifugal pump steady MRF pressure, absolute/relative velocity, and cell-centered pressure and velocity distributions across the non-conformal cylindrical AMI interface](assets/field-centrifugal-pump.png)

**Quantitative Transient Parity (`5 deg`–`60 deg`)**: Plot header `S3` denotes this transient pump benchmark (distinct from NREL step-size run `S3` above).

![Centrifugal pump sliding-mesh transient comparison between PIMPLE and 4x4 block coupling](assets/validation-pump-sliding.png)

*(Note: The `139k`-cell Dual-AMI Axial Fan has performance-only benchmark records without archived field snapshots and is retained in [Solver Performance Benchmarks](#solver-performance-benchmarks).)*

---

### Heat Transfer & Electronics Cooling

#### Liquid-Cooled Microchannel Heat Sink

This case evaluates fluid-solid interfacial energy conservation, temperature prediction, and coupled solver efficiency in a million-cell multi-region conjugate heat transfer assembly, alongside a same-mesh comparison with ANSYS Fluent 22.1.

| Parameter | Value |
|---|---|
| Mesh & source | `1,586,921` orthogonal hexahedral cells (`1,176,678` coolant + `410,243` aluminum, `40,783` conformal interface faces) generated by [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public) |
| Boundary conditions | `0.25 m/s` coolant inlet at `300 K`, `250 kW/m^2` uniform base heat flux, `120 x 60 mm` base, `k-omega SST` |
| Coupled vs. `SIMPLE` (`MPI-16`) | `3.03x` wall-clock speedup (`5,630 -> 1,861 s`, `279` steps), `1.25x` peak RSS, `dT_max = 0.016 K`, `dPt = +0.056%`, interface imbalance `3.29e-15` |

<details>
<summary>Geometry & Conformal Hexahedral Mesh Details (PolyPrism)</summary>

![Liquid-cooled microchannel heat sink geometry and conformal hexahedral mesh](assets/mesh-microchannel-heat-sink.png)

</details>

**Simulation Results (Cross-Section Scan & 3D Streamlines)**: The plane scan sweeps `120 mm` along the channel length; solid regions are masked in grey on the speed plot.

![Cross-section scan through the liquid-cooled heat sink](assets/cooling-scan.webp)

Links: [Cover PNG](assets/polyflux-cover.png) | [Cover MP4](assets/coolant-paths.mp4) | [Transverse Section PNG](assets/liquid-cooling.png) | [Scan MP4](assets/cooling-scan.mp4)

**Cross-Check Against ANSYS Fluent 22.1 (Identical Mesh & Physics)**:
- Outlet mass-weighted temperature rise agrees with a relative difference of approximately `+0.000272%` (`1.437254 K` vs. `1.437250 K`).
- Channel wall `y+` P95 differs by approximately `+0.033%` (`1.37965` vs. `1.37919`).
- Baseplate peak temperature differs by `+7.421 K` (`408.119 K` vs. `400.698 K`, approximately `+7.37%` relative to the `100.698 K` temperature rise above `300 K`). Single-factor forensic attribution links `90.1%` (`+6.686 K`) of this gap to near-wall `k-omega SST` `omega` treatment affecting interior turbulent thermal diffusion, with outlet backflow accounting for `+0.734 K` (`9.9%`).

---

#### Multi-Region Dual-Chip Package

This case demonstrates simultaneous conformal fluid-solid and multi-solid heat conduction across five material regions in an electronics package.

Five-region dual-chip assembly (`3,456` conformal hexahedral cells in a `24 x 4.5 x 4.0 mm` stack: `1,536` coolant, `1,152` heat spreader, `432` encapsulant, `144` Chip A at `55 kW/m^2`, and `192` Chip B at `32 kW/m^2`), reaching peak chip temperatures of `320.49 K` and `319.65 K`.

<details>
<summary>Five-Region Conformal Hexahedral Mesh, Stack Cross-Section & Interface Zoom</summary>

![Five-region dual-chip package exploded/assembled conformal hexahedral mesh and cross-section](assets/mesh-dual-chip.png)

</details>

![Exploded view of a five-region dual-chip package](assets/dual-chip.png)

---

#### Solid-Solid Thermal Contact Resistance

This case verifies finite solid-solid interfacial thermal contact conductance (`R"`), discrete wall temperature discontinuities, and machine-precision signed heat-flux conservation across a three-region cold plate.

Three-region cold plate (water above aluminum and copper; mesh generated by [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public)) comparing ideal contact (`R" = 0`) against finite interfacial contact resistance (`R" = 2e-4 m^2 K/W`). The area-weighted wall temperature jump across the aluminum-copper interface rises from `0.00 K` to `5.32 K`, and heat transfer through the contact drops from `32.21 W` to `3.19 W` (temperature difference between `steadyCoupled` and `SIMPLE` `<= 1.38e-7 K`, interface imbalance `<= 3.64e-16`).

![Solid-solid thermal contact resistance comparison](assets/thermal-contact.png)

**Contact Interface Mesh, Discrete Normal Temperature Profile & Flux Conservation**: Discrete cell-center temperatures plotted independently on each side of the aluminum-copper interface (`x = 20 mm`) without cross-material interpolation, paired with zoomed interface mesh edges and signed heat-flux balance.

![Solid-solid thermal contact interface mesh, discrete normal temperature profile, and heat conservation summary](assets/validation-thermal-contact-profile.png)

---

#### Mixed-Convection CHT Channel

This case verifies two-way Boussinesq buoyancy coupled with fluid-solid conjugate heat conduction at Richardson number `Ri = 1`.

Two-region heated channel (`1,920` conformal cells: `1,600` fluid + `320` solid, `Ri = 1`, `0.572 m/s` fluid inlet at `300 K`, lower solid heated by convection at `310 K`) coupling Boussinesq buoyancy with fluid-solid heat conduction (block-coupled speedup: `1.31x`, peak RSS ratio `1.01x`; `steadyCoupled` vs. segregated `SIMPLE` peak temperature difference `7.14e-8 K` on the monolithic solid configuration and `1.03e-7 K` on the split-solid finite-contact variant).

<details>
<summary>Computational Domain, Boundary Conditions & Two-Region Conformal Mesh</summary>

![Mixed-convection CHT channel domain, boundary conditions, and conformal mesh zoom](assets/mesh-mixed-convection.png)

</details>

![Mixed-convection conjugate heat transfer channel](assets/mixed-convection.png)

---

### External Aerodynamics

#### NACA 0012 Airfoil

This case evaluates near-wall spacing sensitivity (`y+ ~ 1` vs. `y+ ~ 50`) and coupled versus segregated convergence behavior on a turbulent lifting airfoil at `10 deg` angle of attack.

| Parameter | Value |
|---|---|
| Mesh & source | Derived from public NASA TMR 2DN00 2D structured C-grids (`28,896` cells per grid — fixed cell count varying near-wall first-layer height, not global refinement) |
| Near-wall spacing | Fine `G1`: nominal `y+ ~ 1` (computed `0.94` at `10 deg`); Coarse `G3`: nominal `y+ ~ 50` (computed `46.52` at `10 deg`) |
| Parity & performance (`MPI-4`) | Cold-start benchmark convergence criterion speedups `3.44x` (`G1`) / `7.76x` (`G3`), `1.18x` / `1.15x` RSS; matched-residual (`Rk20 ~ 6e-7`) `Cm` difference `0.00778%` |

**Geometry, C-Grid Topology & Near-Wall Spacing Comparison**:

<details>
<summary>Farfield C-Grid Topology & Matched-Scale Near-Wall Spacing Comparison (NASA TMR 2DN00)</summary>

![NACA 0012 farfield C-grid, wake topology, and leading/trailing-edge mesh](assets/mesh-naca-0012-domain.png)

![NACA 0012 fine versus coarse near-wall spacing comparison](assets/mesh-naca-0012-wall-spacing.png)

</details>

**Flow Field, Leading/Trailing-Edge Zoom & Surface `Cp` / `y+` (`10 deg`)**: Rendered from separate `8,000`-iteration `steadySimple` RANS runs on `G1` (`y+ = 0.94`) and `G3` (`y+ = 46.52`, distinct from the `v13.0` timing runs below). At iteration `8,000`, momentum and pressure initial residuals reach `~1e-10` to `1e-11` and continuity reaches `~3e-13`, while `k` residual remains near `~4.6e-6` above the strict `1e-8` native exit threshold (so these runs also terminate with `exit=7`).

![NACA 0012 Cp field, velocity streamlines, leading/trailing-edge zooms, and G1 vs G3 surface Cp and y+](assets/field-naca-0012.png)

**Quantitative Load Convergence (`SIMPLE`, `Block-DILU` `P1`, `CPR + Block-DILU` `P2`)**: Plot label `C3` denotes the airfoil suite; `G1` and `G3` denote the fine and coarse near-wall grids. Cold-start runs hit the outer iteration limit (`exit=7`, `Nonconvergence`, without meeting the strict `50`-step `1e-8` native exit gate). Reported `3.44x` (`1,087.38 -> 316.38 s`, `5,581 -> 1,998` steps) and `7.76x` (`502.86 -> 64.80 s`, `2,237 -> 387` steps) speedups compare identical `MPI-4` cold starts to the same benchmark convergence criterion (trailing 20-step residual `<= 1e-5`, mass defect `<= 1e-8 kg/s`, and 100-step load-stability window); exact definitions of `exit=7`, the benchmark convergence criterion, and `Rk20` (trailing 20-step peak of max `k` initial true residual) are documented in [`docs/benchmarks.md`](docs/benchmarks.md#22-isothermal-conformal-and-rotating-mrfami-benchmarks-v130-v131).

![NACA 0012 10-degree lift, drag, and moment convergence](assets/validation-naca0012-loads.png)

---

#### NASA TMR 2DZP Turbulent Flat Plate

This case verifies `k-omega SST` `Automatic` wall treatment across buffer-layer and log-law wall spacing, along with discrete fixed-point agreement between `steadyCoupled` and `steadySimple`.

| Parameter | Value |
|---|---|
| Mesh & source | Derived from public NASA TMR 2DZP 2D structured benchmark grids (`8,704` cells per grid — fixed cell count varying first-layer height: `0.12 mm` on `G2`, `1.50 mm` on `G4`) |
| Flow & Reynolds parameters | `U_inf = 1.0 m/s`, `rho = 1.0 kg/m^3`, `nu = 2.0e-7 m^2/s`, unit Reynolds number `Re/L = U_inf / nu = 5.0e6 m^-1` (plate-length `Re_L = 1.0e7` for `L = 2.0 m`), `k-omega SST Automatic` |
| Boundary conditions | `velocityInlet` (`1.0 m/s`), upstream `symmetry` (`0.333 m`), `no-slip wall` (`2.000 m`), `pressureOutlet` (`p = 0`) on both outlet and top boundary (`1.000 m` height) in this derived setup |
| Wall `y+` (nominal / computed) | `G2`: nominal `~11`, computed plate-wide area-averaged `11.23`; `G4`: nominal `~141`, computed area-averaged `141.08` |
| Parity & performance (`MPI-1`) | Production `steadyCoupled` native convergence exit (`exit=0`): `4.58x` (`G2`) / `2.94x` (`G4`), `1.18x` / `1.22x` RSS; `Cf`/`Cd`/`y+` max relative diff `3.838e-7` (`<= 3.84e-7`; plotted prototype `P1`/`P2` max diff `3.922e-7`, `<= 3.93e-7`) |

<details>
<summary>Computational Domain, Boundary Conditions & Near-Wall Grid Comparison (NASA TMR 2DZP)</summary>

![NASA TMR 2DZP flat plate boundary conditions and near-wall mesh spacing](assets/mesh-flat-plate.png)

</details>

**Developing Boundary-Layer Field, Streamwise Profiles & Law of the Wall (`G2`, `MPI-1`)**: Rendered from the converged `G2` solution (`exit=0`, vertical axis magnified for visibility), alongside streamwise `u/U_inf` profiles at four stations and a wall-coordinate profile at `x = 1.334 m` (nearest grid station to `Re_theta = 10,000`, `Re_theta = 10,040`). In the law-of-the-wall panel, friction velocity is computed from the local wall skin friction `u_tau = sqrt(q_inf * Cf(x))` (`q_inf = 0.5 Pa`), giving a local first-cell `y+ = 10.65` at `x = 1.334 m` (distinct from the plate-wide area-averaged `y+ = 11.23`), compared against the standard log law `u+ = (1/0.41) ln(y+) + 5.0` under `k-omega SST Automatic` wall treatment as an internal near-wall consistency check rather than independent experimental validation.

![NASA TMR 2DZP developing boundary layer, near-wall zoom, streamwise velocity profiles, and law-of-the-wall comparison](assets/field-flat-plate.png)

**Streamwise `Cf` Distribution & Iterative `Cd` Convergence**: Streamwise distributions of the local skin-friction coefficient (`Cf x 1000` vs. `x (m)`) and convergence histories of the integrated drag coefficient (`Cd x 1000` vs. outer iteration) on `G2` and `G4` (plot label `C2` denotes the flat-plate suite, `P1` is `Block-DILU`, `P2` is `CPR + Block-DILU`).

![Streamwise Cf distribution and Cd convergence history on the turbulent flat plate](assets/validation-flat-plate-cf.png)

---

### Fundamental CFD Benchmarks

#### Differentially Heated Cavity

This case verifies buoyancy-driven natural convection across `Ra = 10^3`–`10^6` (`Pr = 0.71`), testing solver parity against `SIMPLE` and external accuracy against the de Vahl Davis reference.

- **`96 x 96` stretched grid (`Ra = 1e6`)**: Wall-averaged `Nu = 8.8334`, differing by `+0.186%` from the external de Vahl Davis reference (`8.817`), with coupled speedup `2.50x` (`MPI-1`) / `1.79x` (`MPI-4`) and peak RSS ratio `1.15x` / `1.03x`. Tracer advection below is rendered at `8x` simulated speed.
- **`48 x 48` stretched grid (`Ra = 10^3, 10^5, 10^6`, `MPI-4`)**: Coupled and same-grid `SIMPLE` wall-averaged `Nu` agree within `<= 5.7e-7` relative difference (`+0.000057%`, `+0.000042%`, `+0.000025%`; mean `Nu = 1.11740`, `4.52219`, `8.85907`).

<details>
<summary>Physical Setup, Sampling Lines & Wall-Clustered Cavity Grids (48 x 48 & 96 x 96)</summary>

![Differentially heated cavity physical setup, sampling locations, and 48x48 / 96x96 stretched grids](assets/mesh-natural-convection.png)

</details>

![Buoyancy-driven circulation in a differentially heated cavity](assets/buoyant-flow.webp)

Links: [Natural Convection PNG](assets/natural-convection.png) | [Circulation MP4](assets/buoyant-flow.mp4)

![Differentially heated cavity local Nusselt number and vertical velocity profiles](assets/validation-natural-convection-profiles.png)

---

#### Lid-Driven Cavity

This case checks discrete fixed-point agreement between steady block-coupled and segregated algorithms, compares transient BDF2 performance against PIMPLE, and evaluates preconditioner sensitivity under mesh refinement.

Structured Cartesian square cavity (`rho = 1.0`, `mu = 0.001`, moving top lid `U = 1.0 m/s`, stationary no-slip walls, `Re = 1000`). Three distinct tests use this geometry family:

| Test | Purpose & Verified Result |
|---|---|
| Steady fixed-point parity (`16 x 16`, `Re = 1000`) | Verifies discrete equivalence of `steadyCoupled` vs. segregated `SIMPLE`: relative velocity norm difference `< 1.88e-10`, first-sweep true residual `<= 6.74e-12` when substituting the converged `steadyCoupled` field back into frozen `SIMPLE`, and `2.39x` steady wall-clock speedup |
| Transient 36-step run (`MPI-1` / `MPI-4`) | Compares `4x4` block-coupled `BDF2` against segregated `PIMPLE` (`2.13x` / `2.04x` median speedup across three paired runs; measured in `v13.3`, regression-verified in `v13.4`) |
| `8 x 8` to `64 x 64` refinement (`MPI-4`) | Evaluates `CPR-AMG` vs. `Block-DILU` iteration scaling under mesh refinement (see [CPR-AMG Preconditioner Scaling](#cpr-amg-preconditioner-scaling)) |

The velocity streamlines and centerline profiles below are plotted from the converged `16 x 16` (`256`-cell) `Re = 1000` fixed-point solution (`exit=0`, `gen 297`). This `16 x 16` mesh serves for discrete fixed-point parity verification and flow-field illustration; these results do not independently establish mesh independence or high-accuracy physical prediction at `Re = 1000`.

![Lid-driven cavity Cartesian refinement ladder, converged 16x16 Re=1000 velocity streamlines, and centerline velocity profiles](assets/field-lid-driven-cavity.png)

---

#### Rotating Annulus

This case verifies temporal discretization order (`Euler` and `BDF2`), dynamic geometric conservation law (GCL), and freestream preservation on a rotating non-conformal sliding-mesh interface (`MPI-4`).

Concentric rotating/stationary annulus (`76` cells: `32` rotating `GID 1-32` + `44` stationary `GID 33-76`; `rho = 1.0`, `mu = 0.01`, `omega = 1.0 rad/s` around `+Z`, cylindrical AMI `ami0`/`ami1`; plot header `S1` denotes this transient verification suite, distinct from NREL sweep `S1`). Volume-weighted rotor velocity RMS error across `dt = 0.04, 0.02, 0.01 s` against `0.0025 s` reference trajectories shows segregated `PIMPLE` and `4x4` block-coupled errors agreeing within `2e-10 m/s` (relative difference `< 3e-6`), with freestream preservation `<= 4.14e-14 m/s` and `GCL <= 3.29e-15`, recovering first-order `Euler` (`1.010 / 1.005`) and second-order `Backward (BDF2)` (`1.939 / 2.005`) convergence.

<details>
<summary>Concentric Annulus Mesh, Non-Conformal Cylindrical AMI & Verification Protocol</summary>

![Rotating annulus concentric mesh, non-conformal cylindrical AMI zoom, and temporal verification protocol](assets/mesh-rotating-annulus.png)

</details>

![Euler and BDF2 temporal refinement on a rotating annulus](assets/validation-temporal-order.png)

---

## Solver Performance Benchmarks

Full benchmark tables, build and regression summaries, memory ratios, and verification disclosures are available in [`docs/benchmarks.md`](docs/benchmarks.md).

### Steady Block-Coupled vs. Segregated SIMPLE

| Case | Mesh / Parallelism | Wall-Clock Speedup | Peak RSS Ratio | Key Accuracy / Conservation Metric |
|---|---|---:|---:|---|
| [Liquid-cooled microchannel heat sink](#liquid-cooled-microchannel-heat-sink) (CHT) | 1.59M hex, MPI-16 | `3.03x` (`5,630 -> 1,861 s`) | `1.25x` | `dT_max = 0.016 K`, `dPt = +0.056%`, interface imbalance `3.29e-15` |
| Coarse liquid-cooled heat sink (CHT) | 357k poly, MPI-16 | `5.35x` (`1,762 -> 329 s`) | `1.22x` | `dT_max = 0.006 K`, `dPt = -0.111%`, interface imbalance `2.72e-15` |
| High-conductivity-ratio heat sink (CHT) | 14k poly, MPI-4 | `5.90x-6.09x` | `1.00x-1.01x` | `dT_max = 1.57e-5 K`, interface imbalance `9.43e-16` |
| Isothermal heat sink fluid domain | 1.18M hex, MPI-16 | `2.85x` (`2,362 -> 829 s`) | `1.54x` | `dPt` and `y+` relative difference `<= 0.089%` |
| [NASA TMR 2DZP flat plate](#nasa-tmr-2dzp-turbulent-flat-plate) (two grids) | 2D SST, MPI-1 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | `Cf / Cd / y+` max relative difference `<= 3.84e-7` (production) |
| [NACA 0012 airfoil](#naca-0012-airfoil) (10 deg, two grids) | 2D SST, MPI-4 | `3.44x` / `7.76x` (benchmark convergence criterion) | `1.18x` / `1.15x` | Matched-residual (`Rk20 ~ 6e-7`) `Cm` difference `0.00778%` |
| [Differentially heated cavity](#differentially-heated-cavity) (`Ra = 1e6`) | `96 x 96`, MPI-1 / MPI-4 | `2.50x` / `1.79x` | `1.15x` / `1.03x` | Wall-averaged `Nu = 8.8334` (`+0.186%` vs. de Vahl Davis `8.817`) |
| Dual-AMI axial fan (MRF) | 139k cells, MPI-8 | `1.95x` (`1,963 -> 1,006 s`) | - | Load difference `<= 0.445%`, AMI flux error `7.11e-15 kg/s` |
| [Centrifugal pump](#centrifugal-pump) (MRF) | 144k cells, MPI-8 | `1.56x` equal-step / `3.08x` 100-step stability window | - | Converges in 539 steps (`exit=0`; segregated hit 1,500-step limit) |

### Transient Block-Coupled BDF2 vs. Segregated PIMPLE

*Benchmark provenance: Wall-clock timings and peak RSS ratios below were measured during **`v13.3`** qualification across three alternating paired runs (`S->D`, `D->S`, `S->D`). In **`v13.4`**, all seven `v13.3` transient block-coupled paths and `Gate 0` segregated transient cases passed byte-exact numerical regression checks without re-timing the three-pair performance suite.*

| Case | Parallelism | Median of Three Paired Runs | Maximum Peak RSS Ratio | Key Metric |
|---|---|---:|---:|---|
| [Rotating annulus](#rotating-annulus) temporal order | MPI-4 | - | - | Euler order `1.005-1.010`, BDF2 order `1.939-2.005`, `GCL = 3.29e-15` |
| [Lid-driven cavity](#lid-driven-cavity) (36 steps) | MPI-1 / MPI-4 | `2.13x` / `2.04x` | `1.18x` / `1.07x` | Mean outer sweeps `8 -> 3.14`, `uL2 <= 0.094%` |
| [Centrifugal pump](#centrifugal-pump) sliding (12 steps) | MPI-8 | `3.67x` (`2.30x` strict step tolerances) | `1.24x` | `dPt = 0.085%`, torque `0.325%`, AMI `3.55e-15 kg/s`, `GCL = 2.06e-16` |
| 3-AMI axial rotor sliding (12 steps) | MPI-8 | `1.81x` (`1.45x` strict step tolerances) | `1.25x` | Thrust `0.188%`, torque `0.487%`, AMI `1.78e-15 kg/s`, `GCL = 3.24e-16` |

### CPR-AMG Preconditioner Scaling

This study isolates linear-preconditioner iteration scaling under driven-cavity mesh refinement (`8 x 8` to `64 x 64`, `MPI-4`, relative inner tolerance `1e-6`, structured Cartesian grids; see [Lid-Driven Cavity](#lid-driven-cavity) for the `16 x 16` `Re = 1000` fixed-point benchmark). `P2` (`CPR + Block-DILU`) keeps mean `FGMRES` iterations between `13.2` and `19.8` across this refinement range, whereas `P1` (`Block-DILU` alone) hits the `120`-iteration cap on `64 x 64`.

![CPR-AMG vs. Block-DILU scaling under mesh refinement on MPI-4](assets/validation-cpr-amg-scaling.png)

---

## Known Boundaries

- **Scope limits**: Open-external large-rotor steady block coupling (`steadyCoupled`), rotating CHT, non-conformal thermal block coupling, radiation, variable properties, and compressible flows are outside the current qualified scope.
- **High-head pump equal-budget qualification**: On a separate `259k`-cell extreme-pressure centrifugal pump case (distinct from the `144k`-cell pump above), coupled vs. segregated runs complete `1,500` equal-budget steps with `1.34% / 1.27%` pressure-rise/torque window difference, while local peak `k` and eddy-viscosity clipping remain elevated and are tracked separately from bulk load agreement.
