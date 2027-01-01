# DS-535 · BoRG 0314-6712

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [borg-0314-6712-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.91.0/borg-0314-6712-hubble-layers.zip) (19 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**1,610 × 1,370 px** · 16-bit RGB PNG · WFC3 at 0.08 arcsec per pixel

A bright foreground star beyond the crop produces an extensive plume in the optical F350LP mosaic. The display uses the four infrared bands alone. The field retains diffraction patterns, faint diagonal residuals and some colour fringing around bright stars.

## Measurements and colour

The [Brightest of Reionizing Galaxies survey (BoRG)](https://archive.stsci.edu/hlsp/borg) version 3 mosaics from Hubble programme 13767 cover this field. The composition uses F105W, F125W, F140W, F160W. Its centre is ICRS 48.430374°, -67.204892°. The image follows the native drizzle grid, flipping FITS rows for display and cropping without resampling. North varies with telescope roll. The selected filters align to within 0.1 pixel by WCS at 225 test positions, with source checks recorded in processing.json.

F105W supplies blue, F125W and F140W supply green, and F160W supplies red. The recipe subtracts a smooth local background estimated from 56 × 56 px block medians, reduces noise in faint areas and applies a colour stretch, inverse hyperbolic sine tone curve, local contrast and highlight compression. These are display colours. Use the original FITS for photometry.

## Coverage

White in each unsupported mask marks nonfinite data or missing positive weight in its matching WHT map. Of 2,205,700 pixels, 1,372 (0.062%) lack at least one band and 411 lack all selected bands. Only the display estimates missing samples from neighbouring measurements in the same band by a normalized Gaussian average (default sigma 2.1 px). This cannot recover saturated peaks. The grayscale layers show black for missing data. The measured-only control excludes incomplete positions and omits the display repairs and local enhancements.

The five original science products and four weight maps carry stale embedded FITS checksum information. Their file sizes and MD5 hashes match the archive catalogue. Three fresh range checks per file also matched. The originals are preserved unchanged, including the unused F350LP exposure.

## Provenance and comparison

Data from the NASA/ESA Hubble Space Telescope, WFC3, BoRG collaboration and the Mikulski Archive for Space Telescopes at STScI. The [BoRG F140W mosaic](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HLSP/borg/hlsp_borg_hst_wfc3_par0314m6712_f140w_v3_drz.fits) provides the monochrome comparison. It is an individual band of the same observations and also contributes to the colour image.

## Reproduction

Restore the original drizzle mosaics, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. Restore the weight maps and inputs-sha256.json under its supplement folder. From the workshop root with its Python environment active run

    python.exe -I tools/combine_week4_512_524_535.py 535 --render --export

## Licence of this image

This image uses [BoRG](https://archive.stsci.edu/prepds/borg/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; BoRG team, PI M. Trenti; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
