# ESO 576-69

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [eso-576-69-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/eso-576-69-hubble-layers.zip) (36 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Hubble WFPC2 · 2,116 × 1,922 px · 16-bit RGB · 0.04554 arcsec per output pixel

A bright elongated core crosses a ring of bluer knots. A narrow, diffuse extension leads toward the compact source at the top. The central target falls on a Wide Field detector, whose sampling is coarser than the Planetary Camera grid used for this composite.

## Observations and processing

NASA/ESA Hubble WFPC2 programme 10925, visit 02, 16 April 2007, from MAST at STScI. FITS headers identify the field as ESO-1327--2041. We matched 281 compact sources to [ESA/Hubble image potw1321a](https://esahubble.org/images/potw1321a/) to check the identification and framing. Credit ESA/Hubble and NASA, with acknowledgement to Luca Limatola.

Exposure times were 2,400 s in F450W, 4,200 s in F675W and 2,400 s in F791W. We mapped the drizzled measurements onto a common grid, fitted the two outer bands to F675W using compact sources, and independently scaled the three bands. The median registration residual was about 0.70 output pixels. F450W provides blue, F675W green and F791W red, with a colour blend to soften the transitions between bands.

The upper-right Planetary Camera corner has a different background level and noise pattern. We measured its local background separately, including median offsets across rows and columns. In that corner the display smooths the noisier blue continuum and uses the other bands to reduce blue readout noise in faint areas. Some variation between detectors remains. Neighbouring measurements support the 53 positions without complete three-band coverage. Those positions are black in the control.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_387_388_401.py 388 --stage --force --prepare --level --render --export
