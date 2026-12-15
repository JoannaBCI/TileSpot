<div align="center">

<img src="assets/banner.jpg" alt="TileSpot" width="100%" />

<br />

<img src="assets/under-development.jpg" alt="Under Development" width="100%" />

</div>

TileSpot is a plugin for ImageJ/Fiji currently in active development that automates Proximity Ligation Assay (PLA) puncta and nuclear signal quantification from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with machine-learning nuclear segmentation across paired DAPI (`ch00`) and PLA (`ch01`) images, measures per-nucleus puncta counts and `Dots_Per_Nucleus` ratios across 100+ TileScan datasets, and compiles condition-level statistics into GraphPad Prism-ready Excel workbooks.

<br />

<img src="assets/features.jpg" alt="Features" width="100%" />

* Recursively scans folders for paired DAPI (`ch00`) and PLA (`ch01`) TileScan images
* Exports ImageJ ROI sets (`.zip`) and flattened labeled nuclear overlays for visual QC
* Builds background-subtracted Max and Sum Z-projections for segmentation and puncta detection
* Parses conditions and replicates automatically from folder paths or filenames
* Measures per-nucleus PLA puncta counts (`Find Maxima` or `Analyze Particles`) into a master CSV
* Uses machine-learning nuclear segmentation trained and validated on 100+ TileScan datasets
* Compiles replicate and condition statistics into GraphPad Prism-ready Excel workbooks (`SUMMARY_STATS.xlsx`)

<br />

<img src="assets/download.jpg" alt="Download" width="100%" />

* **Status:** Currently in active development (pre-release)
* Requires [Fiji](https://fiji.sc) or [ImageJ](https://imagej.net), Python 3 (`pandas`, `openpyxl`, and ML segmentation dependencies), and an Excel viewer for reports
* Standalone `TileSpot_.jar` release and full usage manual coming soon in the [Releases](../../releases) page

<br />

<img src="assets/acknowledgements.jpg" alt="Acknowledgements" width="100%" />

This plugin is being developed by Joanna Jebasingh (NIH Postbac and programmer) in the Sergey M. Bezrukov Lab at NICHD, NIH, automating and extending the PLA image analysis protocol by Lopez-Cano, Fernández-Dueñas, and Ciruela (2019):

> Lopez-Cano, M., Fernández-Dueñas, V., & Ciruela, F. Proximity Ligation Assay Image Analysis Protocol: Addressing Receptor–Receptor Interactions. *Methods in Molecular Biology* 2040, Chapter 3 (2019).
