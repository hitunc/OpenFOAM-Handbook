# OpenFOAM v2512 — Environment Variables (inside the container)

The values below are what you get inside the `of_v2512` container
(`opencfd/openfoam-default:2512`, Apple Silicon / `linuxARM64`). The environment is
loaded by the image itself — there is no `bashrc` for you to source.

To see them yourself:

```bash
env | grep -E '^(FOAM|WM)' | sort                                   # inside the container
docker exec of_v2512 bash -lc 'env | grep -E "^(FOAM|WM)" | sort'   # from macOS
```

---

## The ones you actually use

| Variable | Value | What it is for |
|---|---|---|
| `FOAM_TUTORIALS` | `/usr/lib/openfoam/openfoam2512/tutorials` | Ready-made example cases. Almost every case starts as a copy from here. |
| `FOAM_RUN` | `//OpenFOAM/user-v2512/run` | Your working directory. **Broken in this setup** — see the note below. |
| `FOAM_SOLVERS` | `…/applications/solvers` | Solver sources — what you copy when deriving your own solver. |
| `FOAM_UTILITIES` | `…/applications/utilities` | Sources for `blockMesh`, `checkMesh`, `foamToVTK`, etc. |
| `FOAM_SRC` | `…/src` | Library sources (`finiteVolume`, `turbulenceModels`, `transportModels`…). Where you go to read headers. |
| `FOAM_ETC` | `…/etc` | `controlDict` template, `thermoData`, global settings. |
| `FOAM_API` | `2512` | Version number — handy for version checks in scripts. |
| `WM_PROJECT_DIR` | `/usr/lib/openfoam/openfoam2512` | Installation root; most of the above live under it. |

### In practice

```bash
# Copy a tutorial into your own (macOS-shared) folder
cp -r $FOAM_TUTORIALS/incompressible/simpleFoam/pitzDaily ~/pitzDaily
cd ~/pitzDaily && blockMesh && simpleFoam

# Find a tutorial by name
find $FOAM_TUTORIALS -maxdepth 3 -name 'cavity*'

# Read a solver's source
ls $FOAM_SOLVERS/incompressible/simpleFoam

# Search for a class header
grep -rn "class fvMesh" $FOAM_SRC/finiteVolume --include=*.H | head
```

`$FOAM_TUTORIALS` subdirectories:

```
DNS  IO  basic  combustion  compressible  discreteMethods  electromagnetics
finiteArea  financial  heatTransfer  incompressible  lagrangian  mesh  modules
multiphase  preProcessing  resources  stressAnalysis  verificationAndValidation
```

---

## Installation paths (FOAM_*)

| Variable | Value |
|---|---|
| `FOAM_API` | `2512` |
| `FOAM_ETC` | `/usr/lib/openfoam/openfoam2512/etc` |
| `FOAM_SRC` | `/usr/lib/openfoam/openfoam2512/src` |
| `FOAM_APP` | `/usr/lib/openfoam/openfoam2512/applications` |
| `FOAM_SOLVERS` | `/usr/lib/openfoam/openfoam2512/applications/solvers` |
| `FOAM_UTILITIES` | `/usr/lib/openfoam/openfoam2512/applications/utilities` |
| `FOAM_TUTORIALS` | `/usr/lib/openfoam/openfoam2512/tutorials` |
| `FOAM_APPBIN` | `…/platforms/linuxARM64GccDPInt32Opt/bin` — compiled solvers/utilities |
| `FOAM_LIBBIN` | `…/platforms/linuxARM64GccDPInt32Opt/lib` — compiled libraries |
| `FOAM_MPI` | `sys-openmpi` |
| `FOAM_SITE_APPBIN` | `…/site/2512/platforms/linuxARM64GccDPInt32Opt/bin` |
| `FOAM_SITE_LIBBIN` | `…/site/2512/platforms/linuxARM64GccDPInt32Opt/lib` |

## User space (where your own code gets compiled)

| Variable | Value |
|---|---|
| `WM_PROJECT_USER_DIR` | `//OpenFOAM/user-v2512` |
| `FOAM_RUN` | `//OpenFOAM/user-v2512/run` |
| `FOAM_USER_APPBIN` | `//OpenFOAM/user-v2512/platforms/linuxARM64GccDPInt32Opt/bin` |
| `FOAM_USER_LIBBIN` | `//OpenFOAM/user-v2512/platforms/linuxARM64GccDPInt32Opt/lib` |

