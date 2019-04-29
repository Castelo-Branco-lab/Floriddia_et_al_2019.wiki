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

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image1.png)

2) To include the RNAscope signals, we selected a larger area of the nuclei using the “Identify Secondary Objects” module, as the mRNA is mostly localized in the cytoplasm, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image2.png)

3) We segmented the Sox10 signal using the “Identify Primary Objects” module, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image3.png)

4) We identified the Sox10+ cells (Masked_Sox10) using the “Mask Objects” module between the segmented nuclei (from Step 1) and Sox10 signals (from Step 3), following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image4.png)

5) To include the RNAscope signals, we selected a larger area of the identified Sox10+ cells (from Step 4) using the “Identify Secondary Objects” module, as the mRNA is mostly localized in the cytoplasm, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image5.png)

6) We segmented the Klk6 signal using the “Identify Primary Objects” module, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image6.png)

7) We identified the Klk6+ oligodendrocyte using the “Relate Objects” module, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image7.png)

8) We segmented the GFP signal using the “Identify Primary Objects” module, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image8.png)

9) We identified the GFP+ cells using the “Mask Objects” module between the segmented nuclei (from Step 1) and GFP signals (from Step 8), following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image9.png)

10) To include the RNAscope signals, we selected a larger area of the identified GFP+ cells (from Step 9) using the “Identify Secondary Objects” module, as the mRNA is mostly localized in the cytoplasm, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image10.png)

11) We identified the GFP+ oligodendrocyte (fate mapped oligodendrocytes) using the “Mask Objects” module between the identified GFP+ cells (from Step 10) and segmented Sox10 signal (from Step 5), following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image11.png)

12) We identified the Klk6+ fate mapped oligodendrocyte using the “Relate Objects” module, following the parameters below:

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image12.png)

13) We generated and saved overlay images, following the parameters below. We used those images for quality control of the segmentation pipeline, before to proceed in the further quantification analysis.

![](https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/blob/master/EF_image13.png)

14) We exported the extracted values to spreadsheets. The identified cells (e.g., Sox10+ cells) are defined as “Parents” and the marker signal (e.g., Klk6 molecules) are defined as “Children”. In the exported spreadsheet, we can identify the number of cells per image (tot number of parents) and the number of marker gene molecules per cell (tot number of children per parent). We can then calculate the tot number of marker+ cells on tot number of cells. 

Automation of value extraction
15) We partially automated the calculations using “Terminal” and the following code:

Go to; https://github.com/Castelo-Branco-lab/Floriddia_et_al_2019/wiki/Command_line_value_extraction














