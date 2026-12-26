# Beta Pictoris · Hubble ACS/HRC · 1 October 2003

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [beta-pictoris-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.38.0/beta-pictoris-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. The sharper view is primary. A gentle alternate, roll check and three coverage masks are included. The black centre is masked. Residual starlight can mimic structure. The ZIP also includes one mask per filter. See the processing notes for the mask values.

**Review image** · A three-colour view of light scattered by the edge-on debris disk, northeast left. The central black circle is an intentional mask. The rays and small coloured knots near the mask, the red flecks and the grain at the frame edges include instrumental residuals. The tilt of the brighter ridge is visible. This reduction alone does not establish a second disk or identify a planet.

## Source and credit

[MAST Hubble archive](https://mast.stsci.edu/) programme 9987, ACS/HRC, aperture HRC-CORON1.8. The 18 pipeline-calibrated, cosmic-ray combined CRJ FITS are itemized with SHA-256 digests in the input ledger. Download URL for each filename is https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/ followed by the filename. The previously proposed ACS/WFC direct images from programme 9861 are excluded.

| Target and visit | F435W · blue | F606W · green | F814W · red |
| --- | --- | --- | --- |
| Beta Pic, 15 and 16, each | 500 + 1959 s | 200 + 2028 s | 500 + 1935 s |
| Alpha Pic, 17, PSF reference | 200 + 450 s | 100 + 400 s | 200 + 400 s |

[HRC distortion calibration q692007bj_idc.fits](https://hst-crds.stsci.edu/unchecked_get/references/hst/q692007bj_idc.fits) as specified in the CRJ headers. SHA-256 098b58aef60a6ceee305cbeb55526063c22a1228b7b7d8e2d9fcdca21d2d9e44.

[Golimowski et al. 2006, AJ 131, 3109](https://doi.org/10.1086/503801) describes the observations. [ESA/Hubble opo0625b](https://esahubble.org/images/opo0625b/) provides the published comparison. Credit to NASA, ESA, D. Golimowski (Johns Hopkins University), D. Ardila (IPAC), J. Krist (JPL), M. Clampin (GSFC), H. Ford (JHU), G. Illingworth (UCO/Lick) and the ACS Science Team. No published image pixels were used to make the composite.

## Independent reduction

Run hubble/out/combine_betapic_laptop.py with the workshop Python using -I. The 908 × 216 RGB16 master at 0.0285 arcsec per pixel spans about 25.9 × 6.2 arcsec. The JPEG preview uses the same dimensions. It will look small on a 4K screen. No enlargement, deconvolution, sharpening, painted features or artificial glow.

- Convert to electrons per second. Substitute shorter stacks at saturated and flagged locations where supported. Median rejection limits isolated detector spikes. Fit the Alpha Pic point-spread function in detector space independently for each filter and roll with robust subpixel shifts, flux scaling and constant background, excluding the central region and disk plane from the fit. See psf-fitting.json.
- Apply the HRC fourth-order geometric correction and header orientation around an approximate occulted centre. Rotate the 29.1° disk axis to horizontal. Combine valid data from the two visits with a normalized Gaussian of sigma 0.42 pixel. A local 1.8-pixel Gaussian supplies isolated missing samples when coverage is too low. The masks encode direct roll coverage as 0, 100 or 200 for zero, one or two measurements. Roughly 0.14% of pixels outside the centre lack direct samples per band. The central 1.54 arcsec radius is excluded in all layers because of spot vignetting and residual saturation.
- For visibility along the entire disk, derive one smooth radial brightness curve using the 89th percentile of F606W in strips near the ridge on both sides. Divide all channels by the same curve at each radius, then apply channel gains and a nonlinear contrast curve with soft highlights. The gentle alternate uses radius to power 1.92, a softer tone curve and sigma 0.93 pixel. These are display stretches. Apparent widths, colours and brightness gradients should not be used for photometry. No time-specific spot flats or PSF deconvolution were applied.

## Checks

F606W detector angles differ by 9.763°. The two separately subtracted visits show the same disk after sky registration in roll-check.jpg. At 6.7 arcsec from the centre the median ridge strips give 4.52 and 4.47 electrons per second per sample, versus 0.33 and 0.33 in offset strips. At ±125 and ±235 pixels along the disk, linear F606W cross-sections span 28–31 pixels above half their peak both before and after the small Gaussian. The high-contrast display narrows these to 14–19 pixels. The published image has a thinner-looking ridge and far stronger colour noise. The alternate and the check pair are included for visual comparison.
