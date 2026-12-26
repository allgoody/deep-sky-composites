# IC 2184

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-2184-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.34.0/ic-2184-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

The two galaxies make a V across the middle of this 92.2 arcsecond field. Blue and violet knots trace regions bright in ultraviolet light. The warmer bar, faint tidal material and small galaxies behind the pair are most evident at longer wavelengths.

## Observations

Four calibrated HST/WFPC2 drizzle products from MAST total 827,784,000 bytes. File identities and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

- Programme 6870, PI John Trauger, 15 October 1996. F555W 1100 s and F814W 1200 s. The additional F814W visit covers the lower corners missed by the later observation.
- Programme 8645, PI Rogier Windhorst, 19 August 2000. F300W 1500 s and F814W 260 s.

## Rendering

Run `tools/combine_ic2184_laptop.py --layers` from the workshop with the isolated environment. The script reprojects weighted science arrays at 0.1 arcsecond per pixel, with north 40.72 degrees left of vertical. Registration on the central galaxies gave agreement within 0.1 pixel for the 1996 pair. The later UV and infrared samples needed residual offsets of (−5.06, +0.84) and (−1.77, +0.26) pixels on this grid. We trimmed the outer detector edges to 922 × 922 pixels.

The display uses separate chip backgrounds and local interpolation over narrow detector joins. F814W blends the two visits with the longer exposure dominant. F555W and F814W set brightness and broad colour. UV adjusts the blue and violet hues within its footprint. Mild smoothing in the shadows, isolated spike rejection, an inverse hyperbolic sine stretch and a soft highlight rolloff preserve the bright knots.

`hubble/out/` contains the 16-bit RGB master, preview, three 16-bit display layers and three binary masks. White indicates measured support before display interpolation and spike rejection. F300W covers 78.6%, F555W 99.3% and combined F814W 99.98%. The lower corners use optical and near-infrared colour only.

## Review

The [ESA/Hubble image](https://esahubble.org/images/potw1306a/) shows a slightly wider field and more colour in faint sources. The upper right chip has a little more background grain. For a 4K composition keep this small image inset. At 1.5× and 2× the blue knots at (393, 444) and (570, 475) remain distinct but fine detail softens. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
