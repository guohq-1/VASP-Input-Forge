#########################################################################
### Manual for Preparing VASP Input Files
### This manual is based on:
### Personal computational scripts by Guo Hengquan, a PhD student at UNIST,
### the VASP Wiki,
### LVASPTHW (https://lvaspthw.readthedocs.io/en/latest/),
### AICC (https://github.com/JCLiuGroup/AI-Computational-Chemist)
#########################################################################
### Purpose: consolidate methods and support AI agent and skill development
#########################################################################


| Field | Details |
|---|---|
| Software | VASP |
| Language | English (file names, commands, and keywords are preserved verbatim) |
| Coverage | Creating, checking, and iterating VASP input files from scratch |
| Version policy | Version-neutral core; verify version-sensitive tags against the official Wiki for the installed version |
| Official sources last verified | 2026-07-16 |
| Status of examples | All examples are templates that must be adapted and validated; none is claimed to be production-ready |

> This manual focuses specifically on how to prepare input files.  `POTCAR` is subject to the VASP license, so its contents are not reproduced here.

Recommended order of use: first finalize the computational protocol in Section 2. Then prepare the structure, PAW datasets, and k-point input as described in Sections 3–5. Select only one primary task from Section 6, and add cross-task modules from Section 7 only when needed. Next, perform the preflight checks in Section 8 and use Section 10 for acceptance. Consult the diagnostic sequence in Section 9 only when a problem occurs.

## 1. Input File Components

A standard VASP calculation is organized around four types of input:

| File or setting | Purpose | Most important preparation constraint |
|---|---|---|
| `POSCAR` | Lattice, elements, atom counts, coordinates, and optional constraint flags | The element order must match `POTCAR` |
| `POTCAR` | PAW datasets and associated default parameters | Obtain only from an authorized distribution; concatenate in the same order as `POSCAR` |
| `INCAR` | Electronic structure, ionic motion, output, and algorithm controls | Use the smallest task-specific set of tags; avoid legacy tags whose purpose is not understood |
| `KPOINTS` or `KSPACING` | Brillouin-zone sampling | Choose one clearly defined approach and converge it for the target observable |

Some tasks also read `WAVECAR`, `CHGCAR`, `ICONST`, or multi-image directories, but these do not replace the modeling decisions above. According to the official documentation, a `KPOINTS` file is not required when `KSPACING` is used in `INCAR`; always verify the exact behavior for the installed version.

## 2. Decisions to Make Before Writing Files

### 2.1 Modeling and Computational Decisions

Make the following decisions before copying any template:

1. **Task**: single-point energy, ionic relaxation, cell relaxation, DOS, band structure, a preparatory static calculation for Bader analysis or a work function, AIMD, vibrations, NEB/CI-NEB, or the Improved Dimer Method.
2. **Periodicity model**: bulk, slab/surface, one-dimensional system, or isolated molecule; determine whether vacuum thickness and dipole treatment must be converged.
3. **Method protocol**: functional, dispersion correction, PAW datasets, `ENCUT`, k points, smearing, spin, DFT+U, and symmetry.
4. **Comparison protocol**: calculations contributing to an energy difference must use consistent and mutually comparable settings.
5. **Computing environment**: VASP version, `vasp_std`/`vasp_gam`/`vasp_ncl`, the licensed pseudopotential library, and the site-specific launch procedure.

### 2.2 Input Assembly Rules

A task-specific `INCAR` should be assembled as follows:

```text
Common electronic-structure block
+ one task block (static / relaxation / DOS or bands / density or local-potential output / phonons / AIMD / NEB or Dimer)
+ required physics modules (magnetism, DFT+U, dispersion, dipole, solvent, and so on)
+ fresh-start or restart and output strategy
+ performance settings validated by benchmarks on the target machine
```

| Selection layer | Rule | Typical conflict |
|---|---|---|
| Primary task | Select only one per run directory | Ordinary relaxation, AIMD, phonons, NEB, and Dimer cannot share the same ionic-update block |
| Startup mode | Choose a fresh calculation, a `WAVECAR` restart, or `CHGCAR` initialization | Do not hard-code `ISTART=1, ICHARG=1` as the default for every task |
| Dispersion method | Usually select only one per method protocol | Do not enable both `IVDW` and `LUSE_VDW` without a justified reason |
| Charge and electrostatics | Add only when required by the physical model | `NELECT`, dipole correction, charged-system finite-size treatment, and implicit solvation must be mutually consistent |
| Performance settings | Add last | `NPAR`/`NCORE`, `KPAR`, and `NSIM` must not change the scientific definition of the method |

Keep each keyword in only one place in the final `INCAR`. If assembly from multiple fragments produces two different values of `IBRION`, `ISIF`, `POTIM`, `ISMEAR`, or `GGA`, the task blocks have not been separated correctly and the calculation must not be submitted.

### 2.3 Recording the Computational Protocol

Maintain a short protocol table for each calculation set:

| Item | Entry |
|---|---|
| Target observable | `<energy / forces / stress / DOS / barrier / ...>` |
| VASP version and build | `<version, CPU/GPU, standard/noncollinear>` |
| Structure source | `<database / experiment / previous calculation>` |
| PAW mapping | `<element -> POTCAR label>` |
| Functional and corrections | `<PBE / SCAN / hybrid / D3 / +U / ...>` |
| Convergence variables | `<ENCUT, k mesh, vacuum, smearing, ...>` |
| Acceptance metric | `<energy/atom, force, stress, gap, ...>` |

## 3. Preparing `POSCAR`

### 3.1 General Template

```text
<comment identifying system and revision>
1.0
  <a1x> <a1y> <a1z>
  <a2x> <a2y> <a2z>
  <a3x> <a3y> <a3z>
<Element_1> <Element_2> ...
<N_1>       <N_2>       ...
Selective dynamics
Direct
  <s1> <s2> <s3>  T T T
  <s1> <s2> <s3>  F F F
  ...
```

Preparation procedure:

1. Write the three lattice vectors as rows, then check their lengths, angles, handedness, and units. To prevent rounding errors from interfering with symmetry detection, retain at least seven significant digits in the lattice and coordinates.
2. List the element symbols and the number of atoms of each element. Coordinate lines must be grouped in the same element order.
3. `Direct` denotes fractional coordinates, whereas `Cartesian` denotes Cartesian coordinates. Do not change only the keyword without transforming the values.
4. Retain `Selective dynamics` only when degrees of freedom must be constrained. `T` allows motion in that direction, and `F` fixes it. These flags always refer to the direct-lattice-vector directions, even when the coordinates are entered in `Cartesian` mode.
5. Use a visualization tool to inspect periodic boundaries, short contacts, duplicate atoms, the slab normal, and constrained layers.

### 3.2 Notes for Common Models

