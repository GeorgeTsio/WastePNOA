# WastePNOA: A Dataset for Waste Disposal Site Detection Using PNOA Imagery

## Overview

**WastePNOA** is a large-scale, Very-High-Resolution (VHR) aerial
imagery dataset designed for the detection and semantic segmentation of
solid waste disposal sites.

The dataset is based on imagery acquired through the **Spanish National
Aerial Orthophotography Plan** (*Plan Nacional de Ortofotografía Aérea
-- PNOA*), covering different geographical regions across Spain and
multiple acquisition years between **2013 and 2023**.

WastePNOA comprises **24,884 image patches** collected from **132
landfill sites**, with each image having a spatial resolution of **512 ×
512 pixels**. The dataset provides pixel-level annotations for three
semantic classes:

1.  **Waste:** Visible accumulations of solid waste materials.
2.  **Leachate Pond:** Liquid accumulation areas associated with
    landfill drainage systems.
3.  **Background:** All remaining areas, including soil, vegetation,
    roads, infrastructure, and other surfaces.

The dataset is designed to support the development and evaluation of
deep learning approaches for automated waste disposal site detection,
semantic segmentation, and environmental monitoring.

## Dataset Highlights

WastePNOA introduces several characteristics that make it suitable for
research on remote-sensing-based waste detection:

-   **Large-scale dataset:** 24,884 image patches collected from 132
    landfill sites.
-   **Very-High-Resolution imagery:** Aerial orthophotos with varying
    Ground Sampling Distances (GSD).
-   **Temporal diversity:** Images acquired between 2013 and 2023.
-   **Spatial diversity:** Coverage across different geographical
    regions of Spain.
-   **Pixel-level annotations:** Three semantic classes, including waste
    and leachate ponds.
-   **Background-only samples:** 21,318 images containing only
    background information.
-   **Generalization benchmarks:** Two complementary dataset
    distributions designed to evaluate spatial and temporal
    generalization.

## Dataset Statistics

  Characteristic                  Description
  ------------------------------- ------------------
  Dataset name                    WastePNOA
  Image source                    Spanish PNOA
  Acquisition platform            Aircraft
  Geographical coverage           Spain
  Acquisition period              2013--2023
  Number of landfill sites        132
  Total number of image patches   24,884
  Image dimensions                512 × 512 pixels
  Annotation type                 Pixel-level
  Number of semantic classes      3
  Foreground image patches        3,566
  Background-only image patches   21,318

### Semantic Classes

  -----------------------------------------------------------------------
  Class                               Description
  ----------------------------------- -----------------------------------
  **Waste**                           Solid waste accumulations

  **Leachate Pond**                   Liquid accumulation associated with
                                      landfill drainage

  **Background**                      All other image regions
  -----------------------------------------------------------------------

## Dataset Distributions

To investigate different generalization scenarios, WastePNOA introduces
two complementary dataset distributions.

### 1. WastePNOA-Spatial (WastePNOA-S)

**WastePNOA-S** is designed to evaluate spatial generalization,
particularly the ability of deep learning models to detect waste
disposal sites in geographically unseen areas.

The distribution is divided into three groups:

  -------------------------------------------------------------------------
  Group           Acquisition        Foreground Images      Background-only
                  Years                                              Images
  --------------- --------------- -------------------- --------------------
  A               2013, 2016,                    1,137                5,178
                  2019, 2022                           

  B               2014, 2017,                    1,241                7,994
                  2020, 2023                           

  C               2015, 2018,                    1,188                8,146
                  2021                                 

  **Total**                                  **3,566**           **21,318**
  -------------------------------------------------------------------------

### 2. WastePNOA-Temporal (WastePNOA-T)

**WastePNOA-T** is designed to evaluate temporal generalization by
investigating the ability of deep learning models to detect waste
disposal sites across different acquisition periods.

The distribution is divided into four groups:

  -------------------------------------------------------------------------
  Group           Acquisition        Foreground Images      Background-only
                  Years                                              Images
  --------------- --------------- -------------------- --------------------
  A               2013--2014                       540                2,187

  B               2015--2017                       971                6,115

  C               2018--2020                       879                5,395

  D               2021--2023                     1,176                7,621

  **Total**                                  **3,566**           **21,318**
  -------------------------------------------------------------------------

## Dataset Access

The WastePNOA dataset is publicly available through the official M4D
(Multimedia Understanding Group) website.

-   **Dataset:** https://m4d.iti.gr/results/
-   **Publication:** https://doi.org/10.3390/rs18224003

Please refer to the dataset access page for the available files and
download instructions.

## Applications

WastePNOA can be used for several computer vision and remote sensing
tasks, including:

-   Semantic segmentation of waste disposal sites.
-   Automated detection and localization of solid waste.
-   Leachate pond identification.
-   Environmental monitoring using aerial imagery.
-   Spatial and temporal generalization evaluation.
-   Development and benchmarking of deep learning architectures.

## Citation

If you use WastePNOA in your research, please cite the following
publication:

``` bibtex
@Article{tsionkis2026wastepnoa,
  author  = {Tsionkis, Georgios and
             Gkountakos, Konstantinos and
             Ioannidis, Konstantinos and
             Tsikrika, Theodora and
             Vrochidis, Stefanos and
             Kompatsiaris, Ioannis},
  title   = {WastePNOA: A Dataset for Waste Disposal Site Detection Using PNOA Imagery},
  journal = {Remote Sensing},
  year    = {2026},
  volume  = {18},
  number  = {22},
  pages   = {4003},
  doi     = {10.3390/rs18224003}
}
```

## Acknowledgements

This work was conducted at the **Information Technologies Institute
(ITI)**, **Centre for Research and Technology Hellas (CERTH)**.

The authors acknowledge the **Instituto Geográfico Nacional (IGN)** for
providing access to PNOA aerial imagery.

## License

Please refer to the applicable dataset and source-imagery licensing
terms before using or redistributing the dataset.

------------------------------------------------------------------------

**WastePNOA -- Supporting research on automated waste disposal site
detection and environmental monitoring.**
