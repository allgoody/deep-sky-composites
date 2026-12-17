# N103B (SNR 0509-68.7)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `n103b-hubble-layers.zip` (80 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The compact remnant is the arc above centre, roughly 690 pixels across. The red filaments filling the lower field are surrounding emission. They should not be mistaken for the rim of N103B.

## Hubble WFC3/UVIS

Programme 13282, visit 03, PI You-Hua Chu, observed 2014-06-29. Checked the cached MAST products and headers on 2026-12-17. These four drizzled images total 1,593,368,640 bytes. Their filters match the [ESA/Hubble comparison heic1707a](https://esahubble.org/images/heic1707a/) (ESA/Hubble, NASA). The six programme 14359 images are a different filter set and epoch. None was mixed in. Integration times below are taken from the combined products' EXPTIME headers, including the longer exposures omitted by the survey for F814W.

| MAST product | Seconds | Light | Display colour and level |
|---|---:|---|---|
| hst_13282_03_wfc3_uvis_f475w_icco03_drc.fits | 1070 | blue optical starlight | blue (0.045, 0.04, 1) × 1.17 |
| hst_13282_03_wfc3_uvis_f555w_icco03_drc.fits | 1137 | visual starlight | green (0.10, 1, 0.08) × 0.95 |
| hst_13282_03_wfc3_uvis_f656n_icco03_drc.fits | 1350 | hydrogen H-alpha emission | orange-red (1, 0.27, 0.12) × 1.04 |
| hst_13282_03_wfc3_uvis_f814w_icco03_drc.fits | 1070 | near-infrared starlight | red (1, 0.12, 0.04) × 0.90 |

## Reproduce

From the lab root run `python -I tools/combine_n103b.py --layers`. Add `--reuse` to skip reprojection after the first run.

The master `hubble-4-filters.png` is 3516 × 3336, 0.03960 arcsec per pixel, north 67.68 degrees clockwise from up. The script starts on the press image's astrometric frame and trims partial exposure along the bottom and margins. Every retained pixel has positive projected weight in every band. The original science images supply all colour. The press image is used only for the comparison and its frame metadata.

The script bounds cubic interpolation near sharp stars, rejects isolated bright defects in the broadband images, estimates sky from low percentiles of 128-pixel blocks and stretches each band with asinh. The H-alpha layer subtracts an estimate of stellar continuum from V and I. That subtraction is approximate. Where the signal is faint, smoothing reduces colour grain. The four stretched 16-bit grayscale layers, quarter-size blur maps and mixing JSON are in `hubble/out/layers/`.

## Comparison and use

In `compare-full.png` and `compare.jpg` our image is left and heic1707a is right. `crops.png` pairs native-size views in the same order. The bright knots and thin outer arc, surrounding gas lanes and main star patterns match. Our sky is darker, the stars are cooler and the gas is pinker. Faint diffuse emission is weaker. The finest filament boundaries are softer, and slight colour grain, bright star wings and a few compact coloured residuals remain. Lower weight across the chip seam shows in weight maps. No prominent seam or exposed frame edge stood out in the 4K checks. The comparison registration is approximate to a few pixels.

In the 3840 × 2160 Lanczos checks, `whole-4k.png` fits the full field at 0.65 frame pixels per source pixel. `remnant-4k.png` uses (820, 0) to (3380, 1440) exclusive at 1.5×. Start with the wide field and push towards the bright knot at (2180, 524) and faint lower arc at (2050, 685). Hold closer to 1× for fine detail. Limit the end of the move to 1.5× as grain and softness become noticeable. These are still-frame checks.

Data: Hubble, programme 13282 (PI You-Hua Chu), from MAST/STScI. Processing: Mind Margins.