- **Bulk**: k-point densities for primitive and conventional cells cannot be compared directly using identical mesh integers; compare reciprocal-space density instead.
- **Slabs/surfaces**: vacuum is normally placed along one lattice direction, and the corresponding k-point mesh dimension should be 1. If atoms must relax while the vacuum is held fixed, avoid settings that change all cell degrees of freedom. In `Direct` coordinates, lengthening only the vacuum-direction lattice vector also changes the Cartesian atomic positions. After changing the vacuum, recenter the structure and recheck interlayer distances, or first convert to a controlled Cartesian modeling workflow.
- **Molecules/clusters**: use a sufficiently large cell and the Γ point, and adopt a dedicated treatment for charged systems, dipoles, and finite-size effects.
- **NEB**: all images must have identical lattices, elements, atom counts, and atom ordering. Converge the two endpoints separately first.

### 3.3 `POSCAR` Self-Check

- The sum of the element counts equals the number of coordinate lines.
- Nearest-neighbor distances are chemically reasonable, with no accidental overlap across periodic boundaries.
- Selective-dynamics flags act on the intended atoms and directions.
- Lattice and coordinate precision is sufficient for stable detection of the intended symmetry, and Cartesian atomic positions remain correct after any vacuum change.
- The element order is fixed and will be reused for `POTCAR`, `MAGMOM`, and DFT+U arrays.

## 4. Preparing `POTCAR`

`POTCAR` must be obtained from a VASP pseudopotential distribution that the institution or individual is licensed to use. Do not copy files of unknown provenance from paper supplements, public repositories, or another person's calculation directory.

Preparation principles:

1. Select a PAW label for each element that is consistent with the research protocol, including whether semicore variants are used.
2. Concatenate the datasets strictly in the species order of `POSCAR`. If the element line contains the same element twice as two distinct species, repeat the corresponding `POTCAR` segment in that same order. Increasing the number of atoms alone does not require repeating a pseudopotential segment.
3. Record the `TITEL`, `ENMAX`, `ZVAL`, release date/library version, and checksum of each segment. Do not modify the contents.
4. Use the largest `ENMAX` to design the `ENCUT` convergence test. Use `ZVAL` to verify the electron count and the valence-electron reference for later Bader analysis instead of treating a historical value as a permanent default.

The following command is conceptual; the paths are placeholders:

```bash
cat <licensed_paw_root>/<set_for_Element_1>/POTCAR \
    <licensed_paw_root>/<set_for_Element_2>/POTCAR \
    > POTCAR
```

Then verify the concatenation order and metadata:

```bash
grep 'TITEL' POTCAR
grep 'ENMAX' POTCAR
grep 'ZVAL' POTCAR
```

Do not store or distribute the contents of `POTCAR` in a public database.

## 5. Preparing the k-Point Input

### 5.1 Explicit `KPOINTS`

Template for a Γ-centered automatic mesh:

```text
Automatic mesh; replace after convergence test
0
Gamma
<kx> <ky> <kz>
0 0 0
```

The following common starting points are only for designing tests:

- An isolated molecule in a large vacuum box: `1 1 1`.
- A slab: `<kx> <ky> 1`, where 1 must correspond to the nonperiodic/vacuum direction.
- A bulk system: choose the three dimensions to obtain an approximately uniform density based on the reciprocal-lattice-vector lengths.

Increase the mesh density step by step and monitor the target observable, not only the total energy. Metals, stress, forces, DOS, and energy barriers may require different densities.

### 5.2 Using `KSPACING`

Alternatively, use the following in `INCAR`:

```ini
KSPACING = <converged reciprocal-space spacing in Angstrom^-1>
KGAMMA   = .TRUE.
```

In this case, normally omit `KPOINTS` so that team members cannot misinterpret which setting is active. Record the mesh that VASP actually generates, and confirm that sampling remains comparable across different cells. Consult the current VASP Wiki for the definition and version-specific behavior of `KSPACING`.

### 5.3 k-Point Convergence Record

Hold the structure, `POTCAR`, `ENCUT`, magnetic state, smearing, and all other parameters fixed while increasing the sampling density in one direction at a time. For example, candidate slab meshes might begin with `<3 3 1>`, `<5 5 1>`, and `<7 7 1>`, but the specific values in the non-vacuum directions must be redetermined from the reciprocal lattice. Record at least the following for each candidate:

- The mesh or `KSPACING`, Γ-centered/Monkhorst scheme, and number of irreducible k points.
- The smearing settings, energy per atom, maximum force, stress, and actual runtime.
- The change in the target observable relative to the preceding level, and the reason for the final selection.

Change only the k-point setting in each test, and choose the tolerance according to the research objective. Local operating notes use `N_i×|a_i|≈45 Angstrom` as an empirical first-pass candidate for structure-relaxation, static, and DOS meshes. This is not an official VASP rule and is inadequate for non-orthogonal cells; it may only be used to generate initial candidates and must not replace the convergence tests above.

## 6. Preparing `INCAR`

Assemble the actual file from the common block in Section 6.1, the startup/output strategy in Section 6.2, one primary task from Sections 6.3–6.9, and any required add-on modules from Section 7. Values in a task fragment should replace the corresponding common-block or default values; do not leave duplicate instances of the same keyword in the final `INCAR`.

### 6.1 Common Electronic-Structure Block

First create a common block that does not specify an ionic-update method. Then add exactly one task block from the remainder of this section:

```ini
SYSTEM = <system-and-stage-id>

# Method: add only the tags required by the selected functional
# GGA = PE              # example: PBE only

ENCUT  = <converged value in eV>
PREC   = <precision selected for the target property>
ALGO   = <electronic minimizer verified for this system and version>
LREAL  = <.FALSE. or tested Auto>
EDIFF  = <electronic convergence threshold>

ISMEAR = <occupation method>
SIGMA  = <smearing width in eV when applicable>

ISPIN  = <1 or 2>
# MAGMOM = <deliberate initial moments when ISPIN=2>

ISYM   = <task-appropriate symmetry mode>
```

Do not hard-code `ENCUT=450`, `ISPIN=2`, `NELM=200`, or `ISYM=0` here. These values depend on the PAW datasets and target property, the magnetic state, SCF behavior, and the task, respectively. Selection guidance is consolidated in Section 7.1 rather than repeated in every task template.

### 6.2 Fresh Starts, Restarts, and Output Strategy

A fresh calculation normally starts from superposed atomic charge densities:

```ini
ISTART = 0
ICHARG = 2
```

To continue the orbitals from a compatible `WAVECAR`:

```ini
ISTART = 1
ICHARG = 0
```

Use `ICHARG=1` to initialize from `CHGCAR`. Fixed-charge band-structure or DOS calculations commonly use `ICHARG=11`, but only after a self-consistent calculation that covers the full Brillouin zone and after checking conditions such as `LMAXMIX`. `ISTART=2` preserves the old plane-wave basis and is mainly intended for specific restarts that require a consistent basis; it does not simply mean "the same `ENCUT`."

