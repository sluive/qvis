# Q-Vis

![status](https://img.shields.io/badge/status-in%20development-orange)
![python](https://img.shields.io/badge/python-%E2%89%A53.12-blue)
![license](https://img.shields.io/badge/license-evaluation%20only-red)

**Charge and electron-density redistribution along reaction paths of transition-metal systems.**

Q-Vis is a desktop application in development. It reads quantum-chemistry output for a sequence of structures along a reaction path (NEB, IRC, or hand-picked intermediates and transition states), maps atoms consistently across that sequence, and shows how charge and electron density move during the reaction.

It is written for organometallic chemistry: Pt/Pd/Rh complexes, C–H activation, ligand exchange, dissociation, ferrocenophanes and mixed-valence charge transfer. The main input is ORCA, with ADF/AMS as a secondary source.

> This repository only describes the project and reports progress. The source code is developed in a private repository. See [Access](#access).

---

## Why Q-Vis is strict

Results from Q-Vis are meant to be usable in publications, so the software enforces rules that earlier versions broke:

- **Every number has a provenance.** A value is either computed by a quantum-chemistry program, a documented deterministic transformation of one, or visibly labelled **MODEL**. Interpolated values are labelled as interpolated.
- **No mixed charge schemes and no silent fallbacks.** Every charge array carries its scheme (Hirshfeld, MBIS, VDD, …). Combining two schemes is an error, never a fallback chain.
- **A missing value stays missing.** It is never replaced by 0.
- **No guessed file formats.** A parser reads only layouts confirmed by a real output file. Formats not seen yet are refused rather than guessed.
- **Bond perception that understands metals.** Hapticity (η²–η⁶, including bridged ferrocenophanes) comes from graph logic, not pair thresholds.
- **Tested only on real data.** Every test file has recorded provenance, licence and checksum. Converted data can never pass a test meant for native program output.

## Progress report

*Last updated: 5 December 2026*

| Phase | Content | Status |
|---|---|---|
| 0 | Scaffold, typed data model, units, elements, XYZ reader | ✅ done (Sep 2026) |
| 1 | Input: ORCA path files, ADF/AMS, cube files, normalized property files | ✅ done, partly: ORCA 6.1 property files await real output |
| 2 | Bond perception, fragments, atom mapping, supersystem, `qvis map` | ✅ done (Oct 2026) |
| 3 | Interpolation, charge analysis, flow model, Quantum Cubi, `qvis analyze` | 🔍 in review (Nov 2026) |
| 4 | 3D renderer | ⏳ next |
| 5 | Desktop GUI | planned |
| 6 | Exports and project file v2 | planned |
| 7 | Extended ADF/AMS importer | planned |
| 8 | Installers, user guide, science documentation | planned |

### What works today

- **Reading structures and paths:** XYZ files (standard, headerless, multi-frame), ORCA NEB energy profiles, ADF/AMS results (geometry; Mulliken, Voronoi and VDD charges) and cube files.
- **Bond perception for metal complexes,** with η^n hapto interactions and an explanation of every bonding decision.
- **Atom mapping along a reaction path.** Atoms are tracked across all structures, including atoms that leave or appear, and each step gets an RMSD, its changed bonds and a confidence score. On a seven-structure Pt test path, all atoms map at every step (RMSD 0.08–0.51 Å, at most two changed bonds per step).
- **Charge analysis** (in review): per-atom and per-fragment charge changes with strict charge-conservation bookkeeping, and charges along the path's arc length.
- **Flow model** (in review, labelled MODEL): a single minimum-norm solver for electron flow over the bond graph.
- **Density analysis** (in review): density differences, Laplacian and charge-displacement curves.
- **Quantum Cubi** (in review): fragment-level analysis of polarization and charge transfer between fragments, with automatic detection of the analysis tier the available data supports.
- **Command line:** `qvis map`, `qvis analyze` (CSV with unit, provenance and charge scheme for every value) and `qvis export-orca` (ORCA single-point inputs).

### Quality

- 464 automated tests pass, run on Linux and Windows in CI.
- 14 tests are declared as waiting for specific real ORCA output files. No other test is allowed to be skipped or expected to fail.
- The scientific core is type-checked in strict mode and has no GUI dependencies.

### Waiting for data

Some features are blocked until real program output exists:

- ORCA 6.1.x property files (`.property.txt` / `.property.json`) with Hirshfeld, MBIS, CHELPG or RESP charges
- ORCA IRC trajectories and electric-field jobs
- ORCA `orca_plot` density cubes
- ORCA EDA-NOCV and DLPNO-LED outputs

If you can share such files under a licence that allows redistribution, please get in touch.

### Next

Phase 4: an offscreen-tested 3D renderer with persistent scene actors, colour maps, ghost atoms for atoms that leave or appear, hapto bonds and field arrows. Phase 5 then builds the desktop GUI on top of it.

## Access

Q-Vis is not open source. During testing it is available under the **Q-Vis Evaluation License**: you may install and run it to evaluate and test it. Redistribution, modification and commercial use are not permitted.

To request access for testing, contact [sluive on GitHub](https://github.com/sluive).

## Acknowledgements

The test suite uses public data:

- ORCA NEB calculations: Zenodo [10.5281/zenodo.13943696](https://doi.org/10.5281/zenodo.13943696) (CC BY 4.0)
- ADF/AMS calculation: RODARE [10.14278/rodare.3200](https://doi.org/10.14278/rodare.3200) (CC BY 4.0)
- [1]Silaferrocenophane crystal structure: Crystallography Open Database 2003339 (CC0)
- tmQM dataset, 2024 release (MIT)

---

© 2026 sluive. All rights reserved.
