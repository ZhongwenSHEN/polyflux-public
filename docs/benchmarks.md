# Verification and Benchmark Summary

All results below come from sealed, reproducible runs of PolyFlux (C++20 / MPI, Release builds with `-Wall -Wextra -Werror`). No single-case solver tuning was applied across the unified `steadyCoupled: {}` benchmark suites.

---

## 1. Build Matrix and Regression Integrity (`v13.4`)

| Check | Result |
|---|---|
| Independent cold builds (`M0`-`M4`, `M3_strict`, `M3_release`, baseline) | `8/8` pass, `0` warnings, `0` errors, `38` static libraries, `71` ELFs `ldd -r` clean |
| Standalone and combined public header compile check | `46/46` pass |
| Unfiltered cold CTest suite | `233/233` pass (`0` failures, `0` skips, `0` timeouts) |
| Release (`-DNDEBUG`) runtime contract tests | `13/13` pass |
| Byte-exact zero-regression suite vs. `v13.3` baseline | `17/17` cases identical (digests, histories, manifests, shards) |
| Historical checkpoint isolation (4 legacy sources, dual build modes) | `8/8` self-read pass; `32/32` rejected cleanly with exit code `6` |
| Exact suffix restarts (multi-region CHT, thermal contact, sliding) | `6/6` byte-exact match |
| Frozen quantitative limit checks (unrounded decimal comparison) | `123/123` pass |

---

## 2. Steady Block-Coupled (`steadyCoupled: {}`) vs. Segregated SIMPLE

### 2.1 Multi-Region CHT and Buoyancy (`v13.4`)

| Case | Mesh / Ranks | Steps (Coupled) | Wall Time (s) | Speedup | Peak RSS Ratio | `dT_max` (K) | `dPt` Diff | Outer Heat Rel. Error (window worst) | Interface Imbalance |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Liquid-cooled microchannel heat sink | 1.59M hex, MPI-16 | 279 (1 retry) | 1,860.84 | `3.026x` | `1.250x` | 0.01626 | +0.0557% | `9.961e-6` (decays to `3.533e-6`) | `3.287e-15` |
| Coarse liquid-cooled heat sink | 357k poly, MPI-16 | 227 | 329.21 | `5.351x` | `1.218x` | 0.00600 | -0.1114% | `1.508e-6` | `2.721e-15` |
| High-conductivity-ratio heat sink (8-step win) | 14k poly, MPI-4 | 52 | 7.42 | `6.086x` | `1.010x` | `1.549e-5` | +0.00049% | `1.204e-6` | `9.426e-16` |
| High-conductivity-ratio heat sink (15-step win) | 14k poly, MPI-4 | 59 | 7.68 | `5.903x` | `0.997x` | `1.573e-5` | +0.00049% | `1.204e-6` | `9.426e-16` |
| Natural convection cavity (`Ra = 1e6`) | `96 x 96`, MPI-1 / MPI-4 | - | - | `2.495x` / `1.793x` | `1.146x` / `1.030x` | - | - | `Nu = 8.8334` (`0.186%` vs. `8.817`) | - |
| Mixed convection CHT channel (`Ri = 1`) | 2D CHT (1,920 cells) | - | - | `1.313x` | `1.010x` | `7.14e-8` (main); `1.03e-7` (split finite) | - | - | - |

Three-region cold plate (`R" = 0` and `R" = 2e-4 m^2 K/W`) cross-family temperature differences are `<= 1.381e-7 K`, with interface imbalance `<= 3.639e-16`. Closed-domain buoyancy gauge-shift tests confirm `1e-12 K` affine hydrostatic invariance in `steadyCoupled`.

### 2.2 Isothermal Conformal and Rotating MRF/AMI Benchmarks (`v13.0`-`v13.1`)

