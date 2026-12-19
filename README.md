# Pregabalin in Tourette syndrome — docking, validation and molecular dynamics

Code for the in-silico work in *Pregabalin as a Potential Treatment for Tourette
Syndrome: A Bioinformatics Targeting of SLITRK1 and HDC*.

Everything here runs in Google Colab. The notebooks are meant to be run in
order; each installs what it needs.

## What is here

| Path | What it does |
|---|---|
| `notebooks/01_docking_and_validation.ipynb` | Receptor preparation, P2Rank pocket prediction, AutoDock Vina docking, redocking validation, the ubiquitin negative control |
| `notebooks/02_molecular_dynamics.ipynb` | System building, equilibration and 3 × 10 ns production per complex in OpenMM, with checkpointing and Drive mirroring |
| `notebooks/03_figures.ipynb` | Score plot, interaction maps and the PyMOL renderings |
| `notebooks/04_paper_figures_from_drive.ipynb` | **Run this one to get every paper figure.** Mounts Drive, reads the results already there, rebuilds all nine figures into `pregabalin_TS/figures_paper/` and writes a list of where each one goes in the manuscript |
| `scripts/replicate_statistics.py` | Recomputes every number quoted in the manuscript from the two result archives |
| `scripts/figure_pose_composite.py` | Builds Figure 2 from three PyMOL renders |
| `scripts/contact_types.py` | Breaks the contacts down by type (hydrophobic, hydrogen bond, ionic, water bridge), as Desmond's SID panel does |
| `scripts/make_video.py` | Renders an MP4 of one trajectory |

## Getting the figures

Open `notebooks/04_paper_figures_from_drive.ipynb` in Colab and run all cells.
It mounts Drive, reports what it found, and writes every figure plus
`figure_placement.md` into `MyDrive/pregabalin_TS/figures_paper/`. Nothing is
re-simulated; only the contact-type analysis reads the trajectories, and that
takes about three minutes per complex. No GPU needed.

## Method, in short

Receptors were prepared with PDBFixer at pH 7.4, keeping the oxidised cysteine
at position 255 of 4E1O in the polymer. Search boxes of 24 Å were centred on the
top P2Rank pocket; the control was docked blind in a 30 Å box. Docking used
AutoDock Vina 1.2.7, exhaustiveness 16, nine poses, seed 42.

The protocol was validated by redocking the crystallographic ligand of 4E1O.
Only the preparation that reproduced the deposited pose to better than 2.0 Å
(cofactor retained, 1.70 Å) was carried into production and simulation.

Simulations used OpenMM 8.6.1 with Amber ff14SB for the protein, Open Force
Field Sage for the ligand and cofactor, and TIP3P water in a dodecahedral box
with 1.0 nm padding at 0.15 M NaCl. PME with a 1.0 nm cutoff, constrained bonds
to hydrogen and hydrogen mass repartitioning allowed a 4 fs step. Each complex
was minimised, held 200 ps at constant volume with restraints, 500 ps at
constant pressure without, then run 10 ns in NPT at 300 K and 1 bar. Three
replicas per complex from seeds 1, 2 and 3.

All standard deviations in the manuscript are taken across the three replicas,
not across the frames of a single trajectory.

## Reproducing the numbers

```bash
python scripts/replicate_statistics.py pregabalin_TS_results.zip pregabalin_MD_results.zip
```

## Contact types

```bash
python scripts/contact_types.py HDC_pregabalin
python scripts/contact_types.py SLITRK1LRR_pregabalin
```

Criteria are geometric and use heavy atoms only: hydrophobic, a ligand carbon
within 4.0 Å of a protein carbon; hydrogen bond, a ligand N or O within 3.5 Å
of a protein N or O; ionic, a charged ligand atom within 4.0 Å of an
oppositely charged protein atom; water bridge, one water oxygen within 3.5 Å
of both. There is no angular term, so a hydrogen bond here means a
donor-acceptor pair close enough to form one, not a validated bond.

In the HDC pocket no water lies within 5 Å of pregabalin, so that complex has
no water bridges at all; the ligand is fully enclosed. On the SLITRK1 LRR
surface it is solvated throughout.

## Reproducing a video

```bash
python scripts/make_video.py HDC_pregabalin          # stable in the pocket
python scripts/make_video.py SLITRK1LRR_pregabalin   # leaves the surface
```

For the SLITRK1 run the camera is locked on the starting site, so the ligand is
seen to move away from it. With a camera that follows the ligand the same
trajectory would look stable, which is the opposite of what happens.

## Things that cost time to find out

- `mdtraj.image_molecules(anchor_molecules=...)` takes `Atom` objects. Passing
  atom indices raises `AttributeError: 'numpy.int64' object has no attribute 'index'`.
- Unwrapping across periodic boundaries by hand gave ligand RMSD values up to
  82 Å. `image_molecules` with the protein as anchor gives the right answer.
- Writing a ligand PDBQT with Open Babel's `-xr` flag produces a rigid ligand
  with no error message and a meaningless docking result. The torsion count of
  the prepared file is worth checking: pregabalin has six.
- A dodecahedral box holds the same minimum image distance in about 70% of the
  volume of a cube: 138,000 atoms become 96,000, and the run is 1.4× faster.
- Colab's own ffmpeg is built without libx264, so it falls back to mpeg4, which
  Windows will not play inside an MP4. The `imageio-ffmpeg` wheel ships a static
  build that has libx264.
- libx264 refuses an odd width or height. 1200 × 675 fails; 1280 × 720 works.
- ffmpeg writing its output onto the Google Drive FUSE mount fails. Encode
  locally, then copy.

## Software

AutoDock Vina 1.2.7 · P2Rank 2.5 (on JDK 17; newer JDKs break its Groovy) ·
OpenMM 8.6.1 · OpenFF Toolkit 0.19.1 · openmmforcefields 0.16.0 · PDBFixer ·
MDTraj 1.11 · RDKit · PyMOL 3.1 · Open Babel

## Data

Trajectories are about 1.2 GB per replica and are not in this repository. The
docking outputs, analysis tables and figures are in the result archives the
scripts above take as arguments.
