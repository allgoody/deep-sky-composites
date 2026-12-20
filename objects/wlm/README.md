# Wolf–Lundmark–Melotte (WLM) · Webb NIRCam

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [wlm-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/wlm-webb-layers.zip) (26 MB). Each grayscale layer shows one stretched filter on the master image grid.

Individual stars in the dwarf galaxy fill the field. Behind them a barred spiral and a nearly edge-on galaxy give a sense of the depth of the view.

**Master** — `webb-4-filters.png`, 1920 × 1960 pixels, RGB at 16 bits per channel. Each file in `layers/` is a registered 16-bit greyscale display stretch, before colour mixing. `preview.jpg` is a reduced proof.

## Framing and processing

The WHT maps show a cross with no coverage in F090W and F150W. This image uses a single continuous short-wave detector field corresponding to the top left of [ESA/Webb WLMb](https://esawebb.org/images/WLMb/). It keeps the four colours without filling across a detector gap. The other three quadrants and the bright star near the top of the full release lie outside this crop. The sky is slightly darker and the spiral arms a little warmer than in the release. Reference credit goes to NASA, ESA, CSA, STScI, K. McQuinn (Rutgers University) and A. Pagan (STScI).

The native F150W grid runs from zero-based FITS array pixel (5706, 4294) towards increasing column and decreasing row. North points left and slightly down. Each pixel covers 0.03123 arcsec, about 60 × 61 arcsec overall. The other rectified SCI planes are registered using their celestial WCS. Only isolated unsupported samples can be interpolated within their own band. Mild Gaussian smoothing of the two sharpest bands (0.65 and 0.42 pixels) reduces coloured star rims. The longer wavelength images remain softer. Each band has a sixth-percentile sky level and an independent inverse hyperbolic sine stretch. A saturation adjustment favours brighter sources. Some stellar cores reach display white. No AI processing, synthetic detail or enlargement of the master.

## Programme 1334 · PI Daniel R. Weisz

| Band | Colour | Observation date (UTC) | MAST product |
| --- | --- | --- | --- |
| F090W | Blue | 2022-07-23 | `jw01334-o005_t002_nircam_clear-f090w_i2d.fits` |
| F150W | Cyan | 2022-07-24 | `jw01334-o005_t002_nircam_clear-f150w_i2d.fits` |
| F250M | Yellow | 2022-07-24 | `jw01334-o005_t002_nircam_clear-f250m_i2d.fits` |
| F430M | Red | 2022-07-23 | `jw01334-o005_t002_nircam_clear-f430m_i2d.fits` |

Place the files in `objects/wlm/webb/src-images/` and run `python -I tools/combine_wlm.py --layers` with NumPy, OpenCV and Astropy installed.

## Viewing

Use an inset or a two-image layout for 4K. A held 1.25× display scale gives 2400 pixels across the image. Keep 1.5× for brief moves. Follow the diagonal from the spiral near (300, 740) to the edge-on disc at (1490, 1470), passing the double galaxy at (845, 720). Coordinates start at the upper left.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 1334 (PI Daniel R. Weisz), from MAST/STScI. Processing: Mind Margins.
