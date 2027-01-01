# DS-566 · Skull Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [skull-nebula-vlt-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.113.0/skull-nebula-vlt-layers.zip) (21 MB). 2 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [890 × 790 px native detail](auxiliary/vlt-detail.png).

The **1640 × 1640 px** RGB16 master `vlt-2-bands.png` is sampled at 0.252″ per pixel. The supporting `vlt-detail.png` is a **890 × 790 px** crop at the same scale.

## Observations

ESO VLT/FORS2 programme 293.A-5031(A). Each science file represents a detector chip. The two chips from one pointing share exposure time.

The stack uses 24 H-alpha and 24 [O III] science files plus 30 calibration files. Eighteen twilight B frames and their ten flats are excluded due to varying sky brightness and unreliable registration. Both line bands cover the full display. The warmer structure follows hydrogen emission and the cooler outer rim emphasizes [O III]. The two-band palette cannot reproduce all stellar colours of the published broadband combination. South is up to match the ESO comparison.

## Reconstruction

The recipe subtracts overscan and median bias, corrects the sensitivity of each chip with normalized twilight flats and divides by exposure time. It aligns each frame to Gaia DR3 stars, propagating catalogue proper motions where available, and fits relative sky offsets over common footprints. The exposure-weighted stack favours unsaturated samples and rejects outliers around the median. White band masks denote measured coverage. Grayscale layers and the measured-only control retain individual band stretches.

The display is false colour. At depressed bright stellar cores the halo-guide mask marks where local measured light sets a display floor. This treatment does not recover saturated photometry. [ESO's published image](https://www.eso.org/public/images/eso2019a/) supplies the comparison and framing metadata only. Astrometry uses data from the ESA mission Gaia processed by the Gaia Data Processing and Analysis Consortium (DPAC).

## Reproduction

Restore the decompressed FITS files, checksum and provenance ledgers, Gaia CSV and comparison JPEG with both source JSON files in `vlt/src-images`. From the project root run

    python.exe -I tools/combine_week4_561_565_566.py 566 --prepare --export

The processing JSON records the working grid, crop bounds, inputs, registration diagnostics and mask counts. The dimensions CSV lists the exported files. Image data ESO. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 293.A-5031(A). © ESO, CC BY 4.0. Processing: Mind Margins.
