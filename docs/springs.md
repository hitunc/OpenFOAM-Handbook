# Springs, Dampers and Constraints

How to tie a moving body to something — a mooring line, a suspension spring, a torsion
axis, a wall it must not pass through. In OpenFOAM these are **restraints**
(extra forces and moments) and **constraints** (locked degrees of freedom), and they
live inside the motion solver in `constant/dynamicMeshDict`.

Prerequisite: a body that already moves under the flow. See
[Objects in the Flow](objects-in-flow.md) for how to get there.

> Class and coefficient names checked against the v2512 source in
> `$FOAM_SRC/sixDoFRigidBodyMotion/` and `$FOAM_SRC/rigidBodyDynamics/`.

---

## Restraint vs. constraint

They sound similar and do completely different things:

| | Restraint | Constraint |
|---|---|---|
| Adds | A force or moment | Nothing |
| Removes | Nothing | Degrees of freedom |
| Physics | A real spring with real stiffness | A perfectly rigid rail or hinge |
| Body still free? | Yes — it can go anywhere, the force just resists | No — the locked directions are impossible |

**Use both.** A restraint alone leaves all six degrees of freedom live, and a body free
to yaw and sway in a 2D case usually falls apart numerically. Lock what should not move
with constraints, then add springs for what should.

---

## A working spring

From `$FOAM_TUTORIALS/multiphase/overInterDyMFoam/floatingBodyWithSpring` — a buoyant
cube tethered by a horizontal spring:

```c
motionSolverLibs   (sixDoFRigidBodyMotion);
motionSolver       sixDoFRigidBodyMotion;

patches         (floatingObject);
centreOfMass    (0.5 0.5 0.4);
mass            #eval{ $rhoSolid*$Lx*$Ly*$Lz };
momentOfInertia (...);
solver          { type Newmark; }

constraints
{
    fixedAxis
    {
        sixDoFRigidBodyMotionConstraint plane;
        normal (0 0 1);                    // motion confined to the xy plane
    }
}

restraints
{
    linearSpring                           // your label — any name works
    {
        sixDoFRigidBodyMotionRestraint linearSpring;   // the type is THIS line
        anchor            (0 0.5 0.4);     // fixed end, world coordinates
        refAttachmentPt   (0.5 0.5 0.4);   // end attached to the body
        stiffness         300;             // k  [N/m]
        damping           0;               // c  [N·s/m]
        restLength        0;               // free length  [m]
    }
}
```

The mechanism: `refAttachmentPt` travels with the body, `anchor` stays put. Whenever
their separation differs from `restLength`, a force `F = −k·Δx` is applied to the body
and enters its equation of motion. You write the dictionary; the solver does the rest.

**The subdictionary name is just a label.** The line that selects behaviour is
`sixDoFRigidBodyMotionRestraint <type>;`. Several springs = several subdictionaries
with different names and the same structure — that is how a platform moored at four
corners is built.

---

## Two springs: the aeroelastic case

`$FOAM_TUTORIALS/incompressible/pimpleFoam/RAS/wingMotion` is the textbook 2-DoF
flutter setup — a wing free to plunge and pitch, each restrained by its own spring:

```c
constraints
{
    yLine
    {
        sixDoFRigidBodyMotionConstraint line;
        centreOfRotation (0.25 0.007 0.125);
        direction        (0 1 0);          // translation only along y
    }
    zAxis
    {
        sixDoFRigidBodyMotionConstraint axis;
        axis             (0 0 1);          // rotation only about z
    }
}

restraints
{
    verticalSpring                          // plunge
    {
        sixDoFRigidBodyMotionRestraint linearSpring;
        anchor          (0.25 0.007 0.125);
        refAttachmentPt (0.25 0.007 0.125);
        stiffness       4000;
        damping         2;
        restLength      0;
    }
    axialSpring                             // pitch
    {
        sixDoFRigidBodyMotionRestraint linearAxialAngularSpring;
        axis            (0 0 1);
        stiffness       700;                // [N·m/rad]
        damping         0.5;
        referenceOrientation $orientation;
    }
}
```

Note the two constraints reduce six degrees of freedom to exactly two, and each
surviving one gets a spring. That is the pattern worth copying: **constrain down to the
degrees of freedom you actually care about, then restrain those.**

Also note `anchor` and `refAttachmentPt` are identical here. That is deliberate — with
`restLength 0`, the spring is unstretched at t = 0, so it starts in equilibrium and the
body is released from rest.

---

## Restraint types

