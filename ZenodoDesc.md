<h2>Downloading files:</h2>
<ol>
<li>Get the scripts: download Scripts.zip from this record and unzip it, or clone the GitHub repository (<a href="https://github.com/AnnoKoetje97/koetje2027-smc56.git">github.com/AnnoKoetje97/koetje2027-smc56</a>). This gives a folder containing scripts/, an empty Data/ folder and the environment files.</li>
<li>Download the data zips you need. The data are split into one zip per data subfolder, named after the figure and subfolder (e.g. Figure_1_Markers.zip). Each zip contains the path Figure_X/&lt;subfolder&gt;/, so unzip every zip <em>inside</em> the Data/ folder, e.g. on Mac/Linux: <code>cd Data; for f in /path/to/downloads/*.zip; do unzip "$f"; done</code>. On Windows, use "Extract All" and choose the Data folder as the destination. To reproduce a single figure you only need the zips for that figure (see Data/README.md for the list).</li>
<li>Use the environment.yml file specific to your operating system (note: environment_mac.yml is for Macs with Apple Silicon)</li>
</ol>
<h2>Setting up the python environment:</h2>
<h2>For Mac or Windows:</h2>
<h3>Using Anaconda</h3>
<ol>
<li>Install <a href="https://www.anaconda.com/download/success">Anaconda</a></li>
<li>Start Anaconda Navigator</li>
<li>Inside Anaconda Navigator, click the "Environments" button on the left, then "Import" at the bottom of the list of existing environments.&nbsp;</li>
<li>In the "Import new environment" window that opens, enter the environment name as "smc56_ssdna_analysis" and select the environment.yml file you previously downloaded.</li>
<li>Now click the play button next to "smc56_ssdna_analysis" in the environment list and select "Open with Jupyter Notebook".</li>
</ol>
<h2>For Mac:</h2>
<h3>Using Miniconda</h3>
<ol>
<li>Install <a href="https://www.anaconda.com/download/success" rel="noopener">Miniconda</a></li>
<li>Open terminal and navigate to the folder containg the environment_mac.yml file.</li>
<li>Run the following command:&nbsp;
<pre><code>conda env create -f environment_mac.yml</code></pre>
</li>
<li>Activate the environment with:
<pre><code>conda activate smc56_ssdna_analysis</code></pre>
</li>
<li>Launch Jupyter Lab:
<pre><code>jupyter lab</code></pre>
</li>
</ol>
<h2>Running the scripts</h2>
<p>Now that the environment has been installed you will only need to activate the environment and launch jupyter lab each time you wish to run the scripts. (Note other IDEs such as VScode can also be used to run the scripts and handle the environments).&nbsp;Once jupyter lab has been launched, navigate to the folder containing the scripts downloaded from this repository.&nbsp;</p>
<p>The raw data has been split into which figure the data was used for, so for example, all data needed to produce the plots and images in Figure 1 are found within the Figure_1 subfolder of the data folder. The same applies to the supplementary figures (e.g. Supp_Figure_3).&nbsp;</p>
<p>If you unzipped Data.zip and Scripts.zip into the same folder (step 1 above), you do not need to change anything. Each script locates the data through the "master_data_folder" parameter near the top of the script, which by default points to the folder that contains the Data and Scripts folders:</p>
<pre><code># ---- Folder holding Data/ and Output/ (default: the folder that contains scripts/). EDIT THIS PATH if yours is elsewhere ----
master_data_folder = '../../'</code></pre>
<p>This default is relative to the folder the script itself is in, so run each script from its own folder (this is what jupyter lab and VScode do by default).</p>
<p>Only if your Data folder is saved somewhere else do you need to change "master_data_folder" to the path of the folder that contains the Data folder.</p>
<h3>For Mac</h3>
<p>For example; if the 'Data' folder is saved in '/Users/User/Projects', modify the code to:</p>
<pre><code>master_data_folder = '/Users/User/Projects'</code></pre>
<h3>For Windows</h3>
<p>You need to also put an 'r' in front of the quotation marks, e.g if the 'Data" folder is saved in. 'C:\Users\User\Projects', the code should be:</p>
<pre><code>master_data_folder = r'C:\Users\User\Projects'</code></pre>
<p>Now you can run all cells within the script and the outputs will be saved in the output folder.&nbsp;</p>
<h2>Folder structure</h2>
<p>Both the Scripts and Data folders are organised by figure. Each script writes its outputs to a matching subfolder of an "Output" folder that is created automatically.</p>
<h3>Scripts</h3>
<pre><code>Scripts/
├── Figure_1/                                   # Marker characterisation & DNA binding
│   ├── Fig1_FP_analysis.ipynb                  # FP binding curves (scSmc5/6 + hSMC5/6 hexamer)
│   ├── Fig1_FE_curves.ipynb                    # Force-extension curve
│   ├── Fig1_kymos.ipynb                        # Hexamer binding kymographs
│   └── Fig1_Kymotrack_refinement_from_manual.ipynb  # Binding events in the first 15 s (scSmc5/6 vs hSMC5/6)
├── Figure_2/                                   # Gap binding, human hSMC5/6
│   ├── Fig2_kymos_and_FDcurves.ipynb
│   └── Gap_binding_quantification_hSMC56/      # run in order (see Special cases)
│       ├── Bead_detection.ipynb
│       ├── Gap_detection.ipynb
│       ├── Kymotrack_refinement_from_manual.ipynb
│       ├── Classify_gap_binding_locations.ipynb
│       ├── Add_exp_info_to_kymo_tracks_and_count_binders.ipynb
│       ├── plot_gap_binding_localisation_5pN.ipynb
│       ├── plot_gap_binding_localisation_diff_forces.ipynb
│       ├── Fit_gap_FD_curves.ipynb
│       └── Save_kymos_as_tiffs.ipynb
├── Figure_3/                                   # ssDNA flap-junction compaction (hSMC5/6)
│   ├── Fig3_flap_detector.ipynb
│   └── Fig3_flap_assay_images_hSMC56.ipynb
├── Figure_4/                                   # DNA compaction of ssDNA gaps (WT/QL/EQ)
│   ├── Fig4_compaction_quant.ipynb
│   ├── Fig4_compaction_FE_curves.ipynb
│   ├── Fig4_compaction_kymos_and_scans.ipynb
│   └── Fit_gap_FD_curves_compaction.ipynb
├── Figure_5/                                   # Hinge (HCR) mutant
│   ├── Fig5_compaction_quant.ipynb
│   ├── Fig5_kymos.ipynb
│   └── Fig5_flap_assay_images_hingeMut.ipynb
├── Figure_6/                                   # DNA binding & ATPase activity
│   ├── Fig6_FP_analysis.ipynb
│   └── Fig6_ATPase.ipynb
├── Supp_Figure_1/
│   └── SuppFig1_mass_photometry.ipynb
├── Supp_Figure_2/
│   └── SuppFig2_FP_analysis_diff_salt.ipynb    # FP at different salt concentrations
├── Supp_Figure_3/                              # Gap binding, yeast scSmc5/6
│   ├── SuppFig3_scSmc56_kymos_and_scans.ipynb  # standalone
│   └── Gap_binding_quantification_scSmc56/     # run in order (see Special cases)
│       ├── Bead_detection.ipynb
│       ├── Gap_detection.ipynb
│       ├── Correct_gap_locations.ipynb
│       ├── plot_gap_binding_localisation_5pN.ipynb
│       └── Fit_gap_FD_curves.ipynb
├── Supp_Figure_4/                              # RPA / hSMC5/6 colocalization
│   ├── SuppFig4_kymos.ipynb                    # panels A, B
│   ├── SuppFig4_flap_assay_images_RPA_preloaded.ipynb  # panel C
│   ├── SuppFig4_RPA_retention_simple.ipynb     # panel D
│   └── SuppFig4_new_preloading_RPA.ipynb       # supporting analysis, no figure panel
├── Supp_Figure_5/
│   └── SuppFig5_flap_assay_images_scSmc56.ipynb
├── Supp_Figure_6/                              # RPA marker characterisation (panel A: see Figure_4/Fig4_compaction_quant.ipynb)
│   ├── SuppFig6_FE_curves.ipynb
│   └── SuppFig6_scans.ipynb
├── Supp_Figure_8/                              # Hinge mutant characterisation
│   ├── SuppFig8_mass_photometry.ipynb          # panels A-C
│   └── SuppFig8_Hinge_FP_analysis.ipynb        # panel F
├── Supp_Videos/
│   └── Supp_Videos.ipynb                       # flap-assay time-lapse frames and GIFs
├── Source_data/                                # run after all figure scripts
│   ├── Build_source_data_file.ipynb            # assembles Source Data.xlsx
│   └── Plot_from_source_data.ipynb             # redraws every graph from Source Data.xlsx
└── utilities/
    └── Reduce_marker_h5_filesize.ipynb         # shrinks H5 files (helper)
</code></pre>
<h3>Data</h3>
<pre><code>Data/
├── Figure_1/
│   ├── Markers/                            # H5 optical-trap marker files, kymograph tracks
│   ├── Fluorescence_polarisation/          # FP plate-reader CSVs
│   └── Binder_counting/                    # H5 files, manual track JSONs and binder counts (Fig1_Kymotrack_refinement_from_manual)
├── Figure_2/
│   ├── FE_curves_and_kymos/                # H5 files for gap-binding kymographs & FD curves
│   └── Gap_binding_analysis/               # hSMC5/6 gap-binding: H5 markers + analysis products
├── Figure_3/
│   └── hSMC56_flap_assay/                  # hSMC5/6 flap-assay H5 scans, experiment-info CSVs
├── Figure_4/
│   ├── Gap_compaction_markers/             # Compaction marker H5 files
│   └── Gap_compaction_quant/               # Compaction CSVs and FD-fit intermediates
├── Figure_5/
│   ├── Hinge_mutant_kymographs/            # HCR-mutant kymograph H5 files
│   ├── Hinge_mutant_gap_compaction_quant/  # HCR-mutant compaction CSVs
│   └── hSMC56_HCR_flap_assay/              # HCR-mutant flap-assay H5 scans
├── Figure_6/
│   ├── ATPase_assay/                       # ATPase plate-reader CSVs + well descriptions
│   └── Fluorescence_polarisation/          # FP plate-reader CSVs
├── Supp_Figure_1/
│   └── Mass_photometry/                    # Mass photometry event CSVs
├── Supp_Figure_2/
│   └── Fluorescence_polarisation/          # FP CSVs at different salt concentrations
├── Supp_Figure_3/
│   ├── FE_curves_and_kymos/                # scSmc5/6 kymograph & FD-curve H5 files
│   └── Gap_binding_analysis_scSmc56/       # scSmc5/6 gap-binding analysis products
├── Supp_Figure_4/
│   ├── RPA_markers/                        # RPA / hSMC5/6 colocalization H5 files
│   ├── RPA_markers_new/                    # hSMC5/6 binding to gap DNA after RPA preloading
│   └── hSMC56_flap_assay_RPA_preload/      # Flap-assay H5 scans, RPA preloaded then moved into hSMC5/6
├── Supp_Figure_5/
│   └── scSmc56_flap_assay/                 # scSmc5/6 flap-assay H5 scans
├── Supp_Figure_6/
│   └── RPA_markers/                        # RPA marker H5 files (FE curves & scans)
└── Supp_Figure_8/
    ├── Mass_photometry/                    # Hinge-mutant mass photometry CSVs
    └── Hinge_FP/                           # Hinge fluorescence polarisation CSV
</code></pre>
<h2>Special cases</h2>
<h3>Figure 2 (human hSMC5/6 gap binding)</h3>
<p>For Figure_2 the scripts in the "Gap_binding_quantification_hSMC56" subfolder have to be run in the correct order to work, as some of the scripts create files necessary for the other scripts. They should be run in the following order, with each script being started only after the previous one has finished running.</p>
<ol>
<li>Bead_detection.ipynb &amp; Gap_detection.ipynb&nbsp;</li>
<li>Kymotrack_refinement_from_manual.ipynb</li>
<li>Classify_gap_binding_locations.ipynb</li>
<li>Add_exp_info_to_kymo_tracks_and_count_binders.ipynb</li>
<li>plot_gap_binding_localisation_5pN.ipynb &amp; plot_gap_binding_localisation_diff_forces.ipynb</li>
<li>Fit_gap_FD_curves.ipynb &amp;&nbsp;Save_kymos_as_tiffs.ipynb are optional as their outputs are included in the 'Data' folder</li>
</ol>
<h3>Supplementary Figure 3 (yeast scSmc5/6 gap binding)</h3>
<p>For Supp_Figure_3 the scripts in the "Gap_binding_quantification_scSmc56" subfolder must likewise be run in order, each started only after the previous one has finished:</p>
<ol>
<li>Bead_detection.ipynb &amp; Gap_detection.ipynb&nbsp;</li>
<li>Correct_gap_locations.ipynb</li>
<li>plot_gap_binding_localisation_5pN.ipynb</li>
<li>Fit_gap_FD_curves.ipynb is optional as its output is included in the 'Data' folder</li>
</ol>
<p>The SuppFig3_scSmc56_kymos_and_scans.ipynb script is standalone and can be run independently.</p>
<h3>Plots made by another figure's script</h3>
<ul>
<li>Supplementary Figure 6A (compaction at 5 &micro;m vs 7.5 &micro;m incubation distance) is made by Figure_4/Fig4_compaction_quant.ipynb, as it uses the same compaction data as Figure 4F.</li>
<li>The flap-length plots in Figure 5F and Supplementary Figure 5B are made by Figure_3/Fig3_flap_detector.ipynb, which analyses the hSMC5/6, hSMC5/6 HCR mutant and scSmc5/6 flap assays together.</li>
</ul>
<h3>Manual input</h3>
<p>The 'Fit_gap_FD_curves.ipynb' scripts (in '/Figure_2/Gap_binding_quantification_hSMC56/' and '/Supp_Figure_3/Gap_binding_quantification_scSmc56/') and the '/Figure_4/Fit_gap_FD_curves_compaction.ipynb' script will prompt you to enter the id number of the FD curves to fit for each marker. The number should be typed in before hitting enter each time.</p>
<h2>Slow scripts</h2>
<p>Some of the scripts can take a while to run, especially on older computers. The slowest ones are listed below, the run times in brackets were from a 2023 MacBook Pro (Apple M3 Pro, 36GB RAM) and a 2020 MacBook Pro (1.4 GHz Quad-Core Intel Core i5, 16 GB RAM) respectively. Unless noted, these live in the gap-binding subfolders of Figure_2 (hSMC5/6) and Supp_Figure_3 (scSmc5/6).</p>
<ul>
<li>Kymotrack_refinement_from_manual.ipynb &mdash; Figure_2/Gap_binding_quantification_hSMC56 (24 mins | 77 mins)</li>
<li>Bead_detection.ipynb (4 mins | 11 mins)</li>
<li>Gap_detection.ipynb (3 mins | 8 mins)</li>
<li>Classify_gap_binding_locations.ipynb &mdash; Figure_2/Gap_binding_quantification_hSMC56 (2 mins | 5 mins)</li>
<li>Save_kymos_as_tiffs.ipynb &mdash; Figure_2/Gap_binding_quantification_hSMC56 (1 min | 3 mins)</li>
<li>Fit_gap_FD_curves.ipynb</li>
<li>Fit_gap_FD_curves_compaction.ipynb &mdash; Figure_4</li>
</ul>