`CONTCAR` is an output file, whereas the next VASP run still reads `POSCAR`. Before a restart, confirm that `CONTCAR` is complete and physically reasonable, then explicitly copy it to `POSCAR` for the next stage. `ISTART=1` does not switch the structure file automatically.

```ini
LWAVE  = <.TRUE. if WAVECAR is needed>
LCHARG = <.TRUE. if CHGCAR is needed>
NWRITE = <normal verbosity or a deliberate diagnostic level>
```

Disabling `LWAVE` or `LCHARG` saves disk space but removes the corresponding restart or postprocessing file. Add detailed timing options such as `LPETIM` only for performance diagnostics.

### 6.3 Static Calculations

Add the following after the common electronic-structure block:

```ini
IBRION = -1
NSW    = 0
```

Final energies, DOS-preparation ground states, electronic densities, and postprocessing static calculations may require a tighter `EDIFF`, a denser k-point mesh, and task-specific output. Do not reuse the smearing scheme from the relaxation stage as the final static scheme without validation.

### 6.4 Ionic and Cell Relaxation

Choose the optimizer according to the structure's distance from a local minimum. `IBRION=2` (CG) is a robust starting point. For systems with many degrees of freedom that are already close to a minimum, test `IBRION=1` (RMM-DIIS). For a poor initial structure, consider initial pre-relaxation with `IBRION=3` (damped MD). Ordinary `IBRION=1/2/3` optimizations all use `POTIM` to scale the step size. The official default is `0.5`, but the actual value should be established with short tests. For `IBRION=2`, the `trialstep` value in the output can be used to estimate a better step size for the next run as "current `POTIM×trialstep`."

A negative `EDIFFG` stops the calculation based on the norm of the force on every atom, which is usually more intuitive than the positive criterion based on the energy difference between successive ionic steps. Values such as `-0.05`, `-0.03`, `-0.02`, and `-0.01 eV/Angstrom` can be tested as a progression, but these are only test levels. The final threshold must be determined from the required accuracy of energy differences, geometries, frequencies, or barriers. `EDIFFG` is not applicable to AIMD.

#### 6.4.1 Ionic Relaxation at Fixed Cell

```ini
IBRION = <ionic optimizer; 2 is a robust common starting choice>
NSW    = <maximum ionic steps>
ISIF   = 2
EDIFFG = <negative force threshold in eV/Angstrom>
# POTIM = <only when deliberately overriding the optimizer step scale>
```

`EDIFFG<0` means that the force norm on every atom must be smaller than its absolute value. For slabs, interfaces, and molecular boxes, keep the cell fixed in most cases and use `Selective dynamics` to control fixed layers or directions.

Do not copy the VTST setting `POTIM=0` into an ordinary `IBRION=1/2/3` optimization. Here, `POTIM` controls the step-size scale, and a zero value may prevent structural motion.

#### 6.4.2 Bulk Cell Relaxation

```ini
IBRION = <ionic optimizer>
NSW    = <maximum ionic steps>
ISIF   = 3
EDIFFG = <negative force threshold in eV/Angstrom>
```

Cell optimization is more sensitive to Pulay stress, `ENCUT`, k points, and `PREC`. As a conservative example for volume-changing calculations, the official `ISIF` page uses `ENCUT=1.3×max(ENMAX)`. This remains only a starting point for convergence tests; determine the final value from the required stress, volume, and energy-difference accuracy. Do not apply the fully flexible `ISIF=3` setting directly to a model containing vacuum.

### 6.5 DOS and Band-Structure Input

#### 6.5.1 DOS

Starting from a converged structure, first decide between a self-consistent DOS calculation with a denser k-point mesh and a fixed-charge calculation based on a converged `CHGCAR`. Do not represent these two distinct workflows ambiguously by commenting and uncommenting `ICHARG` in one template.

For a one-step self-consistent DOS calculation:

```ini
IBRION = -1
NSW    = 0
LORBIT = <projection mode verified for the installed version>
NEDOS  = <energy-grid points>
EMIN   = <lower energy bound>
EMAX   = <upper energy bound>
```

For a two-step fixed-charge DOS workflow, use a regular mesh that covers the full Brillouin zone in the first self-consistent step and explicitly retain the charge density:

```ini
IBRION = -1
NSW    = 0
LCHARG = .TRUE.
```

In a separate directory, perform the second step with the same structure, `POTCAR`, functional, and `ENCUT`. Copy the converged `CHGCAR` and add:

```ini
IBRION = -1
NSW    = 0
ICHARG = 11
LORBIT = <projection mode verified for the installed version>
NEDOS  = <energy-grid points>
EMIN   = <lower energy bound>
EMAX   = <upper energy bound>
```

Appropriate values of `LORBIT` and `NEDOS` depend on the required projection resolution, output format, and installed version. Do not treat `LORBIT=11, NEDOS=3000` as a universal combination. `ISMEAR=-5` may be used for final static tetrahedron integration with a sufficiently dense Γ-centered k-point mesh; it must not be used for ionic relaxation. Small meshes, isolated molecules, and special occupation problems require a different scheme.

#### 6.5.2 Band Structure

First obtain a self-consistent `CHGCAR` from a regular mesh that covers the full Brillouin zone. Then, in a separate directory, use the same structure, `POTCAR`, functional, and `ENCUT`, and add:

```ini
IBRION = -1
NSW    = 0
ICHARG = 11
LORBIT = <projection mode if projected bands are needed>
```

Traditional line-mode `KPOINTS` template:

```text
Band path; verify against the relaxed cell symmetry
<points per segment>
Line-mode
Reciprocal
<kx1> <ky1> <kz1> ! <label-1>
<kx2> <ky2> <kz2> ! <label-2>

<kx2> <ky2> <kz2> ! <label-2>
<kx3> <ky3> <kz3> ! <label-3>
```

The path must match the symmetry of the relaxed cell. For fixed-charge calculations involving DFT+U or d/f orbitals, check `LMAXMIX`; otherwise, the energies or orbitals read from `CHGCAR` may be inconsistent with the original self-consistent calculation.

`KPOINTS_OPT` is available as of VASP 6.3.0. VASP first reaches self-consistency on the uniform mesh in the ordinary `KPOINTS` file and then performs a one-shot calculation at the additional k points specified in `KPOINTS_OPT` at the end of the same run. This is not a substitute for the self-consistent mesh. Verify the file format, parallelization restrictions, and output behavior for the installed version.

### 6.6 Charge-Density and Local-Potential Output

The tasks in this section are static calculations performed on a converged structure. They are not the same primary task as DOS, structural relaxation, or NEB. Add only the output tags required by the intended postprocessing.

#### 6.6.1 Preparatory Density for Bader Analysis

Task fragment for producing densities commonly used in Bader analysis:

```ini
IBRION = -1
NSW    = 0
LAECHG = .TRUE.
LCHARG = .TRUE.
```

