# Neptune and its rings

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [neptune-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/neptune-webb-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The 408 × 272 px RGB16 master combines four JWST NIRCam mosaics from programme 2739, observation 004, on 12 July 2022. F140M and F300M began at 06:28 UTC. F210M and F460M began at 06:52 UTC. The grid retains the short-wave scale of 0.03075 arcsec per pixel. The long-wave channels began at roughly twice this pixel spacing. The display rotates and reverses the array orientation to match the published sky view. It fits the illuminated limb in the short bands and F460M, and uses the long-wave centre for F300M where the bright clouds skew the outline.

A weighted resampling and light smoothing reduce noise. The short wavelengths contribute mainly blue and green, the longer bands mainly red. The arc-sinh curves, local contrast and highlight compression are for display. Saturation, cloud motion and differing observation times can affect colour. The masks flag a total of 25 positions with inadequate sampling in one band. The display estimates those values from neighbours in that band. The layers mark the missing data black and measured-only.png blacks out the union.

The moving-target mosaics suppress fast moving points and streak the background near the right edge. The separate 408 × 272 px single-F210M.png shows the compact sources at one epoch, including several consistent with moons in the published comparison. That exposure began at 07:01:21 UTC. The greyscale diagnostic subtracts detector row medians away from the rings and uses mild smoothing and a nonlinear stretch. The companion mask marks 138 excluded positions. No pixels from this frame were added to the four-band master. Exposure 1 fell near the detector edge and was excluded. Exposure 3 supplied the diagnostic. Individual sources have not been independently identified.

Restore the four calibrated mosaics according to webb/src-images/inputs-sha256.json and provenance.json. The diagnostic requires the additional calibrated file in webb/src-images/moon3. Run `python -I tools/combine_week2_neptune.py --export` from the workshop root with tools/combine_week2_saturn.py present for the shared exporter. Reference [ESA/Webb weic2214c](https://esawebb.org/images/weic2214c/), credit NASA, ESA, CSA, and STScI. The reference contributed no science pixels.
