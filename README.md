# WastePNOA

**WastePNOA** is a dataset for research on waste-related objects and/or areas in aerial imagery from the Spanish National Plan for Aerial Orthophotography (PNOA).

> **Note:** Replace any bracketed fields below with the verified project details before publishing.

## Overview

WastePNOA is intended to support the development and evaluation of computer-vision methods for identifying waste-related targets in aerial and orthophoto imagery. This repository provides information about the dataset, its organization, annotations, and access.

## Dataset highlights

- **Source imagery:** PNOA aerial imagery.
- **Data type:** Geospatial / aerial imagery.
- **Annotations:** [Describe annotation format and target classes.]
- **Geographic coverage:** [Specify regions or coverage.]
- **Temporal coverage:** [Specify image acquisition years.]
- **Intended use:** Research and development in remote sensing, object detection, semantic segmentation, and environmental monitoring.

## Dataset statistics

Fill in the values below using the final dataset release.

| Statistic | Value |
|---|---:|
| Total images / tiles | [N] |
| Total annotated instances | [N] |
| Geographic area covered | [Area] |
| Number of classes | [N] |
| Image resolution / ground sampling distance | [Value] |
| Acquisition period | [Years] |

## Semantic classes

The table below should match the class names and IDs used in the released annotation files.

| Class ID | Class name | Description |
|---:|---|---|
| 0 | [Class name] | [Short description] |
| 1 | [Class name] | [Short description] |
| 2 | [Class name] | [Short description] |

Add or remove rows so that this table exactly reflects the dataset labels.

## Spatial and temporal distribution

Describe the geographic distribution of the samples and the years in which the source imagery was acquired. If available, include a map or chart showing the distribution by region and acquisition year.

| Dimension | Coverage |
|---|---|
| Geographic distribution | [Regions / provinces / municipalities] |
| Acquisition years | [Years] |
| Coordinate reference system | [CRS, e.g. EPSG code] |

## Repository structure

Update this example to match the files included in the release.

```text
WastePNOA/
├── images/              # Image tiles or orthophoto patches
├── annotations/         # Labels / masks / vector annotations
├── metadata/            # Image and geographic metadata
├── splits/              # Train / validation / test split files
└── README.md
```

## Dataset access

[Explain how to download or request access to the dataset. Add a direct URL or DOI when available.]

## Recommended citation

If you use WastePNOA in your research, please cite the dataset using the reference below.

```bibtex
@dataset{wastepnoa,
  title     = {WastePNOA: [Full dataset title]},
  author    = {[Author names]},
  year      = {[Year]},
  publisher = {[Repository or publisher]},
  version   = {[Version]},
  doi       = {[DOI or persistent URL]}
}
```

## Applications

Potential applications include:

- Detection and mapping of waste-related targets in aerial imagery.
- Semantic segmentation of annotated waste areas or objects.
- Geospatial analysis and environmental monitoring.
- Benchmarking machine-learning methods for remote-sensing imagery.

## Acknowledgements

[Credit the PNOA programme, imagery providers, institutions, funding bodies, and contributors as appropriate.]

## License

[Specify the dataset license and any separate terms governing the underlying PNOA imagery.]

---

## Markdown table troubleshooting

The tables in this README use standard GitHub Flavored Markdown. For GitHub to render them correctly:

1. Leave a blank line before and after each table.
2. Keep the header separator row (for example, `|---|---|`).
3. Do not indent table rows or place them inside a fenced code block.
4. Use a pipe (`|`) between every cell.
5. If a cell needs a literal pipe character, escape it as `\|`.
