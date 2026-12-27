# Oph 163131

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [oph-163131-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/oph-163131-webb-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums and processing notes.

Two bright lobes of scattered light flank a dust lane in this nearly edge-on disc. The redder emission around the lobes includes the broad instrumental response of Webb at long wavelengths. The 888 × 526 display covers 27.35 × 16.20 arcseconds. The sampling is 0.0308 arcsecond per pixel, near NIRCam’s short-wave scale. Hubble and the longer infrared bands have coarser native sampling.

## Seven measured bands

* NASA/ESA Hubble ACS/WFC, programme 12514 visit 19, 4 March 2012. F606W (1,320 s) and F814W (800 s) supply optical colour and fine structure.
* NASA/ESA/CSA Webb, programme 2562, 7 March 2023. NIRCam observation 007 supplies F200W and F444W. MIRI observation 008 supplies F770W, F1280W and F2100W.

The exposures came from the [Mikulski Archive for Space Telescopes](https://mast.stsci.edu/). The Webb source directory and its Hubble supplement each carry product names and SHA-256 checksums. Rebuild with `python -I tools/combine_oph163131_laptop.py --stage --export` from the workshop root.

## Registration and colour

The script rotates the field so celestial north points 41.1° left of up. It resamples science values with their positive weights. The final crop omits the unsupported F200W corner and has support in all seven bands throughout. NIRCam F200W sets the registration. Residual shifts for the other Webb filters are at most four pixels per axis.

The Hubble epoch precedes Webb by eleven years. The field stars need a shift of about 1.5 pixels right and 0.4 down, while the disc needs 7.5 right and 3.1 down. A smooth local transition around the disc reconciles those offsets. Remaining fringes at stars can reflect their own motion and differences in the telescope responses. This display registration is unsuitable for astrometry.

Corner medians reduce sky slopes in four infrared bands. Band-specific noise smoothing and asinh stretches retain the dark lane. Optical and short infrared light contribute blue and cyan. F444W bridges green and red. MIRI supplies most of the extended red light. The sharper bands receive greater weight for the brightness of the bright lobes. Mild local contrast adjustment precedes a soft highlight rolloff. The grayscale layers have individual display stretches, with some peak samples at white. No RGB channel reaches full scale.

## Comparison

[ESA/Webb potm2603b](https://esawebb.org/images/potm2603b/) additionally uses ALMA millimetre observations. The yellow dust rings in that image are outside this seven-band reconstruction. The comparison crop and locator use the published image for context only. No reference pixels enter the master.

Reference credit — ESA/Webb, NASA & CSA, ESA/Hubble, ALMA (ESO/NAOJ/NRAO), M. Villenave. Composite processing by Mind Margins.