| Case | Mesh / Ranks | Speedup | Peak RSS Ratio | Key Verification |
|---|---|---:|---:|---|
| Liquid-cooled heat sink fluid domain | 1.18M hex, MPI-16 | `2.78x-2.85x` (`2,362 -> 829 s`) | `1.54x` | Native exit `0`, `dPt` & `y+` max diff `<= 0.089%` |
| NASA TMR 2DZP flat plate (two grids) | 2D SST, MPI-1 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | Native exit `0`, `Cf / Cd / y+` max diff `<= 3.84e-7` (production; prototype `<= 3.93e-7`) |
| NACA 0012 airfoil (10 deg, two grids) | 2D SST, MPI-4 | `3.44x` / `7.76x` (benchmark convergence criterion) | `1.18x` / `1.15x` | Matched-residual (`Rk20 ~ 6e-7`) `Cm` diff `0.00778%` |
| Dual-AMI axial fan (MRF) | 139k cells, MPI-8 | `1.95x` (`1,963 -> 1,006 s`) | - | Load diff `<= 0.445%`, AMI net error `7.11e-15 kg/s` |
| High-head centrifugal pump (MRF) | 144k cells, MPI-8 | `1.56x` equal-step / `3.08x` 100-step stability window | - | 539 steps exit `0`, zero rejections (segregated hit 1,500) |
| Extreme-pressure centrifugal pump (MRF, equal budget) | 259k cells, MPI-8 | `1.01x-1.03x` (1,500 steps) | - | 0 rejections; 500-step window `dPt = 1.34%`, torque `1.27%`; local `k`/clipping elevated |

#### NACA 0012 Convergence Criteria, `exit=7`, `Rk20`, and Timing Scope

- **`exit=7` definition (`Nonconvergence`)**: The solver reached its configured outer iteration cap (`maximumOuter`) without satisfying the strict native exit window (`minimumConvergedWindow = 50`, `residual <= 1e-8`, `massBalance <= 1e-10`, plus the airfoil torque engineering gate). It is not a divergence/crash, and is not claimed as native convergence.
- **Benchmark convergence criterion (used for `3.44x` / `7.76x`)**: Applied identically to cold-start `steadySimple` (`S`) and `steadyCoupled` (`P2`) on `MPI-4` under the same physical setup: (i) trailing `20`-step peak initial true residual across all equations `<= 1e-5` and `L1` mass defect `<= 1e-8 kg/s`, and (ii) trailing `100`-step first-half vs. second-half mean differences `<= 2e-5` (`Cl`), `<= 5e-6` (`Cd`), `<= 1e-5` (`Cm`), with peak-to-peak band `<= 4x` each limit.
- **Timing start/end and subjects**: Measured from process cold start to the first 10-iteration terminal sample after crossing the common criterion above — `G1`: `steadySimple` `5,581` steps (`1,087.38 s`) vs. `steadyCoupled` `1,998` steps (`316.38 s`, **`3.437x`**); `G3`: `steadySimple` `2,237` steps (`502.86 s`) vs. `steadyCoupled` `387` steps (`64.80 s`, **`7.760x`**). Full-budget runs (`G1`: `5,800` / `5,400` steps; `G3`: `2,500` / `1,800` steps) all exit with `7`; native-exit speedup is not claimed.
- **`Rk20` definition and matched-residual comparison**: At each outer iteration, take the maximum initial true residual across `k` sub-sweeps, then take the peak over the trailing `20` outer iterations (`Rk20`). Pairing deep `G1` `steadySimple` (`step 13,200`, `Rk20 = 5.990e-7`) against `steadyCoupled` (`step 4,350`, `Rk20 = 5.917e-7`) yields `Cm` relative diff `0.00778%` (`Cl`: `3.29e-4%`, `Cd`: `8.75e-4%`, velocity `L2` diff `6.69e-5`). At first benchmark-criterion crossing, `Cm` tail differences remain `0.589%` (`G1`) and `0.106%` (`G3`), showing that 100-step load stability alone does not prove deep fixed-point coincidence.
- **Physical-field figure provenance**: `assets/field-naca-0012.png` is rendered from separate `8,000`-iteration `steadySimple` runs (`G1` / `G3`, `k-omega SST Automatic`), which also end at `exit=7` (momentum/pressure residuals `~1e-10`–`1e-11`, continuity `~3e-13`, `k` residual `~4.6e-6`).

