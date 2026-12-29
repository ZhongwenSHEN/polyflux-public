# PolyFlux Architecture Summary

This document summarizes the module layering, numerical algorithms, and restart/conservation invariants of PolyFlux `v13.4`.

## 1. Acyclic Layered Kernel (L0-L12)

Dependencies flow strictly downward from application drivers to base types and mesh topology:

| Layer | Responsibility |
|---|---|
| `L0-L1` | Core scalar/vector/index types, unstructured polyhedral mesh topology (`PolyMesh`), face-cell connectivity, geometric metrics |
| `L2` | Volume/surface field containers and boundary patch field abstractions |
| `L3` | LDU sparse matrix storage (OpenMP-ready) and finite-volume discretization operators |
| `L4` | Equation source terms, Krylov linear solvers (PCG / BiCGStab / FGMRES), mesh I/O & sanitization, segregated SIMPLE |
| `L5` | Weighted least-squares (WLSQ) gradients, Barth-Jespersen and Venkatakrishnan limiters, high-order convection (`linearUpwind`, TVD), PISO/PIMPLE |
| `L6` | `k-omega SST` RANS turbulence, `y+`-adaptive `Automatic` wall treatment, porous media coupling, engineering post-processing |
| `L7` | MPI distributed mesh partitioning (SFC / PT-Scotch), halo exchange, agglomeration AMG, distributed Krylov solvers, parallel VTK/PVTU output |
| `L8` | Multiple Reference Frame (MRF) rotating machinery terms and frame-aware coupling |
| `L9` | Energy transport, harmonic thermal diffusivity, multi-region conformal CHT and solid-solid thermal contact |
| `L10` | Two-phase Volume of Fluid (VOF) transport |
| `L11` | Native Fluent XF/CFF mesh import, `strict` / `stabilised` geometry admission, declarative JSON case configuration, runtime monitoring, `CFDRST1` checkpointing |
| `L12` | Non-conformal AMI (`plane` / `coaxialCylinder`), rigid-body sliding meshes with sparse minimum-norm GCL, axisymmetric mixing plane, `4x4` BSR coupled solver |

Codebase footprint (`v13.4`): approximately `78.4k` lines of core C++20 across `46` independently compilable public headers and `111` implementation/internal `.cpp`/`.inc` files, organized into `38` static libraries and verified by `233` CTest targets.

## 2. Block-Coupled Pressure-Velocity Solver (`4x4` BSR)

In `steadyCoupled` mode, the momentum and continuity equations are assembled into a single `4x4` block sparse row (BSR) linear system solved with right-preconditioned `FGMRES`:

- **Preconditioning**: `CPR-AMG + Block-DILU` (default) or `Block-DILU`. In steady conformal thermal problems, a dedicated symmetric positive-definite (SPD) V-cycle handles the pressure complement projection.
- **Adaptive inner tolerance**: Global mass defect `M` (kg/s) is accumulated over owned cells each accepted iteration. When `M` stalls relative to the configured `massBalance` target as residuals drop, the inner solver switches smoothly from a coarse tolerance (`0.03`, cap `32`) to a fine tolerance (`min(coarse, 0.001)`, cap `max(coarse, 80)`).
- **CFL & rollback**: Each outer iteration allows up to 8 guarded linear/physical attempts with CFL shrink on rejection and zero state commit on failed trials.
- **Scalar isolation**: Under `k-omega SST`, optional pseudo-transient storage acts strictly on `k` and `omega` without double-counting inside the pressure-velocity block.
- **Transient block coupling (`transientBlock`)**: Extends the `4x4` block solver into `transientPimple` for BDF2/Euler integration on both conformal domains and rigid-body rotating sliding meshes, reducing outer corrector sweeps substantially relative to segregated PIMPLE.

## 3. Multi-Region Conformal CHT and Contact Resistance

For any conformal thermal interface pair (fluid-solid or solid-solid) with face area `A`, cell-center-to-face normal distances `d1`, `d2`, thermal conductivities `k1`, `k2`, and contact resistance per unit area `R"` (`m^2 K/W`, `0` for ideal contact):

```text
G = A / (d1 / k1 + R" + d2 / k2)
Q = G * (T1 - T2)      Q1 = +Q      Q2 = -Q
T1,w - T2,w = Q * R" / A
```

- Each interface face evaluates a single signed heat flux `Q`, guaranteeing interfacial energy conservation to machine precision (`~1e-15` relative imbalance).
- Steady graph connectivity verifies that every thermal component contains at least one effective temperature anchor (fixed temperature, positive-`h` convection, or fixed-temperature velocity inlet) before solving or during `--validate-only`.
- Boussinesq buoyancy couples temperature into the momentum body force as `b_u = -rho * V * beta * (T - T_ref) * g` via nonlinear block Gauss-Seidel iterations, tracking lag ratio `R_lag` and subtracting the affine hydrostatic baseline in closed domains without a fixed-pressure boundary.

## 4. Non-Conformal AMI and Rigid-Body Sliding Meshes

- Analytical charts (`plane` and `coaxialCylinder`) construct virtual overlapping polygon fragments across non-conformal interfaces without modifying native boundary zones.
- Rigid-body rotation updates sliding frames via `theta(t) = initialAngleRadians + omega * (t - referenceTime)` with ALE flux assembly and sparse minimum-norm geometric conservation law (`rotorGcl`) correction, preserving GCL closure at `1e-16` to `1e-15`.

## 5. Declarative Configuration and `CFDRST1` Checkpoints

- Case configurations are parsed with strict RFC 8259 JSON grammar, RFC 6901 pointer diagnostics, finite-number checks, and canonical SHA-256 digests (`canonicalDigest`) binding exact IEEE-754 binary64 bits and semantic enum/field layouts.
- Distributed binary checkpoints (`CFDRST1`) store per-rank field payloads plus versioned control-state compatibility sections (preventing silent mismatches across solver modes, scaling settings, interface charts, or contact definitions).
- `exactResume` requires matching control and partition fingerprints and reproduces un-restarted suffixes byte-for-byte; `warmStart` explicitly resets controller history when switching compatible steady modes.