`LAECHG=.TRUE.` reconstructs PAW all-electron densities on the fine FFT grid and writes `AECCAR0`, `AECCAR1`, and `AECCAR2`. `LCHARG=.TRUE.` retains the self-consistent valence charge density in `CHGCAR`. Here, "all-electron" has its PAW reconstruction meaning; it does not mean that the frozen-core electrons in `POTCAR` are treated as independent valence electrons. Postprocessing must use density files from the same calculation and define the net-charge reference using the `ZVAL` values recorded in Section 4. The basin electron count reported by a Bader program is not itself the signed net atomic charge.

#### 6.6.2 Local Potential for a Work Function

Perform a static calculation on a converged slab and add:

```ini
IBRION = -1
NSW    = 0
PREC   = Accurate
LVHAR  = .TRUE.

# For an asymmetric slab, only after verifying the surface-normal direction:
# LDIPOL = .TRUE.
# IDIPOL = <1, 2 or 3>
# DIPOL  = <fractional-x> <fractional-y> <fractional-z>
```

With `LVHAR=.TRUE.`, `LOCPOT` contains the ionic plus Hartree potential. This avoids using the exchange-correlation potential, which may be noisy in the vacuum region even though it should vanish there, as the work-function reference. The model must contain a sufficiently wide region along the surface normal that is free of charge density and electric field. Apply the dipole correction to an asymmetric slab only after validating it as described in Section 7.4; do not enable it unconditionally merely because a work function is being calculated.

For VASP versions later than 6.4.3, the following can also be used:

```ini
IDIPOL    = <surface-normal axis: 1, 2 or 3>
LVACPOTAV = .TRUE.
```

Here, `IDIPOL` specifies the vacuum-potential search direction and does not by itself enable `LDIPOL`. `LVACPOTAV` searches along that direction for a region with nearly zero field and charge density, then reports the vacuum potentials on both sides in `OUTCAR`. The current implementation is unavailable in VASP 6.4.3 and earlier. For those versions, perform a planar (two-dimensional) average of `LOCPOT`. Newer versions with HDF5 output may also support `WRT_POTENTIAL` as described in the official documentation. After preparing the input, independently converge the vacuum thickness, slab thickness, k points, dipole treatment, and electronic precision.

### 6.7 Phonons and Γ-Point Frequencies

Basic finite-difference fragment:

```ini
IBRION = 6
NFREE  = 2
POTIM  = <verified displacement; 0.015 Angstrom is the current common default>
EDIFF  = <tight threshold, normally 1E-6 or tighter after testing>
PREC   = Accurate
```

`IBRION=5/6` uses finite differences, whereas `7/8` uses DFPT. Current official guidance favors 6 or 8 because they can exploit symmetry. `NFREE=2` uses a central difference with displacements of ±`POTIM`. Do not present `NSW=0` for a frequency calculation as a rule that applies across versions; confirm that the run actually generates the expected displacements.

`ADDGRID=.TRUE.` may reduce some force noise, but it may also change numerical behavior. Converge the displacement amplitude, `ENCUT`, FFT grid, k points, supercell, and residual forces as a combined protocol. Γ-point frequencies do not replace a full phonon dispersion.

Only when an unstable-mode direction divided by `sqrt(mass)` is needed as the initial direction for the Improved Dimer Method in Section 6.9.3 should `NWRITE=3` also be used and the relevant eigenvector read from `OUTCAR`. This tag is not required for an ordinary frequency calculation.

### 6.8 AIMD

Add the following after the common electronic-structure block:

```ini
IBRION = 0
NSW    = <number of MD steps>
POTIM  = <time step in fs>
TEBEG  = <initial temperature in K>
TEEND  = <final temperature in K>
MDALGO = <thermostat/integrator choice verified for installed version>
ISIF   = <cell degrees of freedom consistent with the target ensemble>
ISYM   = 0
```

Thermostat-related tags depend on the algorithm and version, so consult the current official page. Begin with a short trajectory and check energy drift, temperature, electronic convergence, and anomalously short contacts before extending the production trajectory.

The common mapping is `MDALGO=1` for Andersen, `2` for Nosé–Hoover, `3` for Langevin, `4` for a Nosé–Hoover chain, and `5` for CSVR; `MDALGO=5` is available as of VASP 6.4.3. Each algorithm also requires its own coupling parameters. Legacy settings such as `SMASS=-3/-1` belong to the deprecated `MDALGO=0` workflow and must not be treated as universal ensemble switches for all MD algorithms.

### 6.9 NEB, CI-NEB, and the Improved Dimer Method

VASP NEB, VTST CI-NEB, and the built-in VASP Improved Dimer Method are three distinct tasks. NEB approximates a pathway with multiple images, VTST CI-NEB requires an extension patch, and the Improved Dimer Method searches for a saddle point from a single transition-state candidate and an initial unstable direction. The final `INCAR` may select only one of these ionic-update methods.

#### 6.9.1 Built-In VASP NEB

A typical directory structure is:

```text
neb-run/
├── INCAR
├── KPOINTS
├── POTCAR
├── 00/POSCAR
├── 01/POSCAR
├── ...
└── <last>/POSCAR
```

For `IMAGES=n`, prepare `n+2` two-digit directories. Place the separately optimized endpoints in `00` and the final directory, and place the `n` interpolated images in the intermediate directories. Every image must have the same lattice, elements, atom count, and atom order.

For the built-in VASP NEB implementation, use the following task fragment:

```ini
IMAGES = <number of intermediate images>
SPRING = -5
IBRION = <built-in NEB-compatible optimizer, commonly 1 or 3>
POTIM  = <nonzero optimizer step parameter>
NSW    = <maximum ionic steps>
EDIFFG = <negative path-force threshold>
```

Do not copy settings solely because they appear in an old directory. First verify the endpoints, interpolation, atom mapping, k points, and structural ordering in every image. `SPRING=-5` is the usual official NEB setting, but the optimizer and step size must still be validated for the pathway.

#### 6.9.2 VTST CI-NEB

In this manual, `IOPT`, `ICHAIN`, `LCLIMB`, `LTANGENTOLD`, and `LDNEB` are treated as VTST extension tags. Use the following combination only when the executable is explicitly linked with and uses a VTST `IOPT` optimizer:

```ini
IBRION = 3
POTIM  = 0
IOPT   = <VTST optimizer verified for this build>
ICHAIN = 0
IMAGES = <number of intermediate images>
SPRING = -5
LCLIMB = <.FALSE. for an initial NEB stage; .TRUE. for a deliberate CI stage>
NSW    = <maximum ionic steps>
EDIFFG = <negative path-force threshold>
```

After launch, confirm in `OUTCAR` that the VTST version/identifier appears and that the NEB parameters are recognized. If `IBRION=3, POTIM=0` is used with an executable that lacks VTST, the images may not move at all. Advanced VTST tags such as `LTANGENTOLD` and `LDNEB` should normally remain at their defaults and be omitted from the input unless reproducing a specified protocol or diagnosing a particular problem.