---

## 3. Transient Block-Coupled BDF2 vs. Segregated PIMPLE (`v13.3` Timings; `v13.4` Regression-Verified)

Three-pair alternating timings (`S->D`, `D->S`, `S->D`) on isolated physical cores were measured during **`v13.3`** qualification. In **`v13.4`**, all seven `v13.3` transient block-coupled paths (`S1`–`S3`) and `Gate 0` (`transientPiso`, `transientPimple`, `sliding`) passed byte-exact numerical regression checks; the three-pair timing suite was not re-measured in `v13.4`. Strict step-tolerance timings (`2.301x`, `1.448x`) use `trueResidual = 1e-3`, `continuityAbsolute = 1e-6`, `continuityRelative = 0`.

| Case | Segregated (s) | Block-Coupled (s) | Median of Three Paired Runs | Maximum Peak RSS Ratio | Accuracy / Conservation |
|---|---:|---:|---:|---:|---|
| Rotating annulus temporal order | - | - | - | - | Euler `[1.0104, 1.0047]`, BDF2 `[1.9390, 2.0047]`, freestream `<= 4.14e-14 m/s`, `GCL = 3.293e-15` |
| Driven cavity, MPI-1 (36 steps) | `14.12 / 14.19 / 14.18` | `6.64 / 6.66 / 6.75` | `2.126x` | `1.180x` | `uL2 = 0.094%`, `pL2 = 0.077%`, shear `0.0021%`, outer sweeps `8 -> 3.14` |
| Driven cavity, MPI-4 (36 steps) | `5.57 / 5.53 / 5.56` | `2.67 / 2.72 / 2.72` | `2.042x` | `1.070x` | `uL2 = 0.062%`, `pL2 = 0.039%`, shear `0.0023%`, outer sweeps `8 -> 3.14` |
| Centrifugal pump sliding, MPI-8 (12 steps) | `582.35 / 583.19 / 582.46` | `158.75 / 158.60 / 159.27` | `3.668x` (`2.301x` strict) | `1.239x` | `dPt = 0.085%`, torque `0.325%`, phase shift `0 deg`, AMI `3.553e-15 kg/s`, `GCL = 2.058e-16` |
| 3-AMI axial rotor sliding, MPI-8 (12 steps) | `372.55 / 376.81 / 372.16` | `206.14 / 206.03 / 207.90` | `1.807x` (`1.448x` strict) | `1.248x` | Thrust `0.188%`, torque `0.487%` (shift `-5 deg`; `0 deg` strict), AMI `1.776e-15 kg/s`, `GCL = 3.236e-16` |

---

## 4. Comparisons with Fluent 22.1 and Public Benchmarks

### 4.1 1.59M-Cell Liquid-Cooled Microchannel Heat Sink (Same Mesh, Same Physics)

| Metric | PolyFlux (segregated baseline) | Fluent 22.1 | Relative / Absolute Diff |
|---|---:|---:|---|
| Outlet mass-weighted temperature rise | `1.437254 K` | `1.437250 K` | `+0.000272%` |
| Channel wall `y+` (mean / P95 / max) | `0.89445 / 1.37965 / 1.85485` | `0.93664 / 1.37919 / 1.80614` | P95 diff `+0.033%` |
| Baseplate peak temperature | `408.119 K` | `400.698 K` | `+7.421 K` (`+7.369%` on rise above `300 K`) |

