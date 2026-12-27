# TW Hydrae · scattered-light disk

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [tw-hydrae-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/tw-hydrae-hubble-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes separate telescope orientations and a control built from shared coverage.

The 80 × 80 px RGB16 image shows the disk through four medium-band filters on Hubble's NICMOS Camera 2. North is up and east is left. The field spans 6.06 arcseconds, with 0.0758 arcsec per pixel. The black centre marks the region where the coronagraph and residual light prevent reliable imaging. The registered comparison uses the left, observed half of the [ESA/Hubble graphic opo1323a](https://esahubble.org/images/opo1323a/). The right half of that graphic is an illustration. Neither panel contributed pixels to the reconstruction.

The reference is credited to NASA, ESA, J. Debes (STScI), H. Jang-Condell (University of Wyoming), A. Weinberger (Carnegie Institution of Washington), A. Roberge (Goddard Space Flight Center), and G. Schneider (University of Arizona/Steward Observatory).

## Observations

The FITS headers of all 14 calibrated products give 17 June 2005, in contrast to 9 June on the release page and 9 May in the paper. We used the archive date. HST programme 10167 includes two TW-HYDRAE visits at rolls separated by 28°, with an intervening point-spread function (PSF) reference observation of CD-43D2742-CALIB.

| Filter | Visit 01, target | Visit 02, PSF | Visit 03, target |
| --- | --- | --- | --- |
| F171M | n91r01010 | n91r02010 | n91r03010 |
| F180M | n91r01y8q, n91r01y9q | n91r02020 | n91r03zpq, n91r03zqq |
| F204M | n91r01030 | n91r02ywq | n91r03020 |
| F222M | n91r01020 | n91r02030 | n91r03030 |

The retained provenance and SHA-256 files identify the calibrated MOS and CAL products in [MAST](https://mast.stsci.edu/). Each file also matched its archive MD5. To reproduce, restore these exact files in hubble/src-images, retain the separate comparison JPEG and run `python -I tools/combine_week2_164.py --export` from the workshop root in the project environment.

## What the image shows

The disk's intensity falls steeply with radius. The right panel of profile.jpg multiplies the one-pixel annular medians by radius squared, as in figure 3 of [Debes et al.](https://assets.science.nasa.gov/content/dam/science/missions/hubble/releases/2013/06/STScI-01EVSRBEHFW07VPVGVKTE5BQG9.pdf). Both visits show a shallow depression near 1.5 arcsec. Relative to the local recovery near 2 arcsec it is about 10–13% lower. This comparison uses the four-filter median for each visit and precedes the final display stretch. A dark arc in scattered light alone does not establish an empty gap or a planet. PSF residuals can affect this contrast.

## Processing and limitations

After rejecting flagged pixels, quadrant background subtraction and filtering isolated detector spikes, we fitted the calibration star separately in each filter and visit. The robust fit used spatially filtered images at radii of 7.5–42 pixels and bounded each flux ratio to the published one-sigma interval in table 1 of Debes et al. The calibrated PSF was shifted by less than 0.2 pixel and subtracted from the original intensity plane. The applied shifts and scales are in fits.json. The FITS CD matrices place the residuals on a common sky grid about an estimated occulted centre.

The aligned rolls receive a normalized 0.53 px Gaussian, outlier masking and relative band normalization. The combined image uses a robust mean around the median with initial weights of 41%, 30%, 4% and 25% in wavelength order. F204M has especially noisy residuals with a single calibration frame. The warm palette encodes brightness across the four bands. A global radius-to-the-power-2.12 factor and linear stretch with soft highlights reveal the outer disk. The radius factor is monotonic. No annular template or radial profile was added to the image.

Each filter layer preserves the corresponding stretched residual. Its mask stores 0, 100 or 200 for zero, one or two rolls contributing support. A separate white occultation mask covers the central 6.75-pixel radius. The primary already leaves 93 unavailable positions outside the central mask black, primarily along the detector edge. The stricter both-rolls control blacks out positions without all four measurements in both visits. rolls.png compares the two visits independently using their four-band medians. A short lower-right streak, small dark flecks and mottling include diffraction and detector residuals. Use calibrated source data for flux measurements.

