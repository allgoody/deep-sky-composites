# MACS J1423

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [macs-j1423-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/macs-j1423-webb-layers.zip) (167 MB). Each grayscale layer shows one stretched filter on the master image grid.

NIRCam on the James Webb Space Telescope imaged the field on 26 February 2023 UTC. The 4657 x 4624 master covers the full [ESA/Webb reference weic2429a](https://esawebb.org/images/weic2429a/). Our image uses only the six calibrated science arrays. The comparison provided framing and colour guidance. No AI processing was used.

## Observations

Programme 1208, observation 010, target 005. The MAST/STScI archive products and their FITS headers were checked on 20 December 2026. All six are broad infrared bands measuring continuum and any emission within their passbands. A feature's colour depends on its spectrum, redshift and the display stretch.

| Filter | Approximate wavelength | Display | MAST file |
| --- | ---: | --- | --- |
| F115W | 1.15 microns | Blue | `jw01208-o010_t005_nircam_clear-f115w_i2d.fits` |
| F150W | 1.50 microns | Blue | `jw01208-o010_t005_nircam_clear-f150w_i2d.fits` |
| F200W | 2.00 microns | Green | `jw01208-o010_t005_nircam_clear-f200w_i2d.fits` |
| F277W | 2.77 microns | Green | `jw01208-o010_t005_nircam_clear-f277w_i2d.fits` |
| F356W | 3.56 microns | Red | `jw01208-o010_t005_nircam_clear-f356w_i2d.fits` |
| F444W | 4.44 microns | Red | `jw01208-o010_t005_nircam_clear-f444w_i2d.fits` |

## Processing

Place the six files in `objects/macs-j1423/webb/src-images/` and run `python -I tools/combine_macs_j1423.py --layers` with Astropy, NumPy and OpenCV installed. The script maps the images using FITS world coordinates, checks the registration model against each grid, and uses the weight maps to identify invalid samples. Isolated holes are interpolated within their own band. The long wavelengths have coarser native sampling than the F200W grid. Processing cannot recover detail below that resolution.

The short-channel sky correction estimates broad offsets using low-signal areas and the diffuse light distribution in F277W. Two diffraction spikes cross the field from a star outside the right edge. Each filter uses its own locally estimated spike profile to subtract the scattered light. Mild smoothing precedes a separate inverse hyperbolic sine stretch per filter and smooth compression of the brightest sources. The six 16-bit grayscale layers are registered to the 8-bit RGB master, with the same blue, green and red filter pairings as the reference. These are display products. Use the original FITS data for flux measurements.

## Viewing notes

Follow the red arc from (1470, 1950) toward (1950, 1530), then the large bright central galaxy around (2120, 2160). Coordinates start at the upper left. A 3840 x 2160 frame allows about 1.21x travel at native scale or 1.8x briefly at the 1.5x display limit. Compared with the published view, the faintest sources differ in colour, the cluster glow is somewhat warmer and slight residual diffraction traces may be seen near the right edge.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 1208 (PI Chris J. Willott), from MAST/STScI. Processing: Mind Margins.
