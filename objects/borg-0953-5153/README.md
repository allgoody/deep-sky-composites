# DS-549 · BoRG 0953+5153

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [borg-0953-5153-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.92.0/borg-0953-5153-hubble-layers.zip) (24 MB). 5 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [420 × 390 px native spiral closeup](auxiliary/hubble-5-filters-detail.png).

**1,630 × 1,460 px** · 16-bit RGB PNG · WFC3 at 0.08 arcsec per pixel

A spiral galaxy stands out near the lower right. The separate 420 × 390 px detail reproduces that area without resampling, starting at display coordinates (1120, 780) with zero-based indexing.

## Measurements and colour

The [Brightest of Reionizing Galaxies survey (BoRG)](https://archive.stsci.edu/hlsp/borg) version 3 mosaics from Hubble programme 13767 cover this field. The composition uses F350LP, F105W, F125W, F140W, F160W. Its centre is ICRS 148.317760°, +51.889168°. The image follows the native drizzle grid, flipping FITS rows for display and cropping without resampling. North varies with telescope roll. The selected filters align to within 0.18 pixel by WCS at 225 test positions, with source checks recorded in processing.json.

F350LP and F105W supply blue. F105W, F125W and F140W contribute green. The three longest wavelengths supply red. The recipe subtracts a smooth local background estimated from 56 × 56 px block medians, reduces noise in faint areas and applies a colour stretch, inverse hyperbolic sine tone curve, local contrast and highlight compression. These are display colours. Use the original FITS for photometry.

## Coverage

White in each unsupported mask marks nonfinite data or missing positive weight in its matching WHT map. Of 2,379,800 pixels, 1,077 (0.045%) lack at least one band and 0 lack all selected bands. Only the display estimates missing infrared samples from neighbouring measurements in the same band by a normalized Gaussian average (sigma 2.4 px). This cannot recover saturated peaks. The grayscale layers show black for missing data. The measured-only control excludes incomplete positions and omits the display repairs and local enhancements.

The five original science products and five weight maps carry stale embedded FITS checksum information. Their file sizes and MD5 hashes match the archive catalogue. Three fresh range checks per file also matched. The originals are preserved unchanged.

## Provenance and comparison

Data from the NASA/ESA Hubble Space Telescope, WFC3, BoRG collaboration and the Mikulski Archive for Space Telescopes at STScI. The [BoRG F140W mosaic](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HLSP/borg/hlsp_borg_hst_wfc3_par0953p5153_f140w_v3_drz.fits) provides the monochrome comparison. It is an individual band of the same observations and also contributes to the colour image.

## Reproduction

Restore the original drizzle mosaics, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. Restore the weight maps and inputs-sha256.json under its supplement folder. From the workshop root with its Python environment active run

    python.exe -I tools/combine_week4_542_549.py 549 --render --export

## Licence of this image

This image uses [BoRG](https://archive.stsci.edu/prepds/borg/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; BoRG team, PI M. Trenti; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