#### 6.9.3 Built-In VASP Improved Dimer Method

The Improved Dimer Method uses one transition-state candidate; it does not use `IMAGES`, `SPRING`, `IOPT`, or the VTST tag `LCLIMB`. The minimal task fragment is:

```ini
IBRION = 44
NSW    = <maximum ionic steps>
ISIF   = 2
EDIFFG = <negative force threshold selected for the saddle-point search>
```

After the atomic coordinates in `POSCAR`, leave a blank line and provide `3N` dimer-axis components in exactly the same atom order:

```text
<normal POSCAR through the last atomic coordinate>

<dx1> <dy1> <dz1>
<dx2> <dy2> <dz2>
...
<dxN> <dyN> <dzN>
```

VASP normalizes this direction, so the vector norm is irrelevant, but the direction must correspond to the target reaction coordinate. It may be obtained from the principal unstable mode in the `NWRITE=3` vibrational output described in Section 6.7 after division by `sqrt(mass)`, or it may be a physically justified initial direction. The current implementation does not support lattice optimization with `ISIF>2`. Start from the official defaults for `FINDIFF`, `DIMER_DIST`, `MINROT`, `STEP_SIZE`, and `STEP_MAX`, and override them only when diagnosing a clearly identified problem. Do not inherit `POTIM=0.05` from an old local template.

After convergence, inspect `DIMER METHOD`, the curvature, and the forces in `OUTCAR`. Then perform a tighter frequency calculation to confirm that there is only one principal imaginary frequency and that it matches the target reaction coordinate. The highest-energy NEB image may serve as an initial Dimer guess, but it is not automatically a validated transition state.

## 7. Cross-Task Parameters, Physics Modules, and Version Compatibility

Section 6 answers "What should this run do?" This section answers "How should cross-task parameters and additional physical models be selected?" Add only the modules genuinely required by the research protocol.

### 7.1 Specific Settings for Common Electronic Parameters

Use this section to fill the placeholders in the common block in Section 6.1. The following values are robust starting points for ordinary PAW/GGA ground-state calculations, not universal final answers. Hybrid functionals, meta-GGA, SOC, noncollinear magnetism, GW/RPA, and response functions require their own official workflows. k points are not repeated here and must be converged independently as described in Section 5.

#### 7.1.1 Robust Baseline for an Ordinary System

For a system whose metallic or insulating character has not yet been established, begin with:

```ini
ENCUT  = <converged numeric value in eV>
PREC   = Accurate
ALGO   = Normal
LREAL  = .FALSE.
EDIFF  = 1E-6
NELM   = 60

ISMEAR = 0
SIGMA  = 0.05

# NELMIN = 4    # add for ionic relaxation or MD when needed
# ISYM   = 2    # ordinary symmetry-preserving PAW calculation only
```

`SIGMA=0.05` lies within the current official `0.03–0.10 eV` convergence range for Gaussian smearing. `NELM=60` is the default maximum; writing it explicitly only makes the protocol clear and does not mean that all 60 steps must be used. `ISYM=2` is appropriate only for an ordinary calculation intended to preserve spatial symmetry. Adjust it as described in Section 7.1.5 for slab adsorption, defects, NEB, AIMD, or expected symmetry breaking.

#### 7.1.2 `ENCUT`, `PREC`, `ALGO`, and `LREAL`

Read the largest `ENMAX` among all `POTCAR` segments and denote it by `E0`. Recommended test values are `E0`, `1.1×E0`, `1.2×E0`, and `1.3×E0`. Write the selected numeric value into `INCAR`; VASP does not evaluate expressions such as `ENCUT=1.3*ENMAX`.

| Parameter | Specific starting point | When to adjust | What to validate |
|---|---|---|---|
| `ENCUT` | Test from `E0` through `1.3×E0`; tests for cell properties, stress, and phonons should include the upper end | Rescan when the PAW labels or target observable changes, or when stress is unstable | Energy differences, maximum force, stress, lattice constants, or barriers |
| `PREC` | Use `Accurate` for geometry optimization, final static calculations, stress, and phonons; `Normal` may be tested for low-cost prescreening | Adopt `Normal` only if the target observable agrees with `Accurate` | Changes in energy, force, and stress caused by FFT grids |
| `ALGO` | Start with `Normal` for most systems | After stability is established, large systems or AIMD may test `Fast`; magnetic, DFT+U, meta-GGA, or hybrid systems may test `All` with `ISEARCH=1` in accordance with current official guidance | Whether each step reaches `EDIFF`, whether the magnetic state is stable, and whether forces and stress agree |
| `LREAL` | Use `.FALSE.` for small systems and reference calculations | For systems of roughly 30 atoms or more, test `Auto`; do not use legacy `On` or `.TRUE.` for a new protocol | Compare with `.FALSE.` and first confirm that the error is within the project tolerance, for example `1 meV/atom` |

When using `LREAL=Auto`, keep `ENCUT/PREC/LREAL/ROPT` identical for every member of an energy comparison. A structure may be relaxed with `Auto`, but final energies can be recomputed consistently with `.FALSE.`. `Fast` was updated in VASP 6.0. To reproduce the VASP 5 algorithm, use `Old Fast` explicitly rather than assuming that the two versions are equivalent.

The recommendation to use `ALGO=All, ISEARCH=1` applies to corresponding methods with a consistent energy functional. Methods such as mBJ that supply only a potential and do not have a consistent total-energy expression should continue to use `ALGO=Normal`. Before using `ISEARCH` with an older VASP release, consult the manual for that exact version.

#### 7.1.3 `EDIFF`, `NELM`, and `NELMIN`

| Task | Starting `EDIFF` | `NELM` | Starting `NELMIN` |
|---|---:|---:|---:|
| Ordinary static or DOS-preparation SCF | `1E-6 eV` | `60` | Default `2` |
| Ionic or cell relaxation | `1E-6 eV` | `60` | `4` |
| NEB | `1E-6 eV` | `60` | `4` |
| AIMD reference setting | `1E-6 eV` | `60` | `4`; test up to `8` if necessary |
| Finite-difference phonons/frequencies | Begin with `1E-7 eV` and check force noise | `60` | Usually retain the default |

For a large AIMD system, compare short trajectories using `EDIFF=1E-5` and `1E-6`. Use the looser value in production only if the forces, temperature, energy drift, and statistical quantities satisfy the same acceptance criteria. If many consecutive steps approach `NELM` or require more than about 40 electronic iterations, inspect the structure, occupations, spin, `ALGO`, and mixing parameters instead of immediately increasing `NELM` to 200.

#### 7.1.4 `ISMEAR` and `SIGMA`

