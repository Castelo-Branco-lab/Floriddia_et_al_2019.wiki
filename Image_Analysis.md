Image Analysis (Floriddia et al., submitted)

**Quantification of oligodendrocyte subpopulations from confocal images**

Images were acquired at the LSM800 confocal microscope (Zeiss) with the 40X water objective (to allow the visualization of RNAscope ISH signal), z-stack (2-3 focal planes, 40 μm step), and tiled (tiled areas was selected based on the dimension of the individual regions of interest).

Here we report a tutorial for the implementation of the image analysis method.

**Image pre-processing was performed with FiJi (ImageJ, NIH. For download: https://imagej.net/Fiji/Downloads)**



1) Open the original confocal image (.czi file) in FiJi
2) Create an image projection (Image Stacks Z-project  Max Intensity)
3) Save image as .tif


Image analysis was performed with CellProfiler (Broad Institute, For download: https://cellprofiler.org/releases/). The following pipeline was successfully applied using both CellProfiler 2.0 and 3.0.

**Image import in CellProfiler**

1) Import images to analyze (Images Drop files)
2) Update metadata (Metadata. Metadata extraction: Extract from image file header. Click on “Update” button).
3) Assign the used markers to the individual channels of the image (Names and Types. Assign a name to “Images matching rules”. Matching criteria: Metadata Does Have C matching #. Click on “Update” button).

**Image analysis in CellProfiler**

1) We segmented the nuclei using the “Identify Primary Objects” module, following the parameters below:
