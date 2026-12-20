# RX J2129

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [rx-j2129-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/rx-j2129-webb-layers.zip) (131 MB). Each grayscale layer shows one stretched filter on the master image grid.

NIRCam on the James Webb Space Telescope imaged the field on 6 October 2022 UTC. The 4377 x 3501 master covers the full [ESA/Webb reference potm2302a](https://esawebb.org/images/potm2302a/). Our image uses only the six calibrated science arrays. The comparison provided framing and colour guidance. No AI processing was used.

## Observations

Programme 2767, observation 002, target 001. The MAST/STScI archive products and their FITS headers were checked on 20 December 2026. All six are broad infrared bands measuring continuum and any emission within their passbands. A feature's colour depends on its spectrum, redshift and the display stretch.

| Filter | Approximate wavelength | Display | MAST file |
| --- | ---: | --- | --- |
| F115W | 1.15 microns | Blue | `jw02767-o002_t001_nircam_clear-f115w_i2d.fits` |
| F150W | 1.50 microns | Blue | `jw02767-o002_t001_nircam_clear-f150w_i2d.fits` |
| F200W | 2.00 microns | Green | `jw02767-o002_t001_nircam_clear-f200w_i2d.fits` |
| F277W | 2.77 microns | Green | `jw02767-o002_t001_nircam_clear-f277w_i2d.fits` |
| F356W | 3.56 microns | Red | `jw02767-o002_t001_nircam_clear-f356w_i2d.fits` |
| F444W | 4.44 microns | Red | `jw02767-o002_t001_nircam_clear-f444w_i2d.fits` |

## Processing

Place the six files in `objects/rx-j2129/webb/src-images/` and run `python -I tools/combine_rx_j2129.py --layers` with Astropy, NumPy and OpenCV installed. The script maps the images using FITS world coordinates, checks the registration model against each grid, and uses the weight maps to identify invalid samples. Isolated holes are interpolated within their own band. The long wavelengths have coarser native sampling than the F200W grid. Processing cannot recover detail below that resolution.

The short-channel sky correction estimates broad offsets using low-signal areas and the diffuse light distribution in F277W. A column correction reduces narrow vertical readout bands in the three short channels. Mild smoothing precedes a separate inverse hyperbolic sine stretch per filter and smooth compression of the brightest sources. The six 16-bit grayscale layers are registered to the 8-bit RGB master, with the same blue, green and red filter pairings as the reference. These are display products. Use the original FITS data for flux measurements.

## Viewing notes

The [annotated release](https://esawebb.org/images/potm2302b/) marks three images of the same background host near (3320, 800), (3260, 1410) and (3090, 1620), measured from the top left. The central example contains the labelled supernova in the reference. The three host images are seen at different source times. A 3840 x 2160 frame allows about 1.14x travel at native scale or 1.7x briefly at the 1.5x display limit. The brightest galaxy sits near (3140, 1310). Compared with the published view, subtle sky variations, faint vertical bands and a diagonal diffraction trace toward the right remain. The brightest knots are softer at full size.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 2767 (PI Patrick Kelly), from MAST/STScI. Processing: Mind Margins.