| System and task | Recommended starting input | Restrictions and checks |
|---|---|---|
| Unknown character, or semiconductor/insulator relaxation | `ISMEAR=0`, `SIGMA=0.05` | Scan `SIGMA=0.03–0.10 eV`; do not use `ISMEAR>0` for semiconductors or insulators |
| Metal relaxation, metallic forces, or metallic phonons | `ISMEAR=1`, `SIGMA=0.20` | Adjust `SIGMA` and k points until the effect of the entropy term `T*S` in `OUTCAR` is below roughly `1 meV/atom` |
| Final bulk static energy or DOS | `ISMEAR=-5`; remove `SIGMA` | Use a sufficiently dense Γ-centered mesh that supports tetrahedra; do not use for the forces and stress in a metal relaxation |
| Physical electronic temperature required | `ISMEAR=-1`, `SIGMA=<k_B T in eV>` | Use only when Fermi–Dirac occupations are explicitly required, and record the electronic temperature |

With Gaussian smearing, the forces and stress correspond to the free energy, not the `SIGMA→0` extrapolated energy. Therefore, do not inspect only total energy; also converge forces and stress with respect to `SIGMA`.

#### 7.1.5 Overrides by Primary Task

| Primary task | Settings to override or confirm relative to the Section 7.1.1 baseline |
|---|---|
| Ordinary structural relaxation | `PREC=Accurate`, `EDIFF=1E-6`, `NELMIN=4`; large systems may validate `LREAL=Auto`; select occupations according to Section 7.1.4 |
| Cell/stress relaxation | Prefer `PREC=Accurate`, `LREAL=.FALSE.`, `EDIFF=1E-6`; the `ENCUT` scan should include `1.3×E0` |
| Final static calculation or DOS | `PREC=Accurate`, `LREAL=.FALSE.`, `EDIFF=1E-6`; a suitable bulk mesh may use `ISMEAR=-5` |
| Bader/work-function preparatory static calculation | Retain the same scientific parameters as the ground state being compared; use `PREC=Accurate` for a work function and add the required density or local-potential output from Section 6.6 |
| Phonons/frequencies | Begin with `PREC=Accurate`, `LREAL=.FALSE.`, `EDIFF=1E-7`; converge the displacement, `ENCUT`, FFT grid, k points, and supercell |
| AIMD | `ISYM=0`, `NELMIN=4`; first run a reference short trajectory with `ALGO=Normal`, `PREC=Accurate`, and `LREAL=.FALSE.`, then independently validate `Fast`, `Normal` precision, or `LREAL=Auto` |
| NEB/CI-NEB | Keep `ENCUT/PREC/LREAL/ISMEAR/SIGMA` identical across images; common starting values are `PREC=Accurate`, `EDIFF=1E-6`, `NELMIN=4`, and `ISYM=0` |
| Improved Dimer | Keep the same scientific settings as the transition-state candidate and endpoints; use `IBRION=44`, `ISIF<=2`, and a validated dimer axis; do not add NEB/VTST tags |

`ISYM=0` disables spatial symmetry while retaining time-reversal symmetry and is the official choice for AIMD. Only `ISYM=-1` disables symmetry completely. An ordinary bulk calculation may retain the common PAW default `ISYM=2`, but verify that the symmetry identified in `OUTCAR` is consistent with the structure, initial magnetic moments, and research objective.

### 7.2 Magnetism, DFT+U, and Charged Systems

```ini
ISPIN  = 2
MAGMOM = <initial moment for every atom, in POSCAR order>

LDAU     = .TRUE.
LDAUTYPE = <chosen formulation>
LDAUL    = <one entry per POSCAR element>
LDAUU    = <one entry per POSCAR element>
LDAUJ    = <one entry per POSCAR element>

# NELECT = <deliberately selected total electron count>
```

`ISPIN=2` must be accompanied by physically reasonable initial `MAGMOM` values. The presence of Pt or any other particular element does not by itself determine whether spin polarization is required. Compare multiple reasonable magnetic states and inspect their final total moments, local moments, and energies.

Order DFT+U arrays according to the element order in `POSCAR`. Record `LDAUTYPE`, the U/J values and units, their source, and the PAW/functional context. For fixed-charge DOS or band calculations that contain d/f orbitals, also check `LMAXMIX` according to the official `ICHARG` documentation.

Changing `NELECT` changes the total electron count: increasing `NELECT` adds electrons and makes the system more negatively charged. A charged periodic system also requires an electrostatic treatment compatible with its dimensionality, vacuum, dipole/finite-size corrections, or electrolyte compensation. Do not compare energies after changing only `NELECT`.

### 7.3 Dispersion: Select One Protocol

The minimal method fragment for PBE-D3(BJ) is:

```ini
GGA  = PE
IVDW = 12
```

As of VASP 5.3.4, `IVDW=12` denotes DFT-D3 with Becke–Johnson damping. Parameters such as `VDW_S6`, `VDW_S8`, `VDW_A1`, `VDW_A2`, and `VDW_RADIUS` normally use implementation defaults appropriate to the functional. Override them only to reproduce explicitly published custom parameters, and archive all values and sources.

Nonlocal vdW-DF belongs to a different method family:

```ini
LUSE_VDW = .TRUE.
GGA      = <exact value required by the selected nonlocal functional>
AGGAC    = <official recipe value>
# PARAM1, PARAM2 or Zab_vdW only when required by that exact recipe
```

The `GGA` values and parameters for optPBE, optB88, and vdW-DF2 recipes are not interchangeable and may depend on the VASP version. Do not enable `IVDW=12` and `LUSE_VDW=.TRUE.` together, which would double-count dispersion, unless implementing a theoretically justified and validated combined protocol.

### 7.4 Dipole Corrections and Electrostatic Boundaries

For an asymmetric slab containing vacuum, test:

```ini
LDIPOL = .TRUE.
IDIPOL = 3
DIPOL  = <fractional-x> <fractional-y> <fractional-z>
```

`IDIPOL=3` is valid only when the third lattice direction is the surface-normal/vacuum direction. `DIPOL` uses direct lattice coordinates and is usually placed near the ionic center of mass; it is not entered in a form such as `0 0 10 Å`. Increase the vacuum, compare calculations with and without the correction, and verify the stability of the planar-averaged potential and energy. `LMONO` is a more specialized monopole/dipole correction option and is not a default tag for every slab or VASPsol++ calculation.

Implicit solvation changes the electrostatic boundary and potential reference. Consequently, "always enable `LDIPOL` with VASPsol++" is not a valid rule. Use validated examples for the selected patch and compare energies, forces, potentials, and SCF behavior.

### 7.5 Minimal VASPsol++ Input and Compatibility

As of 2026-07-16, the VASPsol++ project repository lists version-specific patches for VASP 5.4.4 and 6.3.2, each with and without VTST. Do not assume direct compatibility with VASP 5.2.x, 5.3.x, 6.5.1, or another build. Record the patch version and run the examples distributed with the project.

Minimal solvent template:

