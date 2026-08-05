# Installation — OpenFOAM v2512 on macOS via Docker

## Why Docker

There is no supported native macOS build of OpenFOAM. Compiling it yourself means
fighting the toolchain rather than doing CFD: case-sensitivity assumptions in the
build system, GNU vs. BSD command differences, a separate Open MPI build, and
third-party dependencies (scotch, CGAL, boost) that each need patching. On Apple
Silicon, add cross-architecture surprises to that list.

Docker removes the problem:

- **OpenCFD publishes the images.** Same builds the developers test against.
- **Native Apple Silicon.** The `2512` images are multi-arch, so on an M-series Mac
  OpenFOAM runs as `linuxARM64GccDPInt32Opt` — no emulation, no performance penalty.
- **Everything preassembled** — solvers, Open MPI, the full tutorials tree — with the
  environment already sourced on login.
- **Nothing leaks into macOS.** Removing the container removes the installation.
- **Versions coexist.** A `v2412` container alongside `v2512` is one more `docker run`.

Trade-offs: bind-mounted host directories are slower than the container's own
filesystem (irrelevant for small cases, noticeable for heavy parallel I/O), and there
is no GUI — ParaView runs on macOS and opens the case files directly, since they live
on your Mac anyway.

## Prerequisites

1. **Docker Desktop for Mac** — <https://www.docker.com/products/docker-desktop/>
   Must be running before either script is used.
2. **ParaView for macOS** — <https://www.paraview.org/download/>
   Not in the image; `paraFoam` will not work inside the container.

## Install

```bash
cd v2512
chmod +x installMacOpenFOAM startMacOpenFOAM
./installMacOpenFOAM              # mounts $HOME into the container
./installMacOpenFOAM ~/Desktop    # ...or expose only one directory
```

The script pulls `opencfd/openfoam-default:2512` (~480 MB download, ~1.3 GB on disk)
if it is not already local, then creates a container named `of_v2512`:

| Flag | Effect |
| --- | --- |
| `--user $(id -u):$(id -g)` | Your macOS uid/gid are mapped in, so files OpenFOAM creates are owned by **you**, not root |
| `-v <hostdir>:/home/openfoam` | The host directory becomes the container's home directory |
| `-it -d` | Detached, but with a TTY kept open so the session can be re-attached |

`/home/openfoam` is not arbitrary: the image entry point (`/openfoam/run`) hardcodes
`HOME=/home/openfoam` for non-root users, and that directory is root-owned inside the
image. Mounting your host directory over it is what makes home writable.

## Use

```bash
./startMacOpenFOAM        # docker start + docker attach
```

The OpenFOAM environment is already loaded — no `source etc/bashrc` needed. The prompt
is two lines by design; you type on the second:

```
docker-openfoam2512:~/
openfoam$
```

A first case:

```bash
mkdir -p ~/Desktop/cases && cd ~/Desktop/cases
cp -r $FOAM_TUTORIALS/incompressible/simpleFoam/pitzDaily .
cd pitzDaily
blockMesh && checkMesh
simpleFoam | tee log.simpleFoam

# in parallel
decomposePar && mpirun -np 4 simpleFoam -parallel | tee log.simpleFoam && reconstructPar
```

Results appear immediately on the macOS side — open them with ParaView there.

**Leaving:** `exit` stops the container; `Ctrl-p Ctrl-q` detaches and leaves it running.

**Extra packages** need a detour, since the uid mapping is invisible to `sudo`:

```bash
su - sudofoam           # password: foam
sudo apt-get update
```

## Housekeeping

```bash
docker ps -a                              # is of_v2512 there, and running?
docker stop of_v2512
docker rm of_v2512                        # delete it (mounted files are untouched)
docker exec of_v2512 /openfoam/run -c 'foamVersion'
docker run --rm opencfd/openfoam-default:2512 -build-info
```

## Other OpenCFD images

All official images live at <https://hub.docker.com/u/opencfd>:

| Image | Contains | Size | Use it when |
| --- | --- | --- | --- |
| `opencfd/openfoam-default` | Runtime + source + build tools + tutorials | ~0.48 GB | **Default.** What these scripts use |
| `opencfd/openfoam-dev` | Runtime + source + `make` tools, no tutorials | ~0.44 GB | Compiling your own solvers |
| `opencfd/openfoam-run` | Runtime only | ~0.26 GB | Smallest footprint; CI, known cases |

Tags include `2512`, `2506`, `2412`, `2406`, `2312`, `2306`, `2212`, `2206`, `2112`,
`2106`, `2012`, `latest`. To use a different release, change two variables at the top
of `installMacOpenFOAM` (and the matching name in `startMacOpenFOAM`):

```bash
imageName="opencfd/openfoam-default:2412"
containerName="of_v2412"
```

Both containers can exist side by side.

> These are the **OpenCFD / ESI** (`openfoam.com`) releases, versioned `YYMM`. The
> OpenFOAM Foundation (`openfoam.org`) publishes a separate line numbered `v12`,
> `v11`, … — the two are not interchangeable, and solver names and dictionary syntax
> do differ.
