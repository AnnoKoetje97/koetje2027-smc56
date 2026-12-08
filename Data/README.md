# Data

This folder is intentionally empty. The raw data (≈60 GB) are archived on Zenodo:
**DOI: [10.5281/zenodo.15632352](https://doi.org/10.5281/zenodo.15632352)**

The data are split into one zip file per data subfolder, so you only need to download the zips for the figures you want to reproduce. Each zip contains its `Figure_X/<subfolder>/` path, so unzip every zip **inside this `Data/` folder**:

```bash
# macOS / Linux, from the repository root
cd Data
for f in /path/to/downloads/*.zip; do unzip "$f"; done
```

On Windows, right-click each zip, choose "Extract All…" and select this `Data` folder as the destination.

After unzipping, the layout should be `Data/Figure_1/Markers/…`, `Data/Figure_2/Gap_binding_analysis/…`, and so on. The notebooks find the data through the relative `master_data_folder` path set at the top of each notebook, so nothing needs editing as long as `Data/` sits next to `scripts/`.

## Zip files

| Zip file | Unzips to | Size | Used by (notebooks in `scripts/`) |
|---|---|---|---|
| `Figure_1_Binder_counting.zip` | `Data/Figure_1/Binder_counting/` | 12.5 GB | `Figure_1/Fig1_Kymotrack_refinement_from_manual` |
| `Figure_1_Fluorescence_polarisation.zip` | `Data/Figure_1/Fluorescence_polarisation/` | <1 MB | `Figure_1/Fig1_FP_analysis` |
| `Figure_1_Markers.zip` | `Data/Figure_1/Markers/` | 1.6 GB | `Figure_1/Fig1_FE_curves`, `Figure_1/Fig1_kymos` |
| `Figure_2_FE_curves_and_kymos.zip` | `Data/Figure_2/FE_curves_and_kymos/` | 0.4 GB | `Figure_2/Fig2_kymos_and_FDcurves` |
| `Figure_2_Gap_binding_analysis.zip` | `Data/Figure_2/Gap_binding_analysis/` | 8.8 GB | all notebooks in `Figure_2/Gap_binding_quantification_hSMC56/` |
| `Figure_3_hSMC56_flap_assay.zip` | `Data/Figure_3/hSMC56_flap_assay/` | 1.2 GB | `Figure_3/Fig3_flap_assay_images_hSMC56`, `Figure_3/Fig3_flap_detector`, `Supp_Videos/Supp_Videos` |
| `Figure_4_Gap_compaction_markers.zip` | `Data/Figure_4/Gap_compaction_markers/` | 0.9 GB | `Figure_4/Fig4_compaction_FE_curves`, `Figure_4/Fig4_compaction_kymos_and_scans` |
| `Figure_4_Gap_compaction_quant.zip` | `Data/Figure_4/Gap_compaction_quant/` | 19.8 GB | `Figure_4/Fig4_compaction_quant`, `Figure_4/Fit_gap_FD_curves_compaction` |
| `Figure_5_Hinge_mutant_gap_compaction_quant.zip` | `Data/Figure_5/Hinge_mutant_gap_compaction_quant/` | 4.5 GB | `Figure_5/Fig5_compaction_quant` |
| `Figure_5_Hinge_mutant_kymographs.zip` | `Data/Figure_5/Hinge_mutant_kymographs/` | 0.1 GB | `Figure_5/Fig5_kymos` |
| `Figure_5_hSMC56_HCR_flap_assay.zip` | `Data/Figure_5/hSMC56_HCR_flap_assay/` | 2.1 GB | `Figure_5/Fig5_flap_assay_images_hingeMut`, `Figure_3/Fig3_flap_detector`, `Supp_Videos/Supp_Videos` |
| `Figure_6_ATPase_assay.zip` | `Data/Figure_6/ATPase_assay/` | <1 MB | `Figure_6/Fig6_ATPase` |
| `Figure_6_Fluorescence_polarisation.zip` | `Data/Figure_6/Fluorescence_polarisation/` | <1 MB | `Figure_6/Fig6_FP_analysis` |
| `Supp_Figure_1_Mass_photometry.zip` | `Data/Supp_Figure_1/Mass_photometry/` | <1 MB | `Supp_Figure_1/SuppFig1_mass_photometry` |
| `Supp_Figure_2_Fluorescence_polarisation.zip` | `Data/Supp_Figure_2/Fluorescence_polarisation/` | <1 MB | `Supp_Figure_2/SuppFig2_FP_analysis_diff_salt` |
| `Supp_Figure_3_FE_curves_and_kymos.zip` | `Data/Supp_Figure_3/FE_curves_and_kymos/` | 0.2 GB | `Supp_Figure_3/SuppFig3_scSmc56_kymos_and_scans` |
| `Supp_Figure_3_Gap_binding_analysis_scSmc56.zip` | `Data/Supp_Figure_3/Gap_binding_analysis_scSmc56/` | 2.0 GB | all notebooks in `Supp_Figure_3/Gap_binding_quantification_scSmc56/` |
| `Supp_Figure_4_RPA_markers.zip` | `Data/Supp_Figure_4/RPA_markers/` | 0.4 GB | `Supp_Figure_4/SuppFig4_kymos` |
| `Supp_Figure_4_RPA_markers_new.zip` | `Data/Supp_Figure_4/RPA_markers_new/` | 0.8 GB | `Supp_Figure_4/SuppFig4_new_preloading_RPA` |
| `Supp_Figure_4_hSMC56_flap_assay_RPA_preload.zip` | `Data/Supp_Figure_4/hSMC56_flap_assay_RPA_preload/` | 1.0 GB | `Supp_Figure_4/SuppFig4_flap_assay_images_RPA_preloaded`, `Supp_Figure_4/SuppFig4_RPA_retention_simple` |
| `Supp_Figure_5_scSmc56_flap_assay.zip` | `Data/Supp_Figure_5/scSmc56_flap_assay/` | 3.5 GB | `Supp_Figure_5/SuppFig5_flap_assay_images_scSmc56`, `Figure_3/Fig3_flap_detector`, `Supp_Videos/Supp_Videos` |
| `Supp_Figure_6_RPA_markers.zip` | `Data/Supp_Figure_6/RPA_markers/` | 0.5 GB | `Supp_Figure_6/SuppFig6_FE_curves`, `Supp_Figure_6/SuppFig6_scans` |
| `Supp_Figure_8_Hinge_FP.zip` | `Data/Supp_Figure_8/Hinge_FP/` | <1 MB | `Supp_Figure_8/SuppFig8_Hinge_FP_analysis` |
| `Supp_Figure_8_Mass_photometry.zip` | `Data/Supp_Figure_8/Mass_photometry/` | 2 MB | `Supp_Figure_8/SuppFig8_mass_photometry` |

Sizes are uncompressed. Some notebooks read data from another figure's folder (e.g. `Fig3_flap_detector` analyses the hSMC5/6, HCR-mutant and scSmc5/6 flap assays together), so download every zip listed for a notebook. Supplementary Figure 6A is drawn by `Figure_4/Fig4_compaction_quant` and needs `Figure_4_Gap_compaction_quant.zip`.

Outputs (figures, intermediate CSVs and the Source Data file) are written to an `Output/` folder next to `Data/`, which is created automatically.
