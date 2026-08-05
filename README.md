# OpenFOAM Handbook

Notes and helper scripts for running OpenFOAM **v2512** on macOS.

It is 2026, after all — we recommend Docker over a native build.

## Documentation

- [Installation](docs/installation.md) — Docker setup for macOS, and the two helper scripts
- [Environment Variable](docs/environment.md/) — `$FOAM_*` and `$WM_*` variables inside the container
- [Case Structure](docs/case-structure.md/) — what the files in any OpenFOAM case mean

## Scripts

```
v2512/
├── installMacOpenFOAM      # create the of_v2512 container (run once)
└── startMacOpenFOAM        # start & attach to it (every session)
```

Verified on macOS (Apple Silicon) with `opencfd/openfoam-default:2512`.
