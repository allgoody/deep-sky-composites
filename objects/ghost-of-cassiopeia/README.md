# Ghost of Cassiopeia (IC 63)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ghost-of-cassiopeia-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/ghost-of-cassiopeia-hubble-layers.zip) (207 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a control retaining the optical reflections.

A bright rim curves over a veil of dust in this Hubble field. The [ESA/Hubble comparison](https://esahubble.org/images/heic1818a/) is credited to ESA/Hubble and NASA. It served for visual review only.

## Observations

The primary uses five WFC3/UVIS science mosaics from MAST, programme 14186. Visit 01 observed F275W, F336W and F814W on 26 August 2016. Visit 02 observed F475W and F625W on 31 August. The comparison also uses WFC3/IR F110W and F160W. Their common measured footprint covers only 63.09% of the original field. Both infrared bands are omitted from this composite so the same five filters contribute throughout. Some reddened stars consequently look fainter or are absent.

## Field and processing

The 3,926 × 3,837 crop trims low-coverage outer edges. North points 97.9° left of vertical. The grid samples 0.03961 arcsecond per pixel. Stellar centroids confirm the registration from world coordinates to a median residual below 0.12 pixel per band relative to F625W.

F275W, F336W and F475W supply blue. Green emphasizes F475W with contributions from both red filters. F625W and F814W supply red. The display smooths faint signal and colour, lifts measured stellar halos, cools the bright rim and compresses the brightest cores. Diffraction remains visible.

The stretched grayscale layers preserve the registered signals before corrections. In the five missing-data masks, white marks isolated samples with zero exposure weight along the detector join. Counts in wavelength order are 40, 41, 37, 35 and 35 of 15,064,062 samples. The main per-filter masks also include likely particle hits and positive outliers, mostly at the join. RGB rendering uses local same-band medians at those positions. A few faint specks and changes in noise remain.

## Reflection correction

Two adjoining rings near the lower right repeat a pattern visible elsewhere around stars. They are strongest in F814W, weaker in F625W and absent in the bluer images. For display, the primary subtracts a smooth estimate of the positive excess in those two bands relative to local F475W structure. The fit tapers to zero around the pair and protects bright stellar cores. White in the reflection mask identifies the 76,610 affected samples (0.509%). Some residual glow remains. This estimate can alter faint dust contrast and does not restore measured detail. The alternate retains the rings with the same stretch and isolated outlier treatment. Use the science arrays for measurements.