For `sixDoFRigidBodyMotion`. Coefficients extracted from each class's `read()`:

| Type | Coefficients | What it is |
|---|---|---|
| `linearSpring` | `anchor`, `refAttachmentPt`, `stiffness`, `damping`, `restLength` | Linear spring. The one you want 90% of the time |
| `linearDamper` | `coeff` | Pure damping, `F = −c·v` |
| `linearSpringDamper` | `anchor`, `refAttachmentPt`, `wn`, `psi`, `restLength`, `numberOfChains`, `frelax` | Spring + damper for **mooring lines**. See the warning below |
| `sphericalAngularSpring` | `stiffness`, `damping` | Resists rotation about every axis |
| `linearAxialAngularSpring` | `axis`, `stiffness`, `damping`, `referenceOrientation` | Torsion spring about one axis |
| `tabulatedAxialAngularSpring` | `axis`, `damping` + a moment table | Nonlinear torsion spring |
| `sphericalAngularDamper` | `coeff` | Pure rotational damping |
| `softWall` | `anchor`, `refAttachmentPt`, `wallNormal`, `psi`, `C` | One-sided spring — pushes back only when the body approaches. A crude contact model |

> **`linearSpringDamper` has no `stiffness` and no `damping` entry.** It is defined by
> `wn` (natural frequency) and `psi` (damping ratio); the actual damping is computed as
> `psi·2m·wn/numberOfChains`. Copying a `linearSpring` block and changing only the type
> will fail to read.

---

## Constraint types

| Type | Coefficients | Effect |
|---|---|---|
| `point` | `centreOfRotation` | Body may only rotate about a fixed point — a ball joint |
| `line` | `centreOfRotation`, `direction` | Translation along one line only |
| `plane` | `normal` | Motion stays in a plane |
| `axis` | `axis` | Rotation about one axis only — a hinge |
| `orientation` | — | Orientation locked; translation free |

In the v2512 tutorials, `axis` and `line` appear four times each — nearly every 2D
free-body case uses that pair.

---

## Damping: where it should come from

`damping 0` means literally zero damping — the body oscillates forever. The
`floatingBodyWithSpring` tutorial does exactly this, and it is correct there: the body
sits in water, and the fluid supplies the damping. Adding a numerical damping term on
top would double-count it.

Set `damping` explicitly when you are modelling something the fluid does not represent
— friction in a real mooring line, a mechanical shock absorber, or structural damping.
If a case oscillates forever and it shouldn't, ask first whether the flow *should* have
damped it, and check the mesh resolution around the body before reaching for a damping
coefficient.

---

## The other motion solver

Everything above is for **`sixDoFRigidBodyMotion`** (one free body). The multi-body
solver **`rigidBodyMotion`** has its own restraint set, and the syntax differs — the
selector keyword is plain `type`, and each restraint names the `body` it acts on:

```c
restraints
{
    force
    {
        type      externalForce;
        body      hull;
        location  (-3.386 0 0.21);
        force     table ( (0 (500 0 0)) (10 (2000 0 0)) (20 (2000 0 0)) );
    }
}
```

Available in `$FOAM_SRC/rigidBodyDynamics/restraints/`: `linearSpring`, `linearDamper`,
`linearAxialAngularSpring`, `sphericalAngularDamper`, `softWall`, `externalForce`
(a prescribed force, e.g. thrust), `prescribedRotation` (drive a joint at a set rate).

There is no constraint list here — with `rigidBodyMotion` you restrict motion by
choosing **joints** instead (`Py`, `Ry`, `composite`, …), which is a cleaner way to say
the same thing.

---

## Building one

1. Get the body moving freely first, with no restraints. Confirm it does something
   physical.
2. Add constraints until only the degrees of freedom you care about remain.
3. Add one restraint. Check the direction of the force by watching the first few steps
   — `report on;` prints position and forces each step.
4. Only then tune `stiffness` and `damping`.

Skipping straight to step 4 with all six degrees of freedom live is how these cases end
up diverging for reasons that have nothing to do with the spring.

Tutorials with working restraints:

- `multiphase/overInterDyMFoam/floatingBodyWithSpring` — linear spring, overset
- `incompressible/pimpleFoam/RAS/wingMotion` — two springs, 2-DoF aeroelastic
- `multiphase/interFoam/RAS/DTCHullMoving` — ship hull, linear damper
- `multiphase/overInterDyMFoam/rigidBodyHull` — `rigidBodyMotion` with `externalForce`
