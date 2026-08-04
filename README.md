# OpenFOAM Handbook

Notes and helper scripts for running OpenFOAM **v2512** on macOS via Docker.

At the moment this repository contains exactly two things: an install script and
a start script for a persistent OpenFOAM container on macOS.

```
openFOAM-handbook/
├── README.md
└── v2512/
    ├── installMacOpenFOAM      # create the of_v2512 container (run once)
    └── startMacOpenFOAM        # start & attach to it (run every session)
```

---

## Why Docker

There is no supported native macOS build of OpenFOAM. Compiling it yourself on
macOS means fighting the toolchain rather than doing CFD: case-sensitivity
assumptions in the build system, GNU vs. BSD command differences, a separate
Open MPI build, and third-party dependencies (scotch, CGAL, boost) that each
need their own patching. On Apple Silicon, add cross-architecture surprises to
that list.

Docker removes the problem entirely:

- **OpenCFD publishes the images themselves.** They are the same builds the
  developers test against, so "works for me, not for you" mostly disappears.
- **Native Apple Silicon.** The `2512` images are multi-arch (`amd64` +
  `arm64`), so on an M-series Mac OpenFOAM runs as `linuxARM64GccDPInt32Opt`
  with no Rosetta/QEMU emulation and no performance penalty.
- **Everything is preassembled** — solvers, Open MPI 4.1.6, the full tutorials
  tree — and the environment is sourced for you on login.
- **Nothing leaks into macOS.** No `/usr/local` pollution; removing the
  container removes the installation.
- **Versions coexist.** A `v2412` container alongside `v2512` is just a second
  `docker run`, which matters when you need to reproduce an older result.

The trade-offs worth knowing: bind-mounted host directories are slower than the
container's own filesystem (irrelevant for small and medium cases, noticeable
for heavy parallel I/O), and there is no GUI — **ParaView is installed on macOS
separately** and opens the case files directly, since they live on your Mac
anyway.

---

## Prerequisites

1. **Docker Desktop for Mac** — <https://www.docker.com/products/docker-desktop/>
   Must be running before either script is used.
2. **ParaView for macOS** (for post-processing) — <https://www.paraview.org/download/>
   Not included in the image; `paraFoam` will not work inside the container.

---

## Install

```bash
# 1. Get the image (~480 MB download, ~1.3 GB on disk)
docker pull opencfd/openfoam-default:2512

# 2. Create the container — run this ONCE
cd v2512
chmod +x installMacOpenFOAM startMacOpenFOAM
./installMacOpenFOAM              # mounts $HOME into the container

# ...or expose only one directory:
./installMacOpenFOAM ~/Desktop
```

Step 1 is optional — `installMacOpenFOAM` pulls the image itself if it is not
already present locally.

The script creates a container named `of_v2512` with:

| Flag | Effect |
| --- | --- |
| `--user $(id -u):$(id -g)` | Your macOS uid/gid are mapped into the container, so files created by OpenFOAM are owned by **you**, not by root |
| `-v <hostdir>:/home/openfoam` | The host directory becomes the container's home directory |
| `-it -d` | Detached, but with a TTY kept open so the session can be re-attached |

`/home/openfoam` is not an arbitrary choice: the image's entry point
(`/openfoam/run`) hardcodes `HOME=/home/openfoam` when the container runs as a
non-root user, and that directory is root-owned inside the image. Mounting your
host directory on top of it is what makes the home directory writable.

## Use

```bash
./startMacOpenFOAM        # docker start + docker attach
```

Inside the container the OpenFOAM environment is already loaded — no
`source etc/bashrc` needed. The prompt is two lines by design:

```
docker-openfoam2512:~/
openfoam$
```

The first line is the container tag plus the current directory; you type on the
second.

```bash
# a first case
mkdir -p ~/Desktop/cases && cd ~/Desktop/cases
cp -r $FOAM_TUTORIALS/incompressible/simpleFoam/pitzDaily .
cd pitzDaily
blockMesh && checkMesh
simpleFoam | tee log.simpleFoam

# in parallel
decomposePar && mpirun -np 4 simpleFoam -parallel | tee log.simpleFoam && reconstructPar
```

Results appear immediately on the macOS side — open them with ParaView there.

**Leaving:** `exit` stops the container; `Ctrl-p Ctrl-q` detaches and leaves it
running.

**Installing extra packages** requires a detour, because the uid mapping is
invisible to `sudo` (see `/openfoam/README` in the image):

```bash
su - sudofoam           # password: foam
sudo apt-get update
```

## Housekeeping

```bash
docker ps -a                              # is of_v2512 there, and running?
docker stop of_v2512
docker rm of_v2512                        # delete the container (mounted files are untouched)
docker exec of_v2512 /openfoam/run -c 'foamVersion'
docker run --rm opencfd/openfoam-default:2512 -build-info
```

---

## Other OpenCFD images

All official images live at **<https://hub.docker.com/u/opencfd>**. Three
repositories, same versioning scheme:

| Image | Contains | Download | Use it when |
| --- | --- | --- | --- |
| `opencfd/openfoam-default` | Runtime + source + build tools + tutorials | ~0.48 GB | **Default choice.** What these scripts use |
| `opencfd/openfoam-dev` | Runtime + source + `make` tools, no tutorials | ~0.44 GB | Compiling your own solvers/utilities |
| `opencfd/openfoam-run` | Runtime only — no source, no tutorials | ~0.26 GB | Smallest footprint; running known cases, CI |

Available tags include `2512`, `2506`, `2412`, `2406`, `2312`, `2306`, `2212`,
`2206`, `2112`, `2106`, `2012` and `latest`; `openfoam-dev` additionally ships
`-apptainer` variants for HPC clusters where Docker is unavailable.

To use a different release, change two variables at the top of
`installMacOpenFOAM` (and the matching name in `startMacOpenFOAM`):

```bash
imageName="opencfd/openfoam-default:2412"
containerName="of_v2412"
```

Both containers can exist side by side.

Note that these are the **OpenCFD / ESI** (`openfoam.com`) releases, versioned
`YYMM`. The OpenFOAM Foundation (`openfoam.org`) publishes a separate line
numbered `v12`, `v11`, … with its own images — the two are not interchangeable,
and solver names and dictionary syntax do differ.

---

## Notes

- The two scripts in `v2512/` were written for this handbook. They are thin
  wrappers around `docker` commands and are not part of the OpenFOAM
  distribution — the image they use is.
- Verified on macOS (Apple Silicon, arm64) with
  `opencfd/openfoam-default:2512`, api `2512`, patch `0`, build
  `_87ed40d2-20251219`, on an Ubuntu 24.04 base.
