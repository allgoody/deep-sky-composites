# H-ATLAS J142935.3−002836

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (keck-hubble):** [h-atlas-j142935-3-002836-keck-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.63.0/h-atlas-j142935-3-002836-keck-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes the Hubble context, unenhanced control and Keck registration records. Includes source identifiers, checksums, masks and processing notes.

A foreground spiral bends light from two more distant merging galaxies into a ring. The bright knot left of centre and the uneven arc below the lens appear independently in Keck H and Ks. The RGB16 master is **144 × 144 px**, about 5.72 arcseconds across at the nominal NIRC2 wide-camera sampling of 0.039686 arcseconds per pixel. North is 9.9° left of vertical. The [ESA/Hubble comparison heic1417a](https://esahubble.org/images/heic1417a/) is credited to NASA/ESA/ESO/W. M. Keck Observatory. Its pixels were never used in the composite.

## Observations

- Blue uses Hubble WFC3/IR F110W, programme 12488 visit 34, PI M. Negrello, 28 December 2011. The input mosaic has 0.128 arcseconds per pixel. Resampling to the Keck grid does not add Hubble detail.
- Green and red use Keck II NIRC2 H and Ks, programme 2012A_U034N2L, PI A. Cooray, 4 February 2012 UT. The field name G15v2.19, pointing, date, rotation, exposure times and two filters agree with [Messias et al. 2014, section 2.4](https://www.almaobservatory.org/wp-content/uploads/2017/06/140826_ALMA_atlas.pdf#page=3). This independent reduction uses a smaller, consistently covered subset of exposures.
- The separate 1,420 × 1,375 px Hubble context from the earlier reduction is north up. It also uses F105W and F160W from programme 13399 in February 2014. Those filters do not enter the new ring image. Its context coverage map encodes the number of supported filters from zero to three as 0, 85, 170 and 255.

## Processing

Each Keck band uses nine matched darks and nine lamp-on and nine lamp-off flats. Subtract the median dark, divide by the normalized difference of flat stacks and exclude unstable or low-response samples. Fit sky offsets by row, column and a local quadratic surface, masking the lens. Opposite dither positions overlap the galaxy, so subtracting one dither from another would erase some of the arc.

A field star anchors initial shifts. Reject frames with the target close to the detector edge, a missing guide source in the registration window or poor concentration. Refine translations against the lens structure in a median Ks stack. The selected frames are n0341–n0350 in Ks (10 × 80 s) and n0351–n0359 in H (9 × 120 s). Combine with weights based on the star's central concentration and reject large sample deviations. Every pixel has at least four accepted Ks and five H measurements. The two alignment logs record selection and residual translation. Align Hubble by the compact knot and the local WCS scale and roll. This small-field registration does not correct full-camera geometric distortion.

The three grayscale layers show sky-subtracted signals with a nonlinear stretch. H and Ks masks encode accepted exposure counts as fractions of the maximum in each band. White F110W indicates complete support. The unenhanced control retains the same registration with a common display stretch after band normalization. The primary reduces noise in faint regions, boosts local contrast and compresses bright highlights. Differences in resolution, sky subtraction and exposure date may leave colour fringes and faint background texture. Treat the image as a visual interpretation only. Pixel spacing is finer than the optical resolution.

Reproduce with `tools/combine_week2_keck251.py --prepare --export` from the workshop root. The provenance and SHA-256 ledgers preserve archive identifiers and rejected exposures. The original Keck files have no FITS CHECKSUM. Checks include file boundaries, header identity, array dimensions and local hashes.

## Acknowledgements

This work used the [Keck Observatory Archive](https://koa.ipac.caltech.edu/applications/KOA/login.html), operated under NASA contract by the W. M. Keck Observatory and the NASA Exoplanet Science Institute. We acknowledge programme PI A. Cooray, the observing team and the cultural significance of Maunakea to Native Hawaiians. Hubble data were retrieved from [MAST](https://mast.stsci.edu/), operated by STScI for NASA and ESA.

## Licence of this image

**The terms of one source are not stated.** This image uses Keck NIRC2 data. The [Keck Observatory Archive](https://koa.ipac.caltech.edu/acknowledge.html) asks for acknowledgement of the archive and the programme PI and names no data licence. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Keck Observatory Archive (KOA), programme 2012A_U034N2L, PI A. Cooray; NASA/ESA Hubble Space Telescope, from MAST/STScI, programme 12488, PI M. Negrello. Processing: Mind Margins.