> **Caution — `$HOME` is empty in this setup.**
> The container runs with `--user=<uid>:<gid>`, so UID 501 has no entry in
> `/etc/passwd` (`whoami: cannot find name for user ID 501`) and `HOME` comes out as
> `/`. That is why the user paths resolve from the root as `//OpenFOAM/user-v2512`,
> which you have no permission to write to. Consequences:
>
> - `run` (i.e. `cd $FOAM_RUN`) does not work.
> - Compiling your own solver with `wmake` has nowhere to write its output.
>
> Fix — set the home directory yourself at the start of a session:
>
> ```bash
> export HOME=/home/openfoam
> export WM_PROJECT_USER_DIR=$HOME/OpenFOAM/user-v2512
> export FOAM_RUN=$WM_PROJECT_USER_DIR/run
> export FOAM_USER_APPBIN=$WM_PROJECT_USER_DIR/platforms/$WM_OPTIONS/bin
> export FOAM_USER_LIBBIN=$WM_PROJECT_USER_DIR/platforms/$WM_OPTIONS/lib
> export PATH=$FOAM_USER_APPBIN:$PATH
> mkdir -p "$FOAM_RUN"
> ```
>
> `/home/openfoam` is your shared macOS folder, so anything created there survives
> even if the container is deleted. To make it permanent, add something like
> `-e HOME=/home/openfoam` to the `docker run` command in `installMacOpenFOAM` and
> recreate the container.

## Build settings (WM_*)

The ones that matter when you build your own solver or library with `wmake`:

| Variable | Value | Meaning |
|---|---|---|
| `WM_PROJECT` | `OpenFOAM` | |
| `WM_PROJECT_VERSION` | `v2512` | |
| `WM_PROJECT_DIR` | `/usr/lib/openfoam/openfoam2512` | Installation root |
| `WM_OPTIONS` | `linuxARM64GccDPInt32Opt` | Platform folder name — appears in every `platforms/…` path |
| `WM_ARCH` | `linuxARM64` | Apple Silicon; on an Intel Mac this would be `linux64` |
| `WM_COMPILER` | `Gcc` | |
| `WM_COMPILER_TYPE` | `system` | System compiler, not a ThirdParty one |
| `WM_COMPILE_OPTION` | `Opt` | `Opt` / `Debug` / `Prof` |
| `WM_PRECISION_OPTION` | `DP` | Double precision (`SP`, `DP`, `SPDP`) |
| `WM_LABEL_SIZE` | `32` | Label (index) width; very large meshes need `64` |
| `WM_LABEL_OPTION` | `Int32` | |
| `WM_MPLIB` | `SYSTEMOPENMPI` | Parallel-run library |
| `WM_DIR` | `…/wmake` | The `wmake` toolchain |
| `WM_THIRD_PARTY_DIR` | `…/ThirdParty` | Not installed in this image |

---

## Useful shortcuts

Shortcuts that come from `etc/config.sh/aliases`. They are **aliases**, so they only
exist in an interactive shell (i.e. when you attach with `./startMacOpenFOAM`) — they
will not work inside `docker exec … bash -c`.

| Command | Equivalent to |
|---|---|
| `foam` | `cd $WM_PROJECT_DIR` |
| `src` | `cd $WM_PROJECT_DIR/src` |
| `app` | `cd $WM_PROJECT_DIR/applications` |
| `sol` | `cd $WM_PROJECT_DIR/applications/solvers` |
| `util` | `cd $WM_PROJECT_DIR/applications/utilities` |
| `lib` | `cd $FOAM_LIBBIN` |
| `tut` | `cd $FOAM_TUTORIALS` |
| `run` | `cd $FOAM_RUN` (see the note above — broken in this setup) |
| `ufoam` / `uapp` / `usol` / `uutil` | The same, but under `$WM_PROJECT_USER_DIR` |
| `wmSet` | `. $WM_PROJECT_DIR/etc/bashrc` — reloads the environment |
| `wmDP` / `wmSP` / `wmInt32` / `wmInt64` | Change precision / label size, then reload the environment |
| `wmUnset` | Clear the OpenFOAM environment |

Real commands (not aliases), so these work anywhere:

| Command | What it does |
|---|---|
| `foamVersion` | Prints `OpenFOAM-v2512` |
| `foamEtcFile -list` | Search order for configuration files |
| `foamEtcFile -show-api` | Prints `2512` |
