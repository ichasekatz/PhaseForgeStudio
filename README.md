# PhaseForge Studio

Browser-based dashboard for computational materials science pipelines: [MaterialsFramework](https://github.com/dogusariturk/MaterialsFramework), [BLADE](https://github.com/ichasekatz/BLADE), [PhaseForge](https://github.com/dogusariturk/PhaseForge), [PAIPAI](https://github.com/siyazhu/PAIPAI), and [ORCHID](https://github.com/orchid-calphad). Runs on HPC; access via SSH port forwarding. No npm, no build step — single Python file server + single HTML file frontend.

[![Tests](https://github.com/ichasekatz/PhaseForgeStudio/actions/workflows/tests.yml/badge.svg)](https://github.com/ichasekatz/PhaseForgeStudio/actions/workflows/tests.yml)
[![Lint](https://github.com/ichasekatz/PhaseForgeStudio/actions/workflows/lint.yml/badge.svg)](https://github.com/ichasekatz/PhaseForgeStudio/actions/workflows/lint.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)

## Features

- **Configure & Run** — species, lattices, calculator (GRACE / MACE / CHGNet), fmax, T range, SQS level, supercell x/y/z
- **Live Structure Viewer** — 3Dmol.js with ball+stick / sphere / stick / surface styles, bond cutoff control, force vector overlay
- **Live Trajectory Playback** — in-memory extxyz frame array; scrub, play, or click ⬤ Live to auto-follow the running relaxation
- **Energy Chart** — three modes: all-compositions final energies (sorted by composition), per-structure step convergence, all-in-system step curves overlaid
- **File Browser** — hierarchical view of Jobs/ and Files/ with POSCAR/CONTCAR/TDB/PNG preview
- **Analysis Panel** — 14 MaterialsFramework analyzers (EOS, elastic constants, formation energy, Bain path, USFE, phonon, surface, NEB, …)
- **Job History** — readable job names (`AlNiFe BCC_A2 #1`), clickable history panel, `updated HH:MM:SS` badge
- **Phase Diagram Preview** — renders PNG outputs from TDB fitting inline
- **BLADE Workspace** — switch to the full BLADE dashboard (SQS, TDB, Plots, Config tabs) in-browser via the workspace tab strip; runs as an embedded iframe served from the same process
- **Auto Workdirs** — when no output path is set, all frameworks (MF, PFP, Benchmark, PAIPAI) auto-generate timestamped job dirs under `GUI/Files/<workspace>/job_<timestamp>/`; the generated path is written back to the UI field
- **Dependency Manager** — per-framework status panel with install / clone buttons for BLADE, MaterialsFramework, PhaseForge+; ATAT binary directory tracked via `atat_bin_dir` config key
- **ORCHID Integration** — experimental thermodynamic data lookup via HTTP fallback or local `orchid-mcp` server; binary phase diagram overlay, literature comparison
- **Benchmark Suite** — multi-MLIP benchmark runner with energy MAE, force MAE, phase-classification F1, Pareto-front ranking, bootstrap confidence intervals, and per-composition / per-temperature breakdowns
- **Pipeline Maker** — step-based pipeline builder (ORCHID search → PAIPAI relax → MF analysis → TDB fit → …) with live step state and cancel support

## Quick start

```bash
# activate your environment (pixi, conda, or venv with materialsframework installed)
cp config.json.example config.json   # edit paths
python server.py --port 8080
```

From your laptop:

```bash
ssh -L 8080:localhost:8080 <hpc-host>
# open http://localhost:8080
```

## Layout

```
┌─────────────────┬──────────────────────────────┬──────────────────┐
│   Configure     │        Visualize              │     Outputs      │
│                 │  ┌──────────────────────────┐ │                  │
│  Species        │  │  Structure  Energy  Log  │ │  TDB files       │
│  Lattices       │  │                          │ │  Phase diagrams  │
│  Calculator     │  │   3D viewer / chart /    │ │  File browser    │
│  Fit options    │  │   log stream             │ │                  │
│  Paths          │  └──────────────────────────┘ │  Analysis        │
│                 │  [▶ slider ⬤ Live]            │                  │
└─────────────────┴──────────────────────────────┴──────────────────┘
```

## Configuration (`config.json`)

| Key | Default | Description |
|-----|---------|-------------|
| `species` | `["Al","Ni"]` | Element symbols |
| `lattices` | `["FCC_A1"]` | ATAT lattice names (from sqsdb) |
| `calculator` | `"grace"` | Calculator name |
| `device` | `"cpu"` | `"cpu"` or `"cuda"` |
| `fmax` | `0.01` | Force convergence (eV/Å) |
| `t_min` / `t_max` | `298.15` / `6000` | CALPHAD temperature range (K) |
| `level` | `1` | SQS enumeration level |
| `md_scaling_matrix` | `2` | Supercell scale — scalar or `[x,y,z]` |
| `track_trajectory` | `true` | Write per-step extxyz during relaxation |
| `path1` | — | BLADE staging directory |
| `path2` | — | sqsdb base directory |
| `blade_path1` | — | BLADE staging directory when BLADE workspace is active; defaults to `path1` when unset |
| `blade_toml` | `"examples/full_framework.toml"` | Relative TOML config path pre-filled in the BLADE Config tab |
| `active_workspace` | `"phaseforge"` | Last active workspace (`"phaseforge"` or `"blade"`); persisted across reloads |
| `atat_bin_dir` | — | Directory containing ATAT binaries (`mcsqs`, `sqs2tdb`, `corrdump`); overrides `$PATH` lookup |

## API routes

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | `index.html` |
| `/api/config` | GET / POST | Read / persist config |
| `/api/calculators` | GET | Available calculators with device/model flags |
| `/api/lattices` | GET | sqsdb lattice names |
| `/api/status` | GET | Job state + name + elapsed |
| `/api/jobs` | GET | Current job + history list |
| `/api/stream` | GET | SSE log + state events |
| `/api/run` | POST | Start pipeline |
| `/api/stop` | POST | Signal stop |
| `/api/structure` | GET | Latest structure as extxyz |
| `/api/live_structure` | GET | Most recent trajectory frame (live) |
| `/api/energies` | GET | Final energies sorted by composition |
| `/api/energies/system` | GET | All step-energy curves for a system |
| `/api/trajectory/xyz` | GET | Full multi-frame extxyz for a label |
| `/api/outputs` | GET | TDB / PNG listing |
| `/api/analyze` | POST | Run a MaterialsFramework analyzer |
| `/api/browse` | GET | File browser entries |
| `/api/convert_xyz` | GET | POSCAR → extxyz conversion |
| `/api/phase_diagram` | GET | Generate phase diagram PNGs from a TDB |
| `/api/auto_path` | GET | Return an auto-generated timestamped workdir for a workspace |
| `/api/pf_run` | POST | Start MaterialsFramework relaxation / SQS run; returns `workdir` |
| `/api/pf_relax` | POST | MaterialsFramework single-structure relaxation |
| `/api/pfp_run` | POST | PhaseForge+ TDB fit; returns `output_path` |
| `/api/benchmark/create` | POST | Create benchmark run |
| `/api/benchmark/status` | GET | Benchmark run status and per-MLIP metrics |
| `/api/deps/py_status` | GET | Python dependency status (BLADE, MF, PFP) |
| `/api/deps/binary_status` | GET | Binary tool status (ATAT, orchid-mcp) |
| `/api/orchid/search` | POST | ORCHID system search |
| `/api/orchid/diagram` | GET | Fetch phase diagram data from ORCHID |
| `/api/pipeline/start` | POST | Start a step-based pipeline |
| `/api/pipeline/status` | GET | Pipeline run state and step log |
| `/files/<rel>` | GET | Serve file from path1 |
| `/api/switch_workspace` | POST | Persist `active_workspace` to config |
| `/blade/` | GET | BLADE dashboard HTML (all `/api/` calls rewritten to `/blade/api/`) |
| `/blade/api/status` | GET | BLADE pipeline stage status |
| `/blade/api/sqs` | GET | SQS run tiles |
| `/blade/api/structure` | GET | ATAT structure as XYZ |
| `/blade/api/trajectory` | GET | Live trajectory XYZ |
| `/blade/api/compositions` | GET | Composition list with stage flags |
| `/blade/api/energy` | GET | Energy convergence for a composition |
| `/blade/api/plots` | GET | Output plot listing |
| `/blade/api/image` | GET | Serve image from BLADE Files/ |
| `/blade/api/live_trajectory` | GET | Most recently modified trajectory |
| `/blade/api/log` | GET | Last N lines of nohup.out |
| `/blade/api/toml` | GET | Raw TOML config text |
| `/blade/api/toml_read` | GET | Parsed TOML as JSON |
| `/blade/api/toml_write` | POST | Patch TOML key(s) in-place, preserving comments |

## Requirements

- Python ≥ 3.11 (stdlib only — no extra Python deps for the server itself)
- [`MaterialsFramework`](https://github.com/dogusariturk/MaterialsFramework) — MLIP calculator + analyzer library
- [`PhaseForge`](https://github.com/dogusariturk/PhaseForge) — CALPHAD TDB fitting layer
- [`BLADE`](https://github.com/ichasekatz/BLADE) — SQS generation + MLIP relaxation pipeline that PhaseForge Studio fronts
- `mcsqs` / `sqs2tdb` / `corrdump` from [ATAT](https://www.brown.edu/Departments/Engineering/Labs/avdw/atat/) — set `atat_bin_dir` in `config.json` to point at the binary directory (or put them on `$PATH`)

The dependency manager (Setup tab) detects which frameworks are installed and lets you install or clone missing packages without leaving the browser.

## Citation

If you use PhaseForge Studio in your research, please cite:

```bibtex
@software{katz_phaseforge_studio_2026,
  author  = {Katz, Chase},
  title   = {{PhaseForge Studio}: Browser-based dashboard for MaterialsFramework / BLADE / PhaseForge pipelines},
  year    = {2026},
  url     = {https://github.com/ichasekatz/PhaseForgeStudio},
  license = {GPL-3.0-or-later},
}
```

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
