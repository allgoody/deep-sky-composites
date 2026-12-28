# UGC 5497

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ugc-5497-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/ugc-5497-hubble-layers.zip) (41 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC · 2,728 × 1,848 px · 16-bit RGB · 0.05 arcsec per output pixel

A dense cloud of resolved stars fills the centre of the field. The bright foreground star at right shows prominent diffraction spikes.

## Observations and processing

NASA/ESA Hubble ACS/WFC observations from MAST at STScI. Programme 11584 (K. Chiboucas), visit 05, targeted D1012+64 on 30 December 2009. The F606W exposure was 1,250 s and the F814W exposure 1,160 s. We matched 843 compact sources to [ESA/Hubble image potw1224a](https://esahubble.org/images/potw1224a/) to check the field and framing. Credit ESA/Hubble and NASA.

FITS sky coordinates and 637 stellar matches aligned F606W to F814W with a median residual of 0.38 pixels. F606W contributes blue and F814W red, with a weighted blend for green. The display uses an inverse hyperbolic sine stretch, stronger contrast for resolved stars and mild colour smoothing. It limits isolated detector spikes with checks against the other exposure.

Charge overflow from the bright star affects both bands. In the display, we reduced excess column brightness outside the innermost 29 pixels using adjacent measurements and the other band where useful. The outlier masks include these positions. Saturation and diffraction spikes remain and the stellar core cannot be measured from this image. A narrow lower strip with reduced exposure and numerous residual cosmic rays was cropped. Both bands cover the entire retained field. The control retains the original saturation trails.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_387_388_401.py 401 --stage --force --prepare --level --render --export
