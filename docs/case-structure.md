# Case Structure

Every OpenFOAM case — tutorial or your own — has the same three directories. Learn
them once and any case becomes readable; only the _contents_ change from case to case.

```
<case>/
├── 0/            what the fields start as      (initial + boundary conditions)
├── constant/     what does not change          (mesh, fluid properties, gravity)
└── system/       how the solver behaves        (run control, schemes, linear solvers)
```

| Directory   | Read by            | Question it answers                                              |
| ----------- | ------------------ | ---------------------------------------------------------------- |
| `0/`        | solver, at startup | Where does the flow _start_ from, and what happens at the edges? |
| `constant/` | solver, throughout | What is being simulated — which mesh, which fluid?               |
| `system/`   | solver + utilities | How is it discretised, solved, and written out?                  |

Everything else in a case directory is either a convenience script or output.

---

## `0/` — initial and boundary conditions

One file per solved field, named after the field. Which files you need is decided by
the **solver**, not by you: `simpleFoam` wants `U` and `p`, `interFoam` wants `U`,
`p_rgh` and `alpha.water`, a turbulence model adds `k`, `epsilon` or `omega`, a
thermal solver adds `T`. Run the solver with a file missing and it will tell you
exactly which one.

Every field file has the same three parts:

```c
dimensions      [0 1 -1 0 0 0 0];        // units, see below
internalField   uniform (0 0 0);         // starting value in every cell
boundaryField
{
    inlet   { type fixedValue; value uniform (1 0 0); }
    outlet  { type zeroGradient; }
    walls   { type noSlip; }
    // one entry per patch in constant/polyMesh/boundary
}
```

**`dimensions`** is a seven-element SI exponent vector:

| Position | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| -------- | --- | --- | --- | --- | --- | --- | --- |
| Unit     | kg  | m   | s   | K   | mol | A   | cd  |

So `[0 1 -1 0 0 0 0]` = m/s (velocity), `[0 2 -2 0 0 0 0]` = m²/s² (kinematic
pressure), `[1 -1 -2 0 0 0 0]` = Pa, `[0 0 0 0 0 0 0]` = dimensionless. OpenFOAM
checks these at runtime — a dimension error means you mixed incompatible fields.

**`boundaryField`** must name every patch defined in the mesh, or the run aborts.

Boundary conditions you meet constantly:

| Type                         | Meaning                                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| `fixedValue`                 | Value pinned (Dirichlet) — a prescribed inlet velocity                                             |
| `zeroGradient`               | Gradient is zero (Neumann) — the standard "just leave" outlet                                      |
| `noSlip`                     | Velocity zero at a wall; shorthand for `fixedValue uniform (0 0 0)`                                |
| `empty`                      | **Solve nothing in this direction.** The 2D switch — pairs with a mesh one cell thick              |
| `symmetryPlane` / `symmetry` | Mirror boundary; halves the domain for a symmetric problem                                         |
| `cyclic`                     | Periodic — what leaves one patch enters the paired one                                             |
| `inletOutlet`                | `zeroGradient` on outflow, `fixedValue` (`inletValue`) on backflow. Keeps open boundaries stable   |
| `fixedFluxPressure`          | Pressure gradient adjusted so the wall flux stays zero. The correct wall BC when gravity is active |
| `totalPressure`              | Pins the pressure level at an open boundary                                                        |
| `calculated`                 | Not solved — derived from other fields                                                             |

Two rules worth internalising: **pressure and velocity BCs come in pairs** (a
`fixedValue` velocity inlet goes with a `zeroGradient` pressure, and vice versa —
specifying both over-constrains the problem), and **an incompressible case needs a
pressure reference somewhere**, either a `fixedValue` patch or `pRefCell`/`pRefValue`
in `fvSolution`.

### `0.orig/`

Many tutorials ship `0.orig/` instead of `0/`. That is because a utility such as
`setFields` **overwrites `0/` in place** — without a pristine copy the case would only
be runnable once. `Allrun` starts by calling `restore0Dir`, which copies
`0.orig/` → `0/`, and `Allclean` deletes `0/` but never `0.orig/`.

---

## `constant/` — the mesh and the physics

### `polyMesh/`

