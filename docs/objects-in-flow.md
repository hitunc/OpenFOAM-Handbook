# Objects in the Flow

How to put a solid body inside the fluid — a wall, an obstacle, a spinning propeller, a
floating box. There is no single "add an object" command in OpenFOAM. What you do
depends on two questions:

1. **How does the object enter the mesh?** Every solid is a hole in the mesh whose
   surface is a patch. That part is the same for everything below.
2. **Does it move, and who decides how?** Not at all, by a rule you write, or by the
   flow itself.

Answer those two and the rest follows.

> All class names on this page were checked against the v2512 source in
> `$FOAM_SRC`. Names moved between releases — see [Deprecated names](#deprecated-names)
> before copying anything from an older tutorial or forum post.

---

## 1. Getting the object into the mesh

The object is not an entity you declare. You **remove its volume from the mesh**, and
the surface left behind becomes a patch you name. Three ways, in order of effort:

### Leave a gap in `blockMesh`

For box-like shapes. You simply do not define a block where the object is. The
`damBreak` obstacle is exactly this: five blocks with a deliberate hole between them.
Cheap, perfectly hexahedral, but limited to shapes you can build from blocks.

### `topoSet` + `subsetMesh`

Mesh the full domain, select the cells the object occupies, then delete them and turn
the exposed faces into a patch. This is how the floating-box tutorial does it:

```sh
blockMesh
topoSet                                          # system/topoSetDict selects cell set "c0"
subsetMesh -overwrite c0 -patch floatingObject   # remove them, name the new patch
```

Good middle ground: still a structured mesh, but the shape comes from a `topoSetDict`
selection (`boxToCell`, `cylinderToCell`, `surfaceToCell`, …) rather than block
topology.

### `snappyHexMesh`

For real geometry. Put an STL/OBJ in `constant/triSurface/`, describe it in
`system/snappyHexMeshDict`, and snappyHexMesh castellates the background mesh around
it, snaps the cells to the surface, and optionally adds boundary layers. The patch
name comes from the dictionary.

### Then give the patch its boundary conditions

Whatever route you took, the object is now a patch. In `0/`:

```c
// 0/U
floatingObject { type noSlip; }
// 0/p  (or p_rgh)
floatingObject { type zeroGradient; }        // fixedFluxPressure if gravity is active
```

If the object never moves, **you are done**. Everything below is about motion.

---

## 2. How motion is organised

Motion is configured in `constant/dynamicMeshDict`, and it has **three levels**. Most
confusion about OpenFOAM's dynamic meshes comes from mixing them up.

```c
dynamicFvMesh            dynamicMotionSolverFvMesh;   // 1. what kind of mesh
motionSolver             solidBody;                   // 2. who computes the motion
solidBodyMotionFunction  rotatingMotion;              // 3. which prescribed function
```

### Level 1 — `dynamicFvMesh`

The mesh type. Usage counts are from the v2512 tutorial suite, which is a good guide
to what is actually maintained:

| Type | Tutorials | What it does |
|---|---|---|
| `dynamicMotionSolverFvMesh` | 52 | Delegates to a motionSolver. **The default choice** |
| `dynamicOversetFvMesh` | 18 | Overset / Chimera — overlapping meshes |
| `dynamicRefineFvMesh` | 11 | Adaptive refinement (resolution, not motion) |
| `staticFvMesh` | 7 | No motion — the default when there is no `dynamicMeshDict` |
| `interfaceTrackingFvMesh` | 3 | Mesh follows a free surface instead of capturing it with VOF |
| `dynamicMultiMotionSolverFvMesh` | 1 | A different motionSolver per `cellZone` |
| `dynamicMotionSolverFvMeshAMI` | 1 | Motion together with AMI interfaces |
| `dynamicMotionSolverTopoFvMesh` | 1 | Motion with topology changes |
| `staticOversetFvMesh` | 1 | Overset without motion |
| `dynamicMotionSolverListFvMesh` | 0 | Several motionSolvers applied in sequence |
| `dynamicInkJetFvMesh` | 0 | Sinusoidal demo case |

### Level 2 — `motionSolver`

Who computes the displacement, and how the mesh absorbs it. Used with
`dynamicMotionSolverFvMesh` and its variants:

| Name | Tutorials | Use for |
|---|---|---|
| `solidBody` | 24 | Rigid motion by a prescribed function — no deformation |
| `displacementPointSmoothing` | 5 | Keeping mesh quality acceptable during motion |
| `velocityComponentLaplacian` | 4 | Motion constrained to one component |
| `velocityLaplacian` | 3 | Diffuse a boundary velocity into the mesh |
| `sixDoFRigidBodyMotion` | 3 | **One free body**, 6 DoF, driven by the flow |
| `rigidBodyMotion` | 2 | **Several jointed bodies**, driven by the flow |
| `displacementLaplacian` | 1 | Diffuse a boundary displacement — the classic morpher |
| `displacementSBRStress` | 1 | Solid-body-rotation stress analogy; better for large rotations |
| `multiDisplacement`, `coded` | 1 each | Combine solvers; write the motion inline as C++ |

Also available: `multiSolidBodyMotionSolver`, `displacementComponentLaplacian`,
`displacementInterpolation`, `displacementLayeredMotion`, `solidBodyDisplacementLaplacian`,
`surfaceAlignedSBRStress`, `velocityDisplacement`, `displacementSmartPointSmoothing`,
`hexMeshSmoother`, `lumpedPointDisplacement`.

### Level 3 — `solidBodyMotionFunction`

Only when level 2 is `solidBody` (or `multiSolidBodyMotionSolver`). The complete list
in `$FOAM_SRC/meshTools/solidBodyMotionFunctions/`:

`rotatingMotion`, `axisRotationMotion`, `linearMotion`, `oscillatingLinearMotion`,
`oscillatingRotatingMotion`, `multiMotion` (superimposes several), `tabulated6DoFMotion`
(reads a motion history from file), `drivenLinearMotion`, `SDA` (ship design analysis).

`tabulated6DoFMotion` is the useful escape hatch: if you have a measured or
precomputed trajectory, you can replay it without writing any code.

---

## 3. Prescribed motion — you know how it moves

A propeller at constant rpm, an oscillating wing, a piston.

```c
dynamicFvMesh            dynamicMotionSolverFvMesh;
motionSolver             solidBody;
solidBodyMotionFunction  rotatingMotion;

rotatingMotionCoeffs
{
    origin      (0 0 0);
    axis        (0 0 1);
    omega       constant 100;   // rad/s
}
```

The whole mesh (or a `cellZone`, with `multiSolidBodyMotionSolver`) moves rigidly —
cells are never distorted, so mesh quality cannot degrade. Nothing extra is needed in
`0/`.

Examples: `incompressible/pimpleFoam/RAS/propeller`,
`incompressible/pimpleFoam/RAS/rotatingFanInRoom`,
`incompressible/pimpleFoam/laminar/mixerVesselAMI2D`.

### For rotation, try the cheaper options first

| Approach | Mesh moves? | Cost | Good for |
|---|---|---|---|
| **MRF** (`constant/MRFProperties`) | No | Cheapest | Steady state, constant rpm. 12 tutorials use it |
| **AMI** (`cyclicAMI` patches + `solidBody`) | Yes | Moderate | Transient, real rotation across a sliding interface |
| **Overset** | Yes | Expensive | Motion too large for anything else |

MRF does not move anything: it solves the equations in a rotating reference frame
inside a `cellZone`. If your object spins at a fixed rate and you want a steady answer,
this is the right tool and the dynamic mesh machinery is overkill.

---

## 4. Free motion — the flow decides

A floating body, a falling object, a moored buoy. You do not prescribe motion; you give
the body **mass and inertia**, and the solver integrates Newton's equations from the
pressure and viscous forces on its patch each time step, then moves the mesh to match.

Reference case: `$FOAM_TUTORIALS/multiphase/interFoam/RAS/floatingObject` — a buoyant
box in water. Compared with a static case it needs exactly three extra things:

```
0.orig/pointDisplacement       <- how mesh points move (a new field)
constant/dynamicMeshDict       <- mass, inertia, degrees of freedom
system/topoSetDict             <- used to carve the body out of the mesh
```

### `0/pointDisplacement`

A `pointVectorField` in metres, one entry per patch:

```c
stationaryWalls { type fixedValue;  value uniform (0 0 0); }   // do not move
atmosphere      { type fixedValue;  value uniform (0 0 0); }
floatingObject  { type calculated;  value uniform (0 0 0); }   // solver computes this
```

`calculated` on the body means "the motion solver writes this" — the moving patch, and
`fixedValue (0 0 0)` everywhere the mesh must stay put. The mesh between the two is
what stretches.

### `constant/dynamicMeshDict`

Two motion solvers do this job:

- **`sixDoFRigidBodyMotion`** — one body. Its degrees of freedom are limited with
  `constraints` and it can be tied to the world with `restraints`.
- **`rigidBodyMotion`** — several bodies connected by joints (`rigidBodyDynamics`
  library). This is what `floatingObject` uses:

```c
dynamicFvMesh      dynamicMotionSolverFvMesh;
motionSolverLibs   (rigidBodyMeshMotion);
motionSolver       rigidBodyMotion;

rigidBodyMotionCoeffs
{
    solver { type Newmark; }                            // time integration

    // ramp the motion in at t = 4 s, after the free surface settles
    accelerationRelaxation table ( (0 0) (3.99999 0) (4 0.7) );

    bodies
    {
        floatingObject
        {
            type            cuboid;
            Lx 0.3; Ly 0.2; Lz 0.5;
            rho             500;                        // < 1000 -> it floats
            mass            #eval{ $rho*$Lx*$Ly*$Lz };
            centreOfMass    (0 0 0.25);
            transform       (1 0 0 0 1 0 0 0 1) (0.5 0.45 0.1);   // initial placement

            joint
            {
                type composite;
                joints ( { type Py; } { type Ry; } );   // heave + pitch only
            }

            patches         (floatingObject);           // the patch that moves
            innerDistance   0.05;                       // rigid with the body
            outerDistance   0.35;                       // beyond this, mesh is fixed
        }
    }
}
```

The lines that matter:

- **`rho 500`** against water's 1000 — this single number is why it floats.
- **`joints (Py, Ry)`** — the body is not free. It may translate in y and rotate about
  y; everything else is locked. Restricting degrees of freedom is far more stable
  numerically, which is why 2D cases almost always do it. Available joints:
  `Px Py Pz Pa Pxyz` (translation), `Rx Ry Rz Ra Rs Rxyz Rzyx Ryxz` (rotation),
  plus `composite`, `floating`, `null`.
- **`patches (floatingObject)`** — this patch must already exist in the mesh. Motion
  does not create geometry; you still carve the body out first (section 1).
- **`innerDistance` / `outerDistance`** — the morphing shell. Cells within
  `innerDistance` travel rigidly with the body, cells beyond `outerDistance` do not
  move, and the band between them stretches. Too narrow a band and cells invert; watch
  `checkMesh` and the solver's mesh-quality warnings.

### Springs, dampers and constraints

With `sixDoFRigidBodyMotion` you can attach the body to the world. `restraints`:

`linearSpring`, `linearDamper`, `linearSpringDamper`, `sphericalAngularSpring`,
`sphericalAngularDamper`, `linearAxialAngularSpring`, `tabulatedAxialAngularSpring`,
`softWall`.

`constraints` (lock degrees of freedom): `point`, `line`, `plane`, `axis`,
`orientation`.

A moored buoy, a wave-energy converter, a spring-mounted cylinder in vortex-induced
vibration — all of them are a body plus the right restraint.

Examples: `multiphase/interFoam/RAS/floatingObject`,
`multiphase/interFoam/RAS/DTCHullMoving`,
`incompressible/pimpleFoam/RAS/wingMotion`,
`multiphase/overInterDyMFoam/floatingBodyWithSpring`.

---

## 5. Large motion — overset

Mesh morphing has a hard limit: stretch it far enough and cells invert. When the body
travels a long distance, capsizes, or passes another body, use **overset (Chimera)**.
The body carries its own mesh, a background mesh fills the domain, the two overlap, and
the solution is interpolated between them. Nothing deforms.

Cost: a different solver (`overInterDyMFoam`, `overPimpleDyMFoam`, …), a two-part mesh
generation, and interpolation error at the overlap.

Examples: `multiphase/overInterDyMFoam/floatingBody`,
`multiphase/overInterDyMFoam/floatingBodyWithSpring`,
`incompressible/overPimpleDyMFoam`.

---

## 6. Other cases worth knowing

| Situation | Approach |
|---|---|
| The body **deforms** (not rigid) | `lumpedPointMotion` — couples to an external structural solver over a socket |
| **Many small** bodies (droplets, sand) | Lagrangian particle clouds — not meshed at all, tracked as points (`constant/cloudProperties`) |
| Free surface, small deformation | `interfaceTrackingFvMesh` — the mesh follows the surface, much sharper than VOF |
| You need finer cells where the action is | `dynamicRefineFvMesh` — AMR. Hex meshes only; combinable with motion via `dynamicMotionSolverListFvMesh` |
| Motion is a formula you cannot find in the list | `coded` motionSolver — write it inline in `dynamicMeshDict`, no compilation step |

**Immersed boundary** is *not* available in the ESI line. foam-extend has it; ESI went
with overset instead.

---

## Choosing

1. Does it move at all? → No: carve the mesh, `noSlip`, stop here.
2. Does it rotate at a fixed rate, and do you want a steady answer? → **MRF**.
3. Do you know the motion in advance? → `dynamicMotionSolverFvMesh` + `solidBody` +
   the matching `solidBodyMotionFunction`.
4. Does the flow decide the motion? → `dynamicMotionSolverFvMesh` +
   `sixDoFRigidBodyMotion` (one body) or `rigidBodyMotion` (jointed bodies).
5. Is the motion too large for a morphing mesh? → **overset**.

Copy the closest tutorial and replace its geometry. Building a dynamic-mesh case from
an empty directory is considerably harder than adapting one that already runs.

---

## Deprecated names

Class names moved between releases, and old tutorials and forum answers are full of
names that no longer resolve. The most common:

| Old (≤ v1806) | v2512 |
|---|---|
| `dynamicFvMesh solidBodyMotionFvMesh;` | `dynamicFvMesh dynamicMotionSolverFvMesh;` + `motionSolver solidBody;` |
| `dynamicFvMesh multiSolidBodyMotionFvMesh;` | `dynamicFvMesh dynamicMotionSolverFvMesh;` + `motionSolver multiSolidBodyMotionSolver;` |
| `*DyMFoam` solvers (except overset) | Merged into the base solvers — `interFoam` reads `dynamicMeshDict` on its own |

If OpenFOAM rejects an entry, it prints the valid options for that keyword. That list
is the authority, not the tutorial you copied from.
