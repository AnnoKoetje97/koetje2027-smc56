# Koetje & Bartlett et al., Analysis scripts

Analysis code for the publication "Geometry-based recognition of single-stranded DNA drives human SMC5/6 binding in the presence of RPA". This repository contains Jupyter notebooks that process experimental data from single-molecule optical trapping (C-trap), fluorescence polarization, mass photometry, ATPase assays, and confocal fluorescence microscopy to produce publication figures.

> Structural / cryo-EM panels (Figure 6C–F, Figure 7, Supplementary Figures 7 and 9–12) and gel/alignment panels are **not** produced by this repository.

## Environment Setup

The project uses Conda for dependency management. Environment files are provided for multiple platforms:

```bash
# Choose the file matching your platform
conda env create -f environment_mac.yml          # macOS Apple Silicon
conda env create -f environment_mac_intel.yml     # macOS Intel
conda env create -f environment_linux.yml         # Linux
conda env create -f environment_windows.yml       # Windows

conda activate smc56_ssdna_analysis
```

Key dependencies include:

- **lumicks.pylake** -- reading and analysing optical trap H5 data files (kymographs, force-distance curves, confocal scans)
- **lmfit** -- non-linear curve fitting (binding models, force-extension models)
- **scipy** -- statistical tests (two-sided t-tests)
- **scikit-image** -- image processing for confocal scan analysis
- **matplotlib / seaborn** -- visualisation and figure generation

## Getting the data

