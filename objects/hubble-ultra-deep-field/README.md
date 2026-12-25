# Hubble Ultra Deep Field in infrared

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [hubble-ultra-deep-field-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/hubble-ultra-deep-field-webb-layers.zip) (19 MB). Each grayscale layer shows one stretched filter on the master image grid.

The image follows the [Webb MIDIS field](https://esawebb.org/images/potm2507a/) within the Hubble Ultra Deep Field. It covers about 2.11 × 1.76 arcminutes on a 2010 × 1680 grid at 0.06292 arcsec per pixel. North is 63.78° left of vertical. Galaxies bright at the longer mid-infrared wavelengths stand out in orange and red against the bluer near-infrared population.

## Data

The selected JADES observation 018 alone covered about 43% of this view. The complete pair of NIRCam mosaics combines it with three adjacent JADES observations. The wider MIRI field from programme 1207 has shallower coverage and two filters miss a wedge along the bottom. Deeper MIDIS visits from programmes 1283 and 6511 supply additional coverage. The combination differs from the original release, including a December 2025 F1000W visit taken after publication.

All products are calibrated JWST i2d files from MAST. The filenames, observation IDs and SHA-256 values are in `webb/src-images/week1-sha256.json`. Exposure times below are nominal effective seconds per product. The sky coverage and depth vary across the mosaic.

| Programme / observations | Start date | Filter | Seconds per product |
|---|---|---|---:|
| 1180 / 018, 009, 012, 013 | 2022-10-02 and 2023-09-29 to 2023-10-03 | F356W, F444W | 12368.763 |
| 1207 / 001 | 2022-12-07 | F560W, F770W, F1000W | 9496.166, 12121.368, 8691.408 |
| 1283 / 006 | 2022-12-03 | F560W | 32420.789 |
| 1283 / 007 | 2023-12-06 | F1000W | 30800.165 |
| 6511 / 001, 004 | 2024-12-02 and 2024-12-06 | F770W | 28000.150 |
| 6511 / 010 | 2025-12-05 | F1000W | 28000.150 |

The 16 inputs total 3,710,393,280 bytes. The archive sizes, programmes, filters and science and weight geometries were verified. Trimming 20 rows at the bottom of the trial field avoids a small notch in MIRI coverage. Every output pixel has measured coverage in all five bands.

## Processing

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_hudf_laptop.py --layers
```

The script estimates sky levels separately for each NIRCam module and MIRI visit. It accounts for residual row and column structure after masking sources. The WCS solution and small registration corrections from compact sources place each exposure on the same sky grid. Science values and weights are projected together. Overlap weights depend on exposure, noise and distance from footprint edges. Local excesses limited to a single MIRI exposure are checked against the other images to reduce residual detector hits.

An arcsinh stretch and smoothly compressed highlights reveal the faint galaxy field. NIRCam F356W and F444W determine much of the fine structure and the blue continuum. F560W contributes to green, while F770W and F1000W enhance red and orange. Colour depends on relative fluxes and local signal strength. The public JPEG provides framing and comparison only.

The output directory `webb/out/` contains `webb-5-filters.png` in 16-bit RGB, `preview.jpg` and five stretched 16-bit monochrome layers. These are display products. Photometric work should use the original data.

## Review

The bright red objects, tilted galaxies and large diffuse sources agree in position with the reference. Faint texture remains, especially where the available exposure time changes. The diffuse boundary above the large galaxy near (1510, 850) is also visible in both original NIRCam science arrays. Its origin is uncertain. Star spikes and faint galaxy colours differ from the release. The 4K wide view shows the whole field. Magnified 1.5× and 2× stills become soft. A gentle drift from (820, 855) toward (1510, 850) passes three bright galaxies. Coordinates start at upper left. Motion remains untested.

Data from NASA, ESA and CSA, James Webb Space Telescope via MAST/STScI. Programmes 1180 (Daniel Eisenstein), 1207 (George Rieke), 1283 and 6511 (Göran Östlin). Processing by Mind Margins.

Reference credit — ESA/Webb, NASA & CSA, G. Östlin, P. G. Perez-Gonzalez, J. Melinder, the JADES Collaboration, the MIDIS collaboration, M. Zamani (ESA/Webb).
