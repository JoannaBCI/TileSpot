<div align="center">

<img src="assets/banner.jpg" alt="TileSpot - Under Development" width="100%" />

</div>

TileSpot is a plugin for ImageJ/Fiji currently in active development that automates Proximity Ligation Assay (PLA) puncta and nuclear signal quantification from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with machine-learning nuclear segmentation across paired DAPI (`ch00`) and PLA (`ch01`) images, measures per-nucleus puncta counts and `Dots_Per_Nucleus` ratios across 100+ TileScan datasets, and compiles condition-level statistics into GraphPad Prism-ready Excel workbooks.

<br />

<img src="assets/planned-features.jpg" alt="Planned Features" width="100%" />

* Recursively scans folders for paired DAPI (`ch00`) and PLA (`ch01`) TileScan images
* Exports ImageJ ROI sets (`.zip`) and flattened labeled nuclear overlays for visual QC
* Builds background-subtracted Max and Sum Z-projections for segmentation and puncta detection
* Parses conditions and replicates automatically from folder paths or filenames
* Measures per-nucleus PLA puncta counts (`Find Maxima` or `Analyze Particles`) into a master CSV
* Uses machine-learning nuclear segmentation trained and validated on 100+ TileScan datasets
* Compiles replicate and condition statistics into GraphPad Prism-ready Excel workbooks (`SUMMARY_STATS.xlsx`)

<br />

<img src="assets/roadmap.jpg" alt="Current Status & Roadmap" width="100%" />

* [x] Classical DAPI (`Otsu` + `Watershed`) and PLA puncta macro pipeline (`Lopez-Cano et al., 2019` protocol)
* [x] Automated condition/replicate parser (`WT`, `KO`, `HEK`, `Position` / `R` tags) and multi-experiment Excel summarizer
* [ ] **In Progress:** Integrating machine-learning nuclear segmentation and per-cell PLA puncta assignment across 100+ TileScan datasets
* [ ] **Upcoming:** Packaging as a standalone `TileSpot_.jar` release with full manual in [Releases](../../releases)

<br />

<img src="assets/acknowledgements.jpg" alt="Acknowledgements" width="100%" />

This plugin is being developed by Joanna Jebasingh (NIH Postbac and programmer) in the Sergey M. Bezrukov Lab at NICHD, NIH, automating and extending the PLA image analysis protocol by Lopez-Cano, Fernández-Dueñas, and Ciruela (2019):

> Lopez-Cano, M., Fernández-Dueñas, V., & Ciruela, F. Proximity Ligation Assay Image Analysis Protocol: Addressing Receptor–Receptor Interactions. *Methods in Molecular Biology* 2040, Chapter 3 (2019). > ## Further Reading

**Why machine learning for TileSpot?** PLA puncta are counted per nucleus, so missed or merged nuclei can skew the results. In a fluorescence imaging benchmark, deep learning segmented nuclei more accurately than classical methods and was better at separating touching nuclei.

> Caicedo, J. C., Roth, J., Goodman, A., Becker, T., Karhohs, K. W., Broisin, M., Molnar, C., McQuin, C., Singh, S., Theis, F. J., & Carpenter, A. E. (2019). Evaluation of deep learning strategies for nucleus segmentation in fluorescence images. *Cytometry Part A*, 95(9), 952-965. https://doi.org/10.1002/cyto.a.23863
