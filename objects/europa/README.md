# DS-471 · Europa

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [europa-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/europa-webb-layers.zip) (0 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [60 × 60 px native sample grid (master enlarged 12×)](auxiliary/webb-6-filters-detail.png).

The **720 × 720 px** RGB16 master is `webb-6-filters.png`. Its supporting view is `webb-6-filters-detail.png` at **60 × 60 px**.

## Framing and colour

The master is a 12× Lanczos enlargement of the 60 × 60 px detail, which preserves the processing grid at 0.03061 arcsec per pixel. The disc spans roughly 32 pixels in the short filters and 16 in the long filters. Enlargement adds no surface resolution. The six native-grid layers, support masks and direct colour control are 60 × 60 px.

The six NIRCam SUB64P mosaics in programme 1250 record three filter pairs on 23 November 2022. Their exposures span roughly 28 minutes. Each disc centre is estimated from the median of three ellipse fits at low fractional intensities and checked against MT_RA and MT_DEC. The FITS transformations put the bands at the same angular scale without stretching the discs to match one another. Celestial north is rotated 31 degrees counterclockwise from up to approximate the published view. There is no rotational de-smearing. Changes between exposures and differences in optical resolution limit small-scale comparisons.

The direct control uses three linear mixtures of sky-subtracted bands normalized by near-peak intensity. The final palette combines brightness in F070W, F140M and F335M with a relative intensity ratio that emphasizes F212N, F250M, F335M and F460M. Stronger relative long-wavelength response appears pale against the blue disc. Mild local contrast separates broad structure. This rendering cannot establish composition or detect new terrain. Some extreme corner samples away from the moon lack shorter-band support and use the sky baseline in those channels. All six filters cover the entire disc. Bright rejected outliers at detector edges lie beyond the crop.

The comparison uses a centred crop from the ESA/Webb release, at a similar apparent size. The native-grid detail is the source of the enlarged master, not a second exposure.

## Data and comparison

NASA, ESA and CSA JWST NIRCam level 3 i2d science images via MAST. Processing by Mind Margins. The display layers use the calibrated science measurements with nonfinite values, nonfinite errors and zero or negative weight excluded. The six binary masks mark measured support, with white indicating valid samples. 18 native positions have at least one unavailable filter. Each position has some observed support. These are display products. Neither the colour stretch nor the enlarged views are intended for photometry.

[Published comparison](https://esawebb.org/images/weic2323a/) credited to NASA, ESA, CSA, G. Villanueva (NASA/GSFC), S. Trumbo (Cornell Univ.), A. Pagan (STScI). The reference supplies no image data to the master, layers or control.

## Reproduction

Restore the six mosaics, checksum manifest, official JPEG and source ledger in `webb/src-images`. From the project root run

    python.exe -I tools/combine_week4_471_476.py 471 --prepare --export

The processing JSON preserves geometry, measured support counts and input hashes. The dimensions CSV lists each output image.