```ini
LSOL = .TRUE.
ISOL = <1 for linear/local or 2 for nonlinear/nonlocal>
EB_K = <bulk dielectric constant; 78.4 is the documented water default>
```

Electrolyte template for VASPsol++ with `ISOL=2`:

```ini
LSOL    = .TRUE.
ISOL    = 2
C_MOLAR = <electrolyte concentration in mol/L>
R_ION   = <documented ionic radius in Angstrom>
# EFERMI_ref = <calibrated electron chemical potential in eV; constant-potential only>
```

`LAMBDA_D_K` is the Debye screening length in Å; a nonpositive value disables ionic screening. With `ISOL=2`, it may be used as an alternative description to `C_MOLAR`. Do not treat the two as independent concentration parameters and specify both arbitrarily. In the current project documentation, `TAU` is expressed in eV/Å² and its default depends on `ISOL`. Do not enter the unconverted numerical value from `0.75 J/m²` as `TAU=0.75`.

`LCHARGECOMP`, `CSOL`, and `NSOLVENT`, which appear in some composite templates, are not in the current VASPsol++ input list verified here. They may come from another branch or an older patch; use them only when the documentation distributed with the exact build explicitly supports them. Constant-potential calculations additionally require ionic screening, a calibrated potential reference, and verification of whether the reported thermodynamic quantity is the grand potential or a fixed-electron-number free energy.

### 7.6 Performance Settings and Migration of Legacy Input

`NPAR` has never been required for correct VASP 5/6 operation. It is a legacy band-parallelization control. Modern versions prefer `NCORE`, and the two must not be set simultaneously. OpenMP and GPU execution paths reset `NCORE` to 1, so add the following only after short benchmarks on the target node:

```ini
# NCORE = <CPU benchmark result>
# KPAR  = <compatible k-point parallelization>
# NSIM  = <benchmark result>
# LPLANE = <benchmark result for the exact build>
```

Record scientific input and performance input separately when possible. After changing parallelization tags, confirm that total energies, forces, stress, and convergence criteria remain unchanged within the expected numerical tolerance.

When migrating an old template, also note the following:

- Consider `VOSKOWN=1` only for a historical PW91 protocol that must be reproduced; do not carry it into PBE input with `GGA=PE`.
- VASP 6 updated `ALGO=Fast`; only `Old Fast` selects the VASP 5 algorithm. Do not replace verification of the actual version with a vague version comment.
- `NPAR`, `NSIM`, `LPLANE`, and `LPETIM` are not required for computational correctness. Values copied from another machine may reduce performance.
- Listing several VASP versions in a file title does not mean that every tag, VTST patch, or VASPsol++ patch in that file is compatible with all of them.

## 8. Directory Organization, Preflight Checks, and Launch

### 8.1 Recommended Directory Structure

```text
project/
├── protocol.md
├── relax/
│   ├── INCAR
│   ├── POSCAR
│   ├── POTCAR
│   └── KPOINTS
├── static/
├── dos/
├── bands/
├── bader/
├── work-function/
├── phonon/
├── md/
├── neb/
└── dimer/
```

Retain the actual inputs and important outputs for every stage. Do not allow multiple jobs to write to the same directory simultaneously.

### 8.2 Repository Preflight Check

Run the following from the root of this repository:

```bash
python3 vasp/scripts/check_inputs.py <run-directory>
```

Add the following option only when deliberately following the repository's original CPU performance policy:

```bash
python3 vasp/scripts/check_inputs.py --strict-performance <run-directory>
```

`--strict-performance` applies repository-specific checks for a legacy CPU/`NPAR` policy. It does not represent official requirements for modern VASP, GPU builds, or other clusters. The script can detect some missing files, element-mapping problems, and tag issues, but it cannot prove that the model is correct or replace VASP's own version checks. Explain every warning individually.

Also verify the segment order and metadata in the licensed `POTCAR` manually:

```bash
grep 'TITEL' <run-directory>/POTCAR
grep 'ENMAX' <run-directory>/POTCAR
grep 'ZVAL'  <run-directory>/POTCAR
```

If a task exits immediately after reading its input, inspect text encoding and line endings instead of blindly changing scientific parameters:

```bash
file <run-directory>/INCAR <run-directory>/POSCAR <run-directory>/KPOINTS
LC_ALL=C grep -n $'\r' <run-directory>/INCAR <run-directory>/POSCAR <run-directory>/KPOINTS
```

If `KSPACING` is used without `KPOINTS`, remove the nonexistent file from these commands. Only after confirming that CRLF line endings are present should a site-provided line-ending conversion tool be applied to a backup copy. Recheck the file contents afterward.

### 8.3 Short Trial and Production Launch

Select the executable according to the local cluster's MPI/scheduler procedure:

```bash
<site-launcher> <vasp_std-or-other-build> > vasp.out
```

First run a short trial in a separate directory and verify that:

- VASP reports the correct version, build, and parallel layout.
- The `POSCAR` elements correspond one-to-one with the `POTCAR` labels.
- The final `INCAR` contains only one primary task, with no duplicate keywords or obsolete alternatives.
- The k points, electron count, spin, functional, U/dispersion correction, and symmetry match the protocol.
- Version-sensitive built-in features such as `KPOINTS_OPT`, `LVACPOTAV`, and `IBRION=44`, as well as extensions such as VTST and VASPsol++, match the actual version and are recognized in the output.
- The first electronic/ionic step shows no obvious divergence, extreme forces, or overlapping atoms.
- The output files and restart strategy are compatible with the disk quota.

## 9. Common Errors and Repair Order

### 9.1 Misaligned Elements, Pseudopotentials, or Arrays

Symptoms: abnormal chemical behavior, an incorrect electron count, or `MAGMOM`/U applied to the wrong element.

Repair: first freeze the element order in `POSCAR`, then verify the `POTCAR` labels and every per-element or per-atom array segment by segment. Do not tune the convergence algorithm first.

### 9.2 Multiple Task or Startup Blocks Mixed Together

Symptoms: one `INCAR` contains contradictory `IBRION`, `POTIM`, `ISIF`, `MDALGO`, `IMAGES`, phonon, or fresh-start/restart tags, or the same keyword appears with multiple values.

Repair: return to Section 2.2 and reassemble the input from the common block, retaining only one primary task and one startup mode. Remove unrelated alternatives from the final file instead of leaving conflicting values as a commented parameter library.

### 9.3 Incompatible Version, Build, or Patch

First identify the actual VASP version, executable type, and compiled features, then consult the official Wiki for that version. If the input depends on a version-sensitive built-in feature such as `LVACPOTAV` or the Improved Dimer Method, or on a deprecated feature, VTST, VASPsol++, or an external library, confirm the tag/feature identifier in the output rather than trusting the file name alone.

### 9.4 Electronic Nonconvergence

Inspect, in order, short contacts in the structure, the electron count/charge, the initial spin state, smearing, k points, the algorithm, and mixing settings. If the structure or magnetic state is wrong, simply increasing `NELM` only prolongs an incorrect calculation.

