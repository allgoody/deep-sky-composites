# Hubble’s Variable Nebula (NGC 2261) — R Mon and the inner fan

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hubbles-variable-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.38.0/hubbles-variable-nebula-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. This is a close-up of the inner fan. Polarizer angles provide approximate relative intensities. The central star remains saturated in two filters. Reference comparisons stay private.

This close-up covers 43 × 38.4 arcseconds at the native WF scale of 0.1 arcsecond per pixel. The wider fan falls beyond the region with all three analyzer orientations. The locator shows this field on the full published reference. In the comparison the independent rendering is on the left and the published crop is on the right.

## Observations

HST WFPC2 program 5574, RMON, visit 04 on 5 February 1995. All 12 exposures began between 07:57 and 11:04 UTC at PA_V3 near 255.25 degrees. Each used the fixed POLQ polarizer. We kept each pointing separate to estimate total intensity independently in each spectral filter.

The [MAST archive](https://mast.stsci.edu/) roots have the form u2m7040Xt. Values of X appear below in WF2, WF3, WF4 order. The ledger lists SHA-256 digests of the 12 calibrated C0M images, 12 matching C1M quality files and two calibration tables.

- F555W, blue, 300 s per angle, X = 1, 5, 9.
- F675W, green, 300 s per angle, X = 2, 6, a. Matched 6 s exposures use 3, 7, b.
- F814W, red, 400 s per angle, X = 4, 8, c.

## Intensity estimate and limits

[Biretta and McMaster, WFPC2 ISR 97-11](https://citeseerx.ist.psu.edu/document?doi=f9eefac32f80c94fcd627d8bda515728aa64aab2&repid=rep1&type=pdf#page=39) works through these same three F555W images in section 6.2 and Table 12. See also the [STScI instrument handbook](https://www.stsci.edu/instruments/wfpc2/Wfpc2_hand6/ch3_opticalfilters6.html) and [data handbook](https://www.stsci.edu/documents/dhb/web/c32_wfpc2dataanal.fm3.html).

Counts receive the preliminary Table 10 chip factors 0.992, 0.989 and 1.001. As in the extended-source example we omit a further point-source CTE correction. The normalized F555W intensity coefficients are proportional to 1.375, 0.098 and 1.375. The other bands use an approximate extension of the model at 6758 and 8125 angstroms. It uses Tables 3 and 4 for the 250 angstrom MgF2-coated aluminium mirror at 47 degrees and the [STScI parallel](https://ssb.stsci.edu/trds/comp/wfpc2/wfpc2_polq_par_004_syn.fits) and [perpendicular](https://ssb.stsci.edu/trds/comp/wfpc2/wfpc2_polq_perp_004_syn.fits) POLQ throughputs.

The middle weight is the mirror diattenuation divided by polarizer efficiency. The orthogonal outer analyzers split the remaining weight equally. The model reproduces the normalized F555W example within 0.0001 at 5398 angstroms. The estimated WF2, WF3, WF4 weights are (0.4731, 0.0538, 0.4731) in F675W and (0.2460, 0.5079, 0.2460) in F814W. Strong polarizer leakage in F814W makes its weights particularly sensitive to wavelength. This relative Stokes I estimate is for display. Absolute photometry and quantitative polarimetry require further calibration and bandpass integration.

## Registration, repairs and display

The script uses distortion-aware WCS and refines shifts from the nebular structure. The bright unsaturated star on the right agrees to within half a pixel across all nine long frames. After correction for narrow flagged columns, the joint footprint has 178,494 pixels. The 430 × 384 crop keeps 165,120 (92.5%) and excludes uneven edges. North lies about 29.5 degrees right of vertical.

Narrow detector defects, isolated cosmic-ray candidates and saturation trails outside the core receive local interpolation within the same exposure. For F675W short frames scaled by 50 replace long counts within nine pixels of R Mon and taper to the long data by 15 pixels. F555W and F814W lack equivalent short frames. Their innermost pixels remain saturated and the central white peak is unreliable. No filter supplies another’s missing signal. Residual small defects and faint diffraction structure may remain.

The three grayscale 16-bit layers include isolated outlier filtering, mild smoothing and independent nonlinear stretches. The RGB16 master also receives mild colour separation and local contrast. Reproduce in the workshop environment with tools/fetch_rmon79.py, tools/rmon79_cal.py and tools/combine_rmon79_laptop.py. The official image supplies only the comparison crop and locator.

## Reference and credit

[NASA release and spectral assignments](https://science.nasa.gov/asset/hubble/hubbles-variable-nebula-ngc-2261/) and [ESA/Hubble opo9935c](https://esahubble.org/images/opo9935c/). Published reference credit goes to NASA/ESA and The Hubble Heritage Team (AURA/STScI).
