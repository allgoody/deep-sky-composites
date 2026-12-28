# NGC 7793

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-7793-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.79.0/ngc-7793-hubble-layers.zip) (227 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. The six-filter image includes F657N.

Hubble WFC3/UVIS · **3768 × 3768 px** · 16-bit RGB · 0.03962 arcsec per pixel

The inner spiral breaks up into groups of young stars around the bright nucleus. This field covers the central pointing NGC7793-2. We trimmed 16 pixels from each side of the initial field to avoid a detector corner lacking narrowband coverage. The ground-based comparison also includes a dedicated H-alpha image, while the Hubble composite uses F657N to highlight line emission. North lies 44.82° left of vertical.

## Observations

NASA/ESA Hubble, LEGUS programme 13364 visit 45 (D. Calzetti), via MAST at STScI.  Also used [GO 13773](https://www.stsci.edu/hst-program-info/program/?program=13773) (R. Chandar), visit 22 for F657N. The drizzled exposures are F275W 2349 s, F336W 1101 s, F438W 947 s, F555W 1125 s, F657N 1545 s, F814W 971 s.

The [comparison image](https://www.eso.org/public/images/eso0914b/) is credited to [ESO, VLT/FORS](https://www.eso.org/public/images/eso0914b/). A fit to 128 compact detections places the comparison image on the matching Hubble field. No comparison pixels enter the composite.

## Processing

Each image is projected at the drizzled WFC3 scale with weights for valid pixels. We register compact sources to F555W, applying a residual similarity transform only when it improves alignment. Median positional residuals across the other filters span 0.05–0.15 pixel. We subtract display offsets and normalise each channel by the 99th percentile of the smoothed signal. The field can contain extended galaxy light throughout, so these offsets are unsuitable for sky photometry.

Blue combines the ultraviolet and blue filters with optical luminance. F555W contributes most of green, and F814W supplies most of red. Pink accents use the smoothed F657N band after a partial continuum subtraction from scaled F555W. This is a relative display proxy for H-alpha and neighbouring lines, unsuitable for flux measurements. An inverse hyperbolic sine stretch, selective smoothing and local contrast preserve the bright stars and diffuse light. Isolated positive spikes without cross-band support are suppressed in the display. These corrections may also affect individual compact sources. Small residual detector and low-weight artefacts may remain.

The display uses local same-filter averages at the 2 positions with incomplete coverage. The control image marks these positions in black. The measured-only control omits outlier correction. Individual grayscale layers show the registered channels before cosmetic corrections. White marks unsupported positions and outliers in their corresponding masks.

## Reproduction

The workshop hubble/out folder records source URLs and checksums in inputs.json, the display offsets and scaling in levels.json, and the alignment and comparison transforms in registration.json. Restore the five LEGUS FITS inputs, prefetch-provenance.json and official.jpg under hubble/src-images. Restore F657N and provenance.json under hubble/src-images/supplement. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_398_407_417.py 417 --export