The mesh itself: `points`, `faces`, `owner`, `neighbour`, `boundary`. Written by
`blockMesh`, `snappyHexMesh`, or a converter such as `fluentMeshToFoam` — **never
edited by hand**. Not present in a clean case; it appears after meshing.

`boundary` is the one you read: it lists every patch, its `type` (`wall`, `patch`,
`empty`, `symmetryPlane`, `cyclic`) and its face count. This is the list your `0/`
files must match.

### Property dictionaries

Which of these exist depends on the solver:

| File                       | Present when                               | Contains                                                                                                                  |
| -------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `transportProperties`      | Incompressible solvers                     | Viscosity `nu`, density `rho`, transport model; for multiphase, one sub-dictionary per phase plus surface tension `sigma` |
| `thermophysicalProperties` | Compressible / thermal solvers             | Equation of state, `Cp`, thermal conductivity, molecular weight                                                           |
| `turbulenceProperties`     | Almost always                              | `simulationType laminar` \| `RAS` \| `LES`, plus the model name and coefficients                                          |
| `g`                        | Any solver with buoyancy or a free surface | Gravity vector, e.g. `(0 -9.81 0)`. A field object, which is why it is separate                                           |
| `dynamicMeshDict`          | Moving/deforming mesh                      | Mesh motion solver and its settings                                                                                       |

Turning turbulence on is a two-step change: set `simulationType RAS` here **and** add
the model's fields (`k`, `epsilon`/`omega`, `nut`) to `0/`. Forgetting the second half
is the most common beginner error.

---

## `system/` — control and numerics

### `controlDict` — the one you edit most

| Entry                      | Meaning                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| `application`              | Which solver to run. Scripts read it via `getApplication`                                       |
| `startFrom` / `startTime`  | `startTime` = fresh from `0/`; `latestTime` = restart from the newest output                    |
| `stopAt` / `endTime`       | When to stop. For steady solvers this is an iteration count, not seconds                        |
| `deltaT`                   | Time step. With `adjustTimeStep`, only the first one                                            |
| `writeControl`             | `timeStep`, `runTime`, or `adjustable` (nudges the step so writes land exactly on the interval) |
| `writeInterval`            | How often to write — in steps or seconds, per `writeControl`                                    |
| `purgeWrite`               | `0` keeps everything; `N` keeps only the newest N time directories                              |
| `writeFormat`              | `ascii` (readable) or `binary` (smaller, faster)                                                |
| `adjustTimeStep` / `maxCo` | Automatic time step from the Courant number. Essential for transient runs                       |
| `runTimeModifiable`        | `yes` re-reads dictionaries every step — you can change settings mid-run                        |
| `functions`                | Function objects: forces, probes, sampling, residuals — anything computed _while_ solving       |

`#include "someFile"` and `#sinclude "someFile"` inside `functions` pull in a separate
file. **`#sinclude` is a preprocessor directive, not a comment** — the `#` does not
disable anything; it means "include, and stay silent if the file is missing".

### `fvSchemes` — discretisation

One entry per class of term. `default` covers everything not named explicitly.

