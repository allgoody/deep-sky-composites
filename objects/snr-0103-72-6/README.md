# SNR 0103−72.6 · second interpretation

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [snr-0103-72-6-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/snr-0103-72-6-chandra-layers.zip) (1 MB). 3 grayscale layers, 1 mask, measured-only control, source checksums and processing notes.

`chandra-3-bands.png` • 508 × 508 px • RGB16 • north up, 0.492″ per pixel. The field, exposure, measurement control and energy boundaries are identical to the first interpretation.

## Measurements

NASA/CXC Chandra ACIS-S, ObsID 2758, 27 August 2002. The 48,965 good-time events in this field comprise 25,708 soft (350–750 eV), 13,340 medium (750–990 eV) and 9,917 hard (990–3000 eV) counts with exclusive upper limits. The three bands map to red, green and blue. All 258,064 positions have geometric exposure. The white unsupported mask is empty. The geometric exposure accounts for detector occupancy, dither and chip live time and omits effective-area, PSF and vignetting corrections. The measured-only control applies independent logarithmic stretches to the original unsmoothed counts.

## Display and comparison

Each band uses a weighted mixture of Gaussian scales according to local photon density. The colour layers store these rate estimates normalized by each layer's peak. A broad component limits false colour mottling while a square-root contrast gate retains compact concentrations. Soft-dominated regions receive a warm lift, the total rate governs contrast across scales, and the final shoulder compresses bright cores. The small knots are display features in sparse data, not independent source detections. No extra pointings or painted features enter this rendering.

The [published comparison](https://chandra.harvard.edu/photo/2003/snr0103/) by NASA/CXC/PSU/S. Park et al. uses the same energy boundaries. The AVM transform registers this comparison to the event image. The published image contributes no display pixels.

## Reproduction

Restore the original event list, checksum ledger, official comparison and source JSON in `objects/snr-0103-72-6/chandra/src-images`. Include `tools/combine_week4_557_558_563.py` and `tools/week4_acis_geometry.py`. From the workshop root run

    python.exe -I tools/combine_week4_558_v2.py 558 --prepare --export

The second interpretation is in `chandra/out-v2` alongside its own `processing.json` and `image-dimensions.csv`.
