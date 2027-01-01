# DS-561 · Medusa Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [medusa-nebula-vlt-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.113.0/medusa-nebula-vlt-layers.zip) (31 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [900 × 1,080 px native detail](auxiliary/vlt-detail.png).

The **1610 × 1610 px** RGB16 master `vlt-3-bands.png` is sampled at 0.252″ per pixel. The supporting `vlt-detail.png` is a **900 × 1080 px** crop at the same scale.

## Observations

ESO VLT/FORS2 programme 290.A-5186(A). Each science file represents a detector chip. The two chips from one pointing share exposure time.

Twenty-eight H-alpha, 36 [O III] and 20 B science files accompany 40 calibration files. The registration check rejected five bright-sky B frames with inconsistent offsets. All master pixels have measured line-band support. B lacks 402 pixels at the field edge. The red and gold filaments emphasize H-alpha. Green and blue follow [O III] and measured B-band stellar light. A broad glow around the blue stars uses smoothed B intensity. The comparison and render have north nearly up.

## Reconstruction

The recipe subtracts overscan and median bias, corrects the sensitivity of each chip with normalized twilight flats and divides by exposure time. It aligns each frame to Gaia DR3 stars, propagating catalogue proper motions where available, and fits relative sky offsets over common footprints. The exposure-weighted stack favours unsaturated samples and rejects outliers around the median. White band masks denote measured coverage. Grayscale layers and the measured-only control retain individual band stretches.

The display is false colour. At depressed bright stellar cores the halo-guide mask marks where local measured light sets a display floor. This treatment does not recover saturated photometry. [ESO's published image](https://www.eso.org/public/images/eso1520a/) supplies the comparison and framing metadata only. Astrometry uses data from the ESA mission Gaia processed by the Gaia Data Processing and Analysis Consortium (DPAC).

## Reproduction

Restore the decompressed FITS files, checksum and provenance ledgers, Gaia CSV and comparison JPEG with both source JSON files in `vlt/src-images`. From the project root run

    python.exe -I tools/combine_week4_561_565_566.py 561 --prepare --export

The processing JSON records the working grid, crop bounds, inputs, registration diagnostics and mask counts. The dimensions CSV lists the exported files. Image data ESO. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 290.A-5186(A). © ESO, CC BY 4.0. Processing: Mind Margins.
