# UGC 7408 (DDO 88)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ugc-7408-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/ugc-7408-hubble-layers.zip) (60 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

Hubble WFC3/UVIS and ACS/WFC · 2,240 × 1,712 px · 16-bit RGB · 0.03962 arcsec per output pixel

This 88.75 × 67.83 arcsecond crop resolves the star-forming knots of the dwarf galaxy and part of the surrounding diffuse disc. North is 26.47° clockwise from up.

## Observations and processing

NASA/ESA Hubble observations from MAST at STScI span three programmes.

- ACS programme 12546 (R. Tully), visit 85, 22 June 2012. F606W and F814W each contribute 900 s.
- WFC3 programme 13364 (Daniela Calzetti), visit 48, 16 October 2013. F275W contributes 2,376 s, F336W 1,116 s and F438W 962 s.
- WFC3 programme 13773 (Rupali Chandar), visit 24, 10 October 2015. F657N contributes 1,545 s.

The image uses the WFC3 sampling. The ACS images have slightly coarser native pixels. We refined the header registration against F438W using 117–714 matched compact sources per band. Median separations after alignment range from 0.33 to 0.38 pixels. The selected rectangle avoids the detector margins and has measurements in all six filters throughout.

F275W, F336W and F438W supply the blue component, F606W provides much of the visual intensity and F814W carries warmer stellar colours. A smoothed excess in F657N over F606W adds touches of pink near line-emitting regions. The colour mapping is illustrative and cannot establish emission fluxes. The display suppresses 22 isolated single-band outlier pixels and softens noise at low intensity. The crowded stellar field retains some fine grain.

The [SDSS DR18 optical comparison](https://skyserver.sdss.org/dr18/SkyServerWS/ImgCutout/getjpeg?ra=185.3125416667&dec=45.8115&scale=0.25&width=800&height=800) comes from the [Sloan Digital Sky Survey](https://www.sdss.org/collaboration/credits/). A fit to 28 compact sources matches the survey image to the Hubble field. For reproduction, restore both ACS files, the F657N file and provenance.json under hubble/src-images/supplement.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_372_405_420.py 420 --stage --force --prepare --level --render --export