| Block              | Governs                                                       | Typical                                                                                                        |
| ------------------ | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ddtSchemes`       | Time derivative                                               | `steadyState` for SIMPLE runs; `Euler` (1st order) or `backward` (2nd) for transient                           |
| `gradSchemes`      | Gradients                                                     | `Gauss linear`                                                                                                 |
| `divSchemes`       | Convection — **where accuracy and stability are won or lost** | `upwind` (stable, diffusive), `linearUpwind` (2nd order), `limitedLinear`, `vanLeer` (bounded, for interfaces) |
| `laplacianSchemes` | Diffusion                                                     | `Gauss linear corrected`                                                                                       |
| `snGradSchemes`    | Surface-normal gradients                                      | `corrected` on good meshes; `limited 0.33` on skewed ones                                                      |

If a run diverges, `divSchemes` is the first place to look — dropping to `upwind`
usually stabilises it at the cost of accuracy. If a mesh is non-orthogonal
(`checkMesh` will say), the `corrected`/`limited` entries matter.

### `fvSolution` — linear solvers and coupling

Two parts. **`solvers`** gives each field its linear solver:

| Solver              | Use for                                                                       |
| ------------------- | ----------------------------------------------------------------------------- |
| `GAMG`              | Pressure — geometric-algebraic multigrid, by far the fastest for large meshes |
| `PCG` / `PBiCGStab` | Pressure (small cases) / asymmetric fields                                    |
| `smoothSolver`      | Velocity, turbulence, scalars                                                 |

with `tolerance` (absolute) and `relTol` (relative — set `0` on the final corrector).
Field names accept regex, and `$name` macro-expands another dictionary:

```c
p     { solver GAMG; tolerance 1e-7; relTol 0.05; }
pFinal { $p; relTol 0; }        // same settings, tighter on the last pass
```

**`SIMPLE` / `PIMPLE` / `PISO`** controls the pressure–velocity coupling:

- `SIMPLE` — steady-state. Needs `relaxationFactors` (typically `p 0.3`, `U 0.7`) and
  `residualControl` to decide when it has converged.
- `PISO` — transient, one outer loop, `nCorrectors` pressure corrections per step.
- `PIMPLE` — transient with outer iterations (`nOuterCorrectors > 1`), which allows
  Courant numbers above 1. With `nOuterCorrectors 1` it _is_ PISO.

`nNonOrthogonalCorrectors` should match your mesh quality: `0` for an orthogonal mesh,
`1`–`2` for a snappyHexMesh one.

### Utility dictionaries

Each is read by the utility of the same name, not by the solver:

| File                           | Utility              | Purpose                                                                                                    |
| ------------------------------ | -------------------- | ---------------------------------------------------------------------------------------------------------- |
| `blockMeshDict`                | `blockMesh`          | Build a structured mesh from `vertices`, `blocks`, `edges`, `boundary`. `scale` multiplies all coordinates |
| `snappyHexMeshDict`            | `snappyHexMesh`      | Cut a mesh around STL geometry                                                                             |
| `setFieldsDict`                | `setFields`          | Overwrite field values in a region — how you initialise a water column, a hot patch, a scalar blob         |
| `decomposeParDict`             | `decomposePar`       | Split for parallel: `numberOfSubdomains` and a `method` (`simple`, `scotch`, `hierarchical`)               |
| `sampleDict`, `topoSetDict`, … | the matching utility | Sampling lines/planes, cell selections                                                                     |

---

## Scripts and generated files

`Allrun` and `Allclean` are a tutorial convention, not part of the case format. They
source helper functions from `$WM_PROJECT_DIR/bin/tools/`:

```sh
restore0Dir                        # 0.orig/ -> 0/
runApplication blockMesh           # logs to log.blockMesh, refuses to re-run if it exists
runParallel $(getApplication)      # mpirun with the decomposeParDict count
```

After a run the case also contains:

| Item                  | What it is                                                                                        |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| `<time>/` directories | One per write. All solved fields, plus derived ones (`p`) and restart data (`phi`, the face flux) |
| `<time>/uniform/`     | Time value, step size, function-object state — what makes a restart exact                         |
| `log.<application>`   | Captured output. Where you check residuals, Courant numbers and continuity errors                 |
| `postProcessing/`     | Function-object output — probes, forces, sample sets                                              |
| `processor*/`         | Per-rank decomposed case, from `decomposePar`                                                     |
| `case.foam`           | Empty marker file; ParaView opens it to find the case                                             |

`Allclean` removes all of these and returns the case to the three-directory state at
the top of this page.

---

## Reading an unfamiliar case

1. `system/controlDict` → `application` tells you the solver, which tells you the
   physics and the field set.
2. `constant/` → which property dictionaries exist confirms it (compressible?
   multiphase? gravity?).
3. `0/` → the `boundaryField` entries are the actual problem statement: what drives
   the flow, and where it leaves.
4. `system/blockMeshDict` (or `snappyHexMeshDict`) → the geometry, and whether the
   case is 2D — look for `empty` patches and a one-cell-thick direction.
5. `system/fvSchemes` / `fvSolution` → how hard someone had to work to make it
   converge.

A concrete walkthrough of these files in a real case:
`$FOAM_TUTORIALS/multiphase/interFoam/laminar/damBreak`.