Do not use `NELM=200` or `ALGO=All` as the first repair. First use the robust baseline in Section 7.1 to confirm the input and physical state. Increase `NELM` temporarily only after all upstream conditions are correct and the electronic residual shows a consistent, recoverable downward trend. `ALGO=All, ISEARCH=1` is mainly intended for cases covered by current official recommendations, such as magnetic systems, DFT+U, applicable meta-GGA functionals, or hybrid functionals. Methods such as mBJ that supply only a potential should continue to use `ALGO=Normal`. Every recovery procedure must recheck the final energy, forces, magnetic state, and occupations; a run merely finishing is not an acceptance criterion.

### 9.5 Unstable Ionic Relaxation, NEB, Dimer, or MD

Check the initial geometry, constraint flags, electronic convergence, force precision, `POTIM`, optimizer, cell degrees of freedom, and thermostat parameters. For a slab, first confirm that the vacuum is not being compressed. For VTST, verify that the patch is active. For Dimer, inspect the `3N` direction and curvature and confirm that no NEB tags are mixed in. For MD, first validate the time step with a short NVE or other appropriate stability test.

### 9.6 Results Run but Are Not Comparable

Check whether the PAW datasets/functional, `ENCUT`, k-point density, smearing, spin, U, dispersion, dipole/charge/solvent corrections, and reference states are consistent. Recompute inconsistent members rather than patching a results table afterward.

## 10. Acceptance Checklist After Preparing the Input

- [ ] All four input types are present, or the replacement of `KPOINTS` by `KSPACING` is explicitly documented.
- [ ] `POSCAR` has been visualized. The element counts, coordinate mode, significant digits, and constraint flags are correct, and Cartesian positions were not unintentionally rescaled after changing the vacuum.
- [ ] `POTCAR` comes from an authorized source, and the species order, `TITEL`, `ENMAX`, `ZVAL`, library version, and checksums have been recorded.
- [ ] The final `INCAR` consists of the common block and exactly one primary-task block, with no duplicate or mutually exclusive keywords.
- [ ] The fresh-start/restart mode is consistent with the actual `WAVECAR`, `CHGCAR`, and `POSCAR` files present.
- [ ] There is a convergence plan for `ENCUT`, k points, vacuum, smearing, and other sensitive parameters.
- [ ] Charge, spin, magnetic moments, DFT+U, dispersion, symmetry, and dipole treatment are all deliberate choices.
- [ ] Task tags match the intended static, relaxation, DOS/bands, Bader/work-function, phonon, AIMD, NEB/CI-NEB, or Improved Dimer calculation.
- [ ] Outputs required for Bader analysis, a work function, or other postprocessing are explicitly enabled, and sufficient disk space has been confirmed.
- [ ] The Improved Dimer `3N` direction follows the atom order, with no NEB or VTST tags mixed in.
- [ ] If VTST or VASPsol++ is used, the actual patch version and feature identifiers of the executable have been verified.
- [ ] The repository preflight check passes, and every warning has been explained.
- [ ] A short trial has been inspected for echoed input, electronic/ionic behavior, and output volume.
- [ ] The production directory, launch command, software version, and resource configuration are reproducible.

## 11. Official and Local Sources

- [VASP Wiki: Input](https://vasp.at/wiki/Input)
- [VASP Wiki: Input files](https://vasp.at/wiki/Input_files)
- [VASP Wiki: POSCAR](https://vasp.at/wiki/POSCAR)
- [VASP Wiki: POTCAR](https://vasp.at/wiki/POTCAR)
- [VASP Wiki: Preparing a POTCAR](https://vasp.at/wiki/Preparing_a_POTCAR)
- [VASP Wiki: Calculation setup](https://vasp.at/wiki/Calculation_setup)
- [VASP Wiki: KPOINTS](https://vasp.at/wiki/KPOINTS), [KSPACING](https://vasp.at/wiki/KSPACING), and [KPOINTS_OPT](https://vasp.at/wiki/KPOINTS_OPT)
- [VASP Wiki: ENCUT](https://vasp.at/wiki/ENCUT), [PREC](https://vasp.at/wiki/PREC), and [ALGO](https://vasp.at/wiki/ALGO)
- [VASP Wiki: EDIFF](https://vasp.at/wiki/EDIFF), [NELM](https://vasp.at/wiki/NELM), and [NELMIN](https://vasp.at/wiki/NELMIN)
- [VASP Wiki: ISTART](https://vasp.at/wiki/ISTART) and [ICHARG](https://vasp.at/wiki/ICHARG)
- [VASP Wiki: IBRION](https://vasp.at/wiki/IBRION), [POTIM](https://vasp.at/wiki/POTIM), [EDIFFG](https://vasp.at/wiki/EDIFFG), and [Structure optimization](https://vasp.at/wiki/Structure_optimization)
- [VASP Wiki: Nudged elastic bands](https://vasp.at/wiki/Nudged_elastic_bands) and [Improved dimer method](https://vasp.at/wiki/Improved_dimer_method)
- [VASP Wiki: ISIF](https://vasp.at/wiki/ISIF), [ISYM](https://vasp.at/wiki/ISYM), and [LREAL](https://vasp.at/wiki/LREAL)
- [VASP Wiki: ISMEAR](https://vasp.at/wiki/ISMEAR) and [Smearing technique](https://vasp.at/wiki/Smearing_technique)
- [VASP Wiki: LAECHG](https://vasp.at/wiki/LAECHG)
- [VASP Wiki: Computing the work function](https://vasp.at/wiki/Computing_the_work_function), [LVHAR](https://vasp.at/wiki/LVHAR), and [LVACPOTAV](https://vasp.at/wiki/LVACPOTAV)
- [VASP Wiki: IVDW](https://vasp.at/wiki/IVDW) and [LUSE_VDW](https://vasp.at/wiki/LUSE_VDW)
- [VASP Wiki: DIPOL](https://vasp.at/wiki/DIPOL)
- [VASP Wiki: NPAR](https://vasp.at/wiki/NPAR) and [NCORE](https://vasp.at/wiki/NCORE)
- [VASP Wiki: MDALGO](https://vasp.at/wiki/MDALGO)
- [VASP Wiki: Phonons from finite differences](https://vasp.at/wiki/Phonons_from_finite_differences)
- [VASP tutorials](https://vasp.at/tutorials/latest/)
- [VASPsol++ project repository and current input documentation](https://github.com/VASPsol/VASPsol/)
- [VTST Tools](https://theory.cm.utexas.edu/vtsttools/) and [VTST optimizers](https://theory.cm.utexas.edu/vtsttools/optimizers.html) (the project site may reject automated retrieval; open it in a regular browser)


## 12. Copyright and License
MIT License

Copyright (c) 2026 guohq-1(Guo Hengquan)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
