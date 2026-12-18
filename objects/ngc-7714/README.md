# NGC 7714 (Arp 284) - the starburst and curved arms

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [ngc-7714-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/ngc-7714-hubble-layers.zip) (16 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The golden plume curls around the nucleus. Two blue arcs of compact clusters trace the bright inner arms. The companion NGC 7715 lies outside this field.

**Hubble, four filters.** `hubble-4-filters.png` is 1760 × 1760 at 0.050 arcsec per pixel, about 88 arcsec across. North is 14.76° left of vertical. The square starts 42 pixels from the left and 148 pixels from the top of the ESA frame. It keeps both arms while avoiding the ACS detector gap, bright foreground star and much of the field outside the ultraviolet pointing.

## Observations

Data: Hubble, programmes [12170](https://www.stsci.edu/hst/phase2-public/12170.pro) (PI Avishay Gal-Yam) and [15645](https://www.stsci.edu/hst/phase2-public/15645.pro) (PI David Sand), from MAST/STScI. Processing: Mind Margins.

MAST public HAP single-visit mosaics, checked 18 December 2026 against the catalogue and FITS headers. Times below are in seconds. Pivot wavelengths are from the calibrated science headers. Colours are fixed RGB contributions before multiplication by the level.

| Filter | Pivot | Records | Colour | Level |
|---|---:|---|---|---:|
| WFC3/UVIS F300X | 281 nm | Near-ultraviolet starlight | Indigo (0.090, 0.120, 1.000) | 0.180 |
| WFC3/UVIS F390W | 392 nm | Violet and blue starlight | Blue (0.025, 0.365, 1.000) | 0.571 |
| ACS/WFC F606W | 592 nm | Visible starlight and line emission | Green (0.230, 0.965, 0.525) | 0.655 |
| ACS/WFC F814W | 805 nm | Red and near-infrared starlight | Orange-red (1.000, 0.265, 0.122) | 1.016 |

| Date | Exposure | MAST product |
|---|---:|---|
| 2011-10-16 | 760 | `hst_12170_02_wfc3_uvis_f300x_ibhq02_drc.fits` |
| 2011-10-16 | 1472 | `hst_12170_02_wfc3_uvis_f390w_ibhq02_drc.fits` |
| 2011-10-24 | 1360 | `hst_12170_01_acs_wfc_f606w_jbhq01_drc.fits` |
| 2011-10-24 | 437 | `hst_12170_01_acs_wfc_f814w_jbhq01_drc.fits` |
| 2019-09-28 | 2112 | `hst_15645_08_acs_wfc_f814w_jdxk08_drc.fits` |

## Rebuild

Run from the workshop root. The first two commands save the primary, SCI and WHT blocks and the ESA comparison image in `objects/ngc-7714/hubble/src-images/`, about 1.15 GB. The second command gets the additional F814W visit. The last command builds the master and four 16-bit display layers, then checks the image reconstructed from the layers for exact equality.

```
python -I tools/fetch_ngc7714.py
python -I tools/fetch_ngc7714.py --deep
python -I tools/combine_ngc7714.py --layers
```

The registration uses 622 matched field features to orient F606W against the published image. Other frames register to F606W via WCS and common point sources. Local correlations refine the second red visit. The published image supplies no image values to the composite.

Each visit is sky-subtracted and scaled by its flux calibration and pixel area. The deeper F814W pointing reduces residual particle hits and uneven background in the original 437-second image. The two visits have diagonal light bands in different places. A smoothed, clipped difference in the affected strip reduces the excess in the deeper frame. The first visit is preferred near the second pointing's edges and for compact sources detected in both original ACS bands, preserving the original epoch for these stars.

Cross-filter checks reject sharp, isolated particle hits. Smoothing varies with signal strength. The narrow ultraviolet chip break is softened with local averages from each UV band separately. At the outer UVIS boundary the two ultraviolet layers fade out, leaving only the ACS observations. Bright diffuse F814W light controls the compression and the attenuation of ultraviolet light near the core. Each band has an asinh stretch. The sum receives local brightness contrast, moderated saturation for faint regions and bright field stars, and highlight compression. The JSON recipe records the finishing functions.

## Comparison and limits

Reference: [ESA/Hubble heic1503a](https://esahubble.org/images/heic1503a/), credit ESA, NASA, acknowledgement A. Gal-Yam (Weizmann Institute of Science). The workshop has the same crop in `hubble/out/comparison.jpg` and native details in `hubble/out/crops.jpg`.

The nucleus, dust lane, blue associations and curved plume line up with the release. The sky is darker and the plume more golden. The very brightest parts of the nucleus are pale and lose some contrast. About 3% of the square lacks direct ultraviolet coverage, including a narrow diagonal chip break across the faint lower-left outskirts and a small upper-right corner. Colours are less reliable there. Slight mottling, a trace of scattered light on the right, and faint diffraction spikes from the star beyond the right edge remain. Use the layers for display only.

## Framing

Pixel coordinates start at the upper left. Follow the dust lane into the nucleus at (920, 891), then move from the northern blue arc near (1134, 740) to the lower association at (1216, 1122). Fit the square to the height of a UHD frame. Limit enlargement to 1.5 screen pixels per master pixel, about 1.22× from the fitted view. Wider framing needs extra space on the sides. The UHD checks were stills.
