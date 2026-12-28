# IC 559

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ic-559-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.79.0/ic-559-hubble-layers.zip) (54 MB). 5 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes an IC 559 comparison close-up with [Hubble potw1436a](https://esahubble.org/images/potw1436a/). Credit to ESA/Hubble, NASA, D. Calzetti (UMass) and the LEGUS Team.

Hubble WFC3/UVIS · **2270 × 1752 px** · 16-bit RGB · 0.03962 arcsec per pixel

Blue knots are embedded in diffuse stellar light. A tight crop keeps the dwarf galaxy and nearby background sources while excluding the long flare from a bright foreground star. North lies 41.59° left of vertical.

## Observations

NASA/ESA Hubble, LEGUS programme 13364 visit 21 (D. Calzetti), via MAST at STScI.  The drizzled exposures are F275W 2361 s, F336W 1110 s, F438W 956 s, F555W 1134 s, F814W 980 s.

The [comparison image](https://www.legacysurvey.org/viewer/jpeg-cutout?ra=146.182875&dec=9.615&pixscale=0.262&size=1050&layer=ls-dr10) is credited to [DESI Legacy Imaging Surveys DR10](https://www.legacysurvey.org/acknowledgment/). A fit to 185 compact detections places the comparison image on the matching Hubble field. No comparison pixels enter the composite. The additional close-up (3384 × 1631 px) shows our matching region at left and the [Hubble release potw1436a](https://esahubble.org/images/potw1436a/) rotated 180° at right. A fit to 103 matched sources registers this pair. Credit to ESA/Hubble, NASA, D. Calzetti (UMass) and the LEGUS Team.

## Processing

Each image is projected at the drizzled WFC3 scale with weights for valid pixels. We register compact sources to F555W, applying a residual similarity transform only when it improves alignment. Median positional residuals across the other filters span 0.37–0.39 pixel. We subtract display offsets and normalise each channel by the 99th percentile of the smoothed signal. The field can contain extended galaxy light throughout, so these offsets are unsuitable for sky photometry.

Blue combines the ultraviolet and blue filters with optical luminance. F555W contributes most of green, and F814W supplies most of red. An inverse hyperbolic sine stretch, selective smoothing and local contrast preserve the bright stars and diffuse light. Isolated positive spikes without cross-band support are suppressed in the display. These corrections may also affect individual compact sources. Small residual detector and low-weight artefacts may remain.

All filters have support at every position in the delivered field. The measured-only control omits outlier correction. Individual grayscale layers show the registered channels before cosmetic corrections. White marks unsupported positions and outliers in their corresponding masks.

## Reproduction

The workshop hubble/out folder records source URLs and checksums in inputs.json, the display offsets and scaling in levels.json, and the alignment and comparison transforms in registration.json. Restore the five LEGUS FITS inputs, prefetch-provenance.json and official.jpg under hubble/src-images. Place the original potw1436a JPEG in hubble/src-images as potw1436a.jpg for the comparison close-up. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_398_407_417.py 407 --export
