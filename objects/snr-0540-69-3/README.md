# DS-440 · SNR 0540-69.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [snr-0540-69-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/snr-0540-69-3-chandra-layers.zip) (0 MB). 3 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

The **210 × 210 px** RGB16 master uses 0.492 arcsec ACIS pixels. The compact shell and bright central source occupy a 1.72 arcminute field. Retain the native resolution and use as a small inset. Pile-up near the central source can affect colours and shapes.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2004/snr0540/) credited to NASA/CXC/SAO. No comparison pixels enter the X-ray render.

The energy bands and observation follow the published Chandra view. For each band the readout streak is estimated from off-source detector columns 145–415 pixels along either direction from the pulsar. The side columns set the baseline. Only the excess in a strip of ±12 pixels is subtracted before smoothing. The readout mask records affected positions. The measured-only control keeps the streak.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 119 | 1999-11-22 | 7 | 27,808.6 |

## Display method

Native X and Y coordinates were projected through the event WCS onto a common tangent plane. Events were counted once per band in intervals 300–800, 800–2100, 2100–4000 eV, lower endpoint included. The soft, middle and hard contributions run from warm to cool. Counts within the finished field in that order are 6,334, 26,888, 7,326.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check for dead rows and columns. The display applies source-weighted Gaussian smoothing with 8.65, 3.8, 2.16 and 1.0 pixel scales chosen by local broad-band rate to counts and geometric seconds with matching kernels before division. Per-band background floors suppress faint counting noise. The recipe applies asinh stretches, colour separation and a soft highlight shoulder. Use the original events for analysis. This is a count image for display with approximate geometric support. It lacks calibrated effective-area, PSF and vignetting corrections. Faint structure and field-edge brightness are uncertain.

The three monochrome layers retain the display band signals. The measured-only control uses unsmoothed counts with independent logarithmic stretches. The exposure image is scaled to the peak geometric livetime. Unsupported sky is white in the mask. There are 0 unsupported positions. The processing record preserves geometry, input hashes, fit residuals, exposure ranges, full-grid event totals and crop coordinates.

## Reproduction

Restore the event files and input hash ledgers in `chandra/src-images` and its supplement folder where applicable. Keep `official.jpg` and its source JSON available for comparison. From the workshop root run

    python.exe -I tools/combine_week4_432_438_440.py 440 --prepare --force --export

