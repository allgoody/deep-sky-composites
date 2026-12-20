# Jewel Bug Nebula (NGC 7027)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [jewel-bug-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/jewel-bug-hubble-layers.zip) (6 MB). Each grayscale layer shows one stretched filter on the master image grid.

At 1320 × 1080 pixels this central field covers 52.3 × 42.8 arcseconds. The sampling is 0.03962 arcseconds per pixel, with north 2.9° right of vertical. The inner shell is roughly 490 × 390 pixels. The surrounding rings and faint extensions are easiest to see against a dark background.

## Observations

Hubble WFC3/UVIS programme 15953, visit 03, observed 30 September 2019. MAST archive products, FITS headers and comparison checked on 20 December 2026. All six products use the filename `hst_15953_03_wfc3_uvis_<filter>_ie3o03_drc.fits` with the lowercase filter ID from the table.

| Filter | Target signal | Integration (s) | Display colour |
|---|---|---:|---|
| FQ243N | [Ne IV] | 1140 | Violet-blue |
| F343N | [Ne V] | 1140 | Cyan |
| F487N | Hydrogen beta | 1130 | Blue-cyan |
| F502N | [O III] | 1030 | Blue-cyan |
| F656N | Hydrogen alpha | 1160 | Yellow-green |
| F673N | [S II] and starlight | 1320 | Red |

The quad product has `FILTER=FQ437N` in the primary header and zero photometric calibration keywords. The [STScI filter table](https://hst-docs.stsci.edu/hpiom/chapter-12-wide-field-camera-3-wfc3/12-5-wfc3-reference-information/12-5-1-wfc3-uvis-spectral-elements) places FQ437N (1A) and FQ243N (1D) in the same slot. We follow the MAST product name and [the observing team's identification of the target band](https://doi.org/10.3390/galaxies8020049) as FQ243N. The UV signal is weak, so its contribution is small.

## Processing

Put the files in `objects/jewel-bug/hubble/src-images/` and run `python -I tools/combine_jewel_bug.py` from the workshop root with Astropy, NumPy and OpenCV. The script aligns the calibrated science planes through their WCS, rotates once at native scale and crops inside the quad filter footprint. Weight masks flag missing samples. Same-band local estimates reduce isolated holes and residual particle hits near the detector gap. Signal-dependent smoothing, inverse hyperbolic sine stretches and local contrast bring out the faint shells. Compact F673N sources confirmed in F487N receive a starlight boost. Each 16-bit greyscale layer shows one stretched band before the final colour mix, star adjustment and highlight compression. No AI, enlargement or publicity image pixels enter the composite.

The [ESA/Hubble comparison, heic2011c](https://esahubble.org/images/heic2011c/), includes a 1.1 µm infrared exposure. Our UVIS-only field shows fewer faint stars, a pinker inner shell and a less distinct dust lane. Strong [O III] emission reaches a plateau in parts of the core. A few residual coloured specks remain near the lower detector join. Treat the image and layers as display products.

## Viewing

The bright star near (399, 556) sits on the left side of the rings. Follow the ridges toward the knotty central shell near (660, 540) or down to the faint plume near (580, 930), measured from the top left. For 4K use an inset up to 1980 pixels wide at 1.5×. Avoid a further push at that size.

Data: NASA/ESA Hubble Space Telescope, programme 15953 (PI Joel Kastner), from MAST/STScI. Processing: Mind Margins.
