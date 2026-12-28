# DS-318 · Abell 1689

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-1689-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/abell-1689-hubble-layers.zip) (124 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

HST GO 9289, visits 55, 54 and 51, ACS/WFC. PI Holland Ford.

**3845 × 3992 px** at 0.05″ per pixel. North lies 115.2° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F475W | `hst_9289_55_acs_wfc_f475w_j8e955_drc.fits` | 2002-06-16 | 9500.000 | 0.05000 | 113 |
| F625W | `hst_9289_54_acs_wfc_f625w_j8e954_drc.fits` | 2002-06-14 | 9500.000 | 0.05000 | 196 |
| F850LP | `hst_9289_51_acs_wfc_f850lp_j8e951_drc.fits` | 2002-06-12 | 9500.000 | 0.05000 | 85 |

## Rendering and coverage

F475W, F625W and F850LP supply the blue, green and red channels respectively. A robust fit to matched field centroids registers the blue and red images to F625W after WCS projection. The resulting median offsets are under 0.01 px per axis. The recipe trims four edge pixels on each side and enhances local contrast across two scales for the central galaxies and arcs. Low-level detector patterns and colour noise remain visible at full size. The cropped reference follows the same borders.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

208 locations lack one or more bands, including 67 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3845 × 3992 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0805d.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_300_318_350.py 318 --export
```

[Published reference heic0805d](https://esahubble.org/images/heic0805d/) • NASA, ESA, L. Bradley (Johns Hopkins University), R. Bouwens (University of California, Santa Cruz), H. Ford (Johns Hopkins University), G. Illingworth (University of California, Santa Cruz)

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