The raw data are archived on Zenodo (DOI: [10.5281/zenodo.15632352](https://doi.org/10.5281/zenodo.15632352)) as one zip file per data subfolder (24 zips, named e.g. `Figure_1_Markers.zip`). Each zip contains its `Figure_X/<subfolder>/` path, so unzip every zip inside the empty `Data/` folder of this repository:

```bash
cd Data
for f in /path/to/downloads/*.zip; do unzip "$f"; done
```

You only need the zips for the figures you want to reproduce. `Data/README.md` lists every zip, its size and the notebooks that use it.

## Data and Output Structure

Experimental data and figure outputs are **not** included in this repository (both folders are git-ignored). Place the `Data/` folder in the repository root, next to `scripts/`; `Output/` is created there automatically when the notebooks run. Both trees mirror the figure numbering:

```
<repository root>/
├── scripts/                            # the notebooks in this repository
├── Data/
│   ├── Figure_1/
│   │   ├── Markers/                    # H5 optical-trap marker files, kymograph tracks
│   │   ├── Fluorescence_polarisation/  # FP plate-reader CSVs
│   │   └── Binder_counting/            # H5 files, manual track JSONs and binder counts (Fig1_Kymotrack_refinement_from_manual)
│   ├── Figure_2/
│   │   ├── FE_curves_and_kymos/        # H5 files for gap-binding kymographs & FD curves
│   │   └── Gap_binding_analysis/       # hSMC5/6 gap-binding: H5 markers, bead locations,
│   │                                   #   gap classifications, refined tracks, FD fits
│   ├── Figure_3/
│   │   └── hSMC56_flap_assay/          # hSMC5/6 flap-assay H5 scans, experiment-info CSVs
│   ├── Figure_4/
│   │   ├── Gap_compaction_markers/     # Compaction marker H5 files
│   │   └── Gap_compaction_quant/       # Compaction CSVs and FD-fit intermediates
│   ├── Figure_5/
│   │   ├── Hinge_mutant_kymographs/    # HCR-mutant kymograph H5 files
│   │   ├── Hinge_mutant_gap_compaction_quant/  # HCR-mutant compaction CSVs
│   │   └── hSMC56_HCR_flap_assay/      # HCR-mutant flap-assay H5 scans
│   ├── Figure_6/
│   │   ├── ATPase_assay/               # ATPase plate-reader CSVs + well descriptions
│   │   └── Fluorescence_polarisation/  # FP plate-reader CSVs
│   ├── Supp_Figure_1/
│   │   └── Mass_photometry/            # Mass photometry event CSVs
│   ├── Supp_Figure_2/
│   │   └── Fluorescence_polarisation/  # FP CSVs at different salt concentrations
│   ├── Supp_Figure_3/
│   │   ├── FE_curves_and_kymos/        # scSmc5/6 kymograph & FD-curve H5 files
│   │   └── Gap_binding_analysis_scSmc56/  # scSmc5/6 gap-binding analysis products
│   ├── Supp_Figure_4/
│   │   ├── RPA_markers/                # RPA / hSMC5/6 colocalization H5 files
│   │   ├── RPA_markers_new/            # hSMC5/6 binding to gap DNA after RPA preloading
│   │   └── hSMC56_flap_assay_RPA_preload/  # Flap-assay H5 scans, RPA preloaded then moved into hSMC5/6
│   ├── Supp_Figure_5/
│   │   └── scSmc56_flap_assay/         # scSmc5/6 flap-assay H5 scans
│   ├── Supp_Figure_6/
│   │   └── RPA_markers/                # RPA marker H5 files (FE curves & scans)
│   └── Supp_Figure_8/
│       ├── Mass_photometry/            # Hinge-mutant mass photometry CSVs
│       └── Hinge_FP/                   # Hinge fluorescence polarisation CSV
└── Output/
    └── <mirrors Data/ structure>       # SVG/PNG figures, intermediate CSVs
```

Each notebook defines `master_data_folder`, `figure_folder` (input), and `output_folder` (output) at the top. Output directories are created automatically if they do not exist.

By default `master_data_folder` is a relative path (`'../../'`, or `'../../../'` for notebooks one folder deeper) that resolves to the repository root, so no editing is needed with the layout above. The path is relative to the notebook's own folder, which is the working directory JupyterLab and VS Code use by default. If your `Data/` folder lives elsewhere, edit `master_data_folder` in the notebook.

Two Figure 2 notebooks (`plot_gap_binding_localisation_5pN`, `plot_gap_binding_localisation_diff_forces`) read CSVs that `Add_exp_info_to_kymo_tracks_and_count_binders.ipynb` writes to `Output/`, so run that notebook first when starting from an empty `Output/` folder.

### Figure fonts

Every notebook that saves figures sets `svg.fonttype: none` and Arial in its import cell, so SVG text is exported as editable text (e.g. for Adobe Illustrator) rather than outlines. This needs Arial to be installed. It ships with macOS and Windows; on Linux, install it (e.g. the Microsoft core fonts), otherwise matplotlib warns and falls back to DejaVu Sans.

### Source data

Every notebook that draws a graph panel used in the paper also writes the numbers behind that panel to `Output/Source_Data/panels/`, one CSV per panel, from the same cell that makes the plot. `scripts/Source_data/Build_source_data_file.ipynb` assembles these tables into `Output/Source_Data/Source Data.xlsx`: one sheet per panel, plus empty sheets for the uncropped gel images, which are pasted in by hand. `scripts/Source_data/Plot_from_source_data.ipynb` then redraws every graph from that file alone, as a check. These two notebooks need `openpyxl`, which is in the environment files.

## Scripts

All notebooks are in the `scripts/` directory, organised by figure. Run them with `jupyter lab` or `jupyter notebook`.

### Figure 1 -- SMC5/6 marker characterisation and DNA binding

| Notebook | Description |
|----------|-------------|
| `Fig1_FP_analysis.ipynb` | Fluorescence polarization binding curves (Kd fitting) for scSmc5/6 and hSMC5/6 hexamers |
| `Fig1_FE_curves.ipynb` | Force-extension curve of an ssDNA-gap substrate |
| `Fig1_kymos.ipynb` | Kymograph visualisation of SMC5/6 hexamer binding |
| `Fig1_Kymotrack_refinement_from_manual.ipynb` | Refines manually traced kymograph tracks (Pylake) and counts scSmc5/6 and hSMC5/6 binding events in the first 15 s of each kymograph on λ-DNA at ~5 pN (normal salt; kymographs with mean force outside 0–10 pN excluded). Gives the binding counts and forces quoted in the Figure 1 text |

### Figure 2 -- Gap binding quantification (hSMC5/6)

| Notebook | Description |
|----------|-------------|
| `Fig2_kymos_and_FDcurves.ipynb` | Gap vs dsDNA force-distance curves; SYTOX and hSMC5/6 gap-binding kymographs |
| `Gap_binding_quantification_hSMC56/` | Pipeline: bead detection, gap detection, FD-curve fitting, manual track refinement, binder counting, and binding-localisation plots (at 5 pN and across forces) |

### Figure 3 -- ssDNA flap-junction compaction (hSMC5/6)

| Notebook | Description |
|----------|-------------|
| `Fig3_flap_detector.ipynb` | Automated detection and quantification of ssDNA flap length over time (RPA vs hSMC5/6). Shared detector: also generates the flap-length plots for Figure 5 and Supplementary Figure 5 |
| `Fig3_flap_assay_images_hSMC56.ipynb` | Confocal images of hSMC5/6-bound ssDNA flaps |

### Figure 4 -- DNA compaction of ssDNA gaps (WT / QL / EQ)

| Notebook | Description |
|----------|-------------|
| `Fig4_compaction_quant.ipynb` | Statistical comparison of compaction by ATP-binding mutants (WT vs QL vs EQ). Also generates Supplementary Figure 6A (compaction after incubation at 5 µm vs 7.5 µm bead-to-bead distance), since it uses the same compaction table |
| `Fig4_compaction_FE_curves.ipynb` | Force-extension curves showing DNA compaction (pre- vs post-incubation) |
| `Fig4_compaction_kymos_and_scans.ipynb` | SYTOX kymographs and confocal scans of compaction |
| `Fit_gap_FD_curves_compaction.ipynb` | Fits force-distance curves to extract compaction. Optional: `Fig4_compaction_quant` reads the compiled `CompactionMegaDF.csv` supplied in `Data/Figure_4/Gap_compaction_quant/` |

### Figure 5 -- Hinge (HCR) mutant

| Notebook | Description |
|----------|-------------|
| `Fig5_compaction_quant.ipynb` | Compaction quantification, hSMC5/6 WT vs hinge (HCR) mutant |
| `Fig5_kymos.ipynb` | SYTOX and hSMC5/6 HCR-mutant kymographs |
| `Fig5_flap_assay_images_hingeMut.ipynb` | Confocal images of hSMC5/6 HCR-mutant flap assays |

### Figure 6 -- DNA binding and ATPase activity

| Notebook | Description |
|----------|-------------|
| `Fig6_FP_analysis.ipynb` | Fluorescence polarization binding curves for hSMC5/6 (ssDNA, polyT, dsDNA, hairpin) |
| `Fig6_ATPase.ipynb` | ATPase activity across DNA substrates (EnzChek assay) |

### Supplementary Figure 1 -- Mass photometry

| Notebook | Description |
|----------|-------------|
| `SuppFig1_mass_photometry.ipynb` | Gaussian fitting of mass photometry distributions for hSMC5/6 and scSmc5/6 |

### Supplementary Figure 2 -- FP analysis at different salt concentrations

| Notebook | Description |
|----------|-------------|
| `SuppFig2_FP_analysis_diff_salt.ipynb` | Fluorescence polarization binding curves at varying salt concentrations |

### Supplementary Figure 3 -- scSmc5/6 gap binding

| Notebook | Description |
|----------|-------------|
| `SuppFig3_scSmc56_kymos.ipynb` | SYTOX and scSmc5/6 gap-binding kymographs |
| `Gap_binding_quantification_scSmc56/` | scSmc5/6 gap-binding pipeline: bead detection, gap detection, FD-curve fitting, gap-location correction, and binding-localisation plots |

### Supplementary Figure 4 -- RPA / hSMC5/6 colocalization

| Notebook | Description |
|----------|-------------|
| `SuppFig4_kymos.ipynb` | Kymographs of RPA and hSMC5/6 co-binding on gapped DNA (panels A, B) |
| `SuppFig4_flap_assay_images_RPA_preloaded.ipynb` | Confocal images of RPA-coated flaps before and after moving into hSMC5/6 (panel C) |
| `SuppFig4_RPA_retention_simple.ipynb` | Summed RPA intensity on the same flap before and after hSMC5/6 (panel D) |
| `SuppFig4_new_preloading_RPA.ipynb` | Kymographs and binding counts of hSMC5/6 on gap DNA preloaded with RPA (supporting analysis, no figure panel) |

### Supplementary Figure 5 -- scSmc5/6 flap assay

| Notebook | Description |
|----------|-------------|
| `SuppFig5_flap_assay_images_scSmc56.ipynb` | Confocal images (and time-lapse zooms) of scSmc5/6 flap assays |

### Supplementary Figure 6 -- RPA marker characterisation

| Notebook | Description |
|----------|-------------|
| `SuppFig6_FE_curves.ipynb` | Force-extension curves for RPA-coated substrates (panel B) |
| `SuppFig6_scans.ipynb` | Confocal scans of RPA markers (panel C) |

Panel A (compaction after incubation at 5 µm vs 7.5 µm bead-to-bead distance) is generated by `Figure_4/Fig4_compaction_quant.ipynb`, because it uses the same compaction table as Figure 4F.

### Supplementary Figure 8 -- Hinge mutant characterisation

| Notebook | Description |
|----------|-------------|
| `SuppFig8_mass_photometry.ipynb` | Mass photometry for hinge-mutant and related protein preparations (panels A–C) |
| `SuppFig8_Hinge_FP_analysis.ipynb` | Fluorescence polarisation binding of the hSMC5/6 hinge to ssDNA and dsDNA (panel F) |

### Supplementary Videos

| Notebook | Description |
|----------|-------------|
| `Supp_Videos.ipynb` | Frames and GIFs of flap-assay time-lapses for scSmc5/6, hSMC5/6 and the hSMC5/6 HCR mutant (reads data from the Figure 3, Figure 5 and Supplementary Figure 5 folders) |

### Source data

Run these after the figure notebooks.

| Notebook | Description |
|----------|-------------|
| `Build_source_data_file.ipynb` | Assembles the per-panel tables written by the figure notebooks into `Source Data.xlsx`, one sheet per figure panel |
| `Plot_from_source_data.ipynb` | Redraws every graph from `Source Data.xlsx` alone, one cell per panel, to check the file |

### Utilities

| Notebook | Description |
|----------|-------------|
| `Reduce_marker_h5_filesize.ipynb` | Strips high-frequency force data from H5 files to reduce size |