Forensic single-factor attribution shows that `90.1%` (`+6.686 K`) of the peak-temperature gap stems from near-wall `k-omega SST` `omega` treatment affecting interior turbulent thermal diffusion. The remaining gap includes outlet backflow (`+0.734 K`) and wall-law/discretization residuals.

### 4.2 NREL Phase VI Wind Turbine (`1,648,601` Cells, 3 AMI, `7 m/s`, `~72 rpm`)

- **Full-revolution sliding conservation**: `72/72` steps accepted (`5 deg/step`), zero rejections, maximum dynamic `GCL = 7.870e-16`, net mass-flux errors across the three AMI interfaces `1.14e-13`, `1.14e-13`, and `7.11e-15 kg/s`.
- **Single-revolution mean loads vs. experimental steady loads**: First-revolution mean thrust (`996.85 N`) and mean torque (`473.30 N m`) differ from experimental steady measurements (`1,150.0 N`, `-13.32%`; `796.0 N m`, `-40.54%`). Only one revolution has been computed and a periodic wake state has not yet been established; current results are insufficient to confirm cycle-averaged experimental load accuracy. Incomplete periodicity may contribute to the offset, alongside other numerical and modeling differences.
- **Outer-sweep sensitivity (`35 deg` phase vs. Fluent)**: All PolyFlux sensitivity runs share a common native MRF checkpoint (`G1915`, `0 deg: 1,236.1 N / 789.4 N m`), whereas the Fluent reference (`A5`, `0 deg: 1,170.5 N / 732.8 N m`) starts from its independently computed MRF field. Under strong under-relaxation, increasing outer sweeps from `20` to `60` shifts `35 deg` instantaneous shaft torque from `683.92 N m` (`-10.76%`) to `759.66 N m` (`-0.88%` vs. Fluent `766.40 N m`). This phase comparison applies solely to the `35 deg` snapshot and does not represent cycle-averaged or experimental error.

---

## 5. Disclosures

- **Visualization data provenance**:
  - Geometry and mesh plates in `assets/` are rendered directly from unmodified mesh exports (`PolyPrism`, ANSYS Fluent Meshing, NASA TMR-derived grids, and structured verification grids).
  - Physical-field figures and animations use saved PolyFlux solution fields (shaded 3D surfaces interpolate adjacent cell values at mesh vertices, section plots interpolate within each material domain, and streamlines/tracers are integrated from saved velocity fields; the solid-solid thermal contact normal profile plots discrete cell-center temperatures per region without cross-material interpolation). The NREL Phase VI animation pairs time-resolved 72-step thrust/torque histories with the `360 deg` blade pressure snapshot.
  - Quantitative verification curves are plotted directly from archived verification records.
- **NASA TMR 2DZP parameters & parallelism**: Primary solver manifests confirm `MPI-1` execution (`plannedRankCount: 1`), `U_inf = 1.0 m/s`, `rho = 1.0 kg/m^3`, `nu = 2.0e-7 m^2/s`, unit Reynolds number `Re/L = U_inf / nu = 5.0e6 m^-1` (`Re_L = 1.0e7` for `L = 2.0 m`, upstream symmetry `0.333 m`). The `assets/field-flat-plate.png` law-of-the-wall profile samples `x = 1.334 m` (`Re_theta = 10,040`), computing `u_tau = sqrt(q_inf * Cf(x))` with local first-cell `y+ = 10.65` (distinct from plate-wide area-averaged `y+ = 11.23`) against `u+ = (1/0.41) ln(y+) + 5.0` under `k-omega SST Automatic` wall treatment.
- **High-head pump local turbulence**: On the 259k-cell extreme-pressure centrifugal pump, equal-budget load metrics meet window criteria, but local `k` peak and eddy-viscosity clipping differences remain elevated and are not claimed as locally converged turbulence equivalence.
- **Hardware dependency**: Performance ratios depend on hardware, MPI layout, and mesh topology; the tables above report measured wall-clock ratios from identical machines and core counts.
