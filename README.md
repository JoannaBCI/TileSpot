<div align="center">

<img width="2048" height="512" alt="banner" src="https://github.com/user-attachments/assets/1416afd5-8b89-487c-9429-04408c11793b" />


</div>

TileSpot is a plugin for ImageJ/Fiji currently in active development that automates Proximity Ligation Assay (PLA) dot and nuclear signal quantification from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with a context-aware PLA dot detector across paired DAPI (`ch00`) and PLA (`ch01`) images, measures `Dots_Per_Nucleus` ratios per image, and compiles condition-level statistics into GraphPad Prism-ready Excel workbooks.

<br />

<img width="2640" height="352" alt="planned-features" src="https://github.com/user-attachments/assets/10149da1-ea47-4270-bde8-b063e3a1282e" />


* Finds every LAS X TIFF in `A` / `B` well folders, copies it into a `Raw` folder, and renames it to the `A1R1` format
* Parses conditions and replicates from folder paths or filenames (`WT`, `KO`, `KO2`, `HEK`, `R` / `Position` tags)
* Segments DAPI nuclei (`Default` threshold + `Fill Holes` + `Watershed`) with each nucleus numbered at its center
* Detects PLA dots by judging each dot against its own cell neighbourhood, using a native pixel grid and a 3 um hue grid
* Exports ImageJ ROI sets (`.zip`), labeled nuclear overlays, and PLA dot overlays for visual QC
* Saves background specks to a `Background_QC` folder as a per-image noise gauge
* Compiles replicate and condition statistics into GraphPad Prism-ready Excel workbooks (`SUMMARY_STATS.xlsx`)

<br />

<img width="2640" height="352" alt="roadmap" src="https://github.com/user-attachments/assets/f8ec7a25-06ef-4ea6-83c5-5f1324295631" />


* [x] Classical DAPI and PLA puncta macro pipeline (`Lopez-Cano et al., 2019` protocol)
* [x] LAS X file discovery, `A1R1` renaming, and condition/replicate parser with formula-based Excel summary
* [x] Context-aware two-grid PLA dot detector with accuracy, training, and batch tools
* [ ] **In Progress:** Validating dot counts against an expert hand-labeled answer key (counts are not validated yet)
* [ ] **Upcoming:** Training a machine-learning dot model on labeled data, benchmarked against Spotiflow, across 100+ TileScan datasets
* [ ] **Upcoming:** Packaging as a standalone `TileSpot_.jar` release with full manual in [Releases](../../releases)

<br />

<img width="2640" height="352" alt="acknowledgements" src="https://github.com/user-attachments/assets/7e092b81-7eaf-4d17-b391-e18f40886833" />


This plugin is being developed by Joanna Jebasingh (NIH Postbac and programmer) in the Sergey M. Bezrukov Lab at NICHD, NIH, automating and extending the PLA image analysis protocol by Lopez-Cano, Fernández-Dueñas, and Ciruela (2019):

> Lopez-Cano, M., Fernández-Dueñas, V., & Ciruela, F. Proximity Ligation Assay Image Analysis Protocol: Addressing Receptor–Receptor Interactions. *Methods in Molecular Biology* 2040, Chapter 3 (2019).

**Why machine learning for TileSpot?** PLA dots are counted per nucleus, so missed dots or merged nuclei can skew the results. Spotiflow, a deep learning spot detector for fluorescence microscopy, is the benchmark TileSpot's dot model will be compared against.

> Dominguez Mantes, A., Herrera, A., Khven, I., Schlaeppi, A., Kyriacou, E., Tsissios, G., Skoufa, E., Santangeli, L., Buglakova, E., Durmus, E. B., ... La Manno, G., & Weigert, M. (2025). Spotiflow: accurate and efficient spot detection for fluorescence microscopy with deep stereographic flow regression. *Nature Methods*, 22, 1495-1504. https://doi.org/10.1038/s41592-025-02662-x

In a fluorescence imaging benchmark, deep learning segmented nuclei more accurately than classical methods and was better at separating touching nuclei.

> Caicedo, J. C., Roth, J., Goodman, A., Becker, T., Karhohs, K. W., Broisin, M., Molnar, C., McQuin, C., Singh, S., Theis, F. J., & Carpenter, A. E. (2019). Evaluation of deep learning strategies for nucleus segmentation in fluorescence images. *Cytometry Part A*, 95(9), 952-965. https://doi.org/10.1002/cyto.a.23863
