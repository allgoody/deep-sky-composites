# Westerlund 1 · cluster core

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [westerlund-1-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/westerlund-1-webb-layers.zip) (86 MB). Each grayscale layer shows one stretched filter on the master image grid.

The central field spans 4.40 × 2.48 arcminutes around RA 16h 47m 01.74s, Dec −45° 50′ 59.1″ (ICRS). The 4200 × 2362 RGB master `webb-5-filters.png` samples 0.06291 arcsec per pixel. North points toward the upper left, 75.66° counterclockwise from vertical.

## Observations

James Webb Space Telescope, NIRCam, programme 1905, observation 001, target 001. The MAST mosaic headers give 31 March to 5 April 2023 UTC. These are calibrated Stage 3 science mosaics. All five files use the pattern `jw01905-o001_t001_nircam_<optics>_i2d.fits`. The short-wave mosaics have an uncovered detector gap through the cluster core. This composition therefore uses only the five long-wave observations.

| Filter | Optics in filename | Recorded signal | Display |
|---|---|---|---|
| F277W | clear-f277w | Broad 2.77 µm emission | Blue-cyan |
| F323N | f322w2-f323n | Molecular hydrogen band and continuum | Green-cyan |
| F405N | f405n-f444w | Hydrogen Br α and continuum | Orange-red |
| F444W | clear-f444w | Stars and warm dust at 4.4 µm | Red |
| F466N | f444w-f466n | CO band and continuum | Red |

## Reproduction and limits

From the workshop root, run `python -I tools/combine_westerlund_1.py --layers` with NumPy, OpenCV and Astropy installed. Place the FITS files in `objects/westerlund-1/webb/src-images/`. Use `--reuse` only with unchanged inputs and geometry. The master and five 16-bit greyscale display layers share the native long-wave scale.

The script registers each SCI plane using its celestial coordinates and assigns each filter a fixed display colour. A shared asinh stretch compresses the brightest stars. Smoothing affects chroma only. Saturated cores and rejected samples are interpolated from surrounding pixels in each individual filter. We reduce displaced instrumental reflections by estimating a local background in that same band. Faint reflection residuals and irregularities in saturated stellar centres remain. We cropped the bottom edge to exclude a severely saturated star. Bright saturated cores are displayed as clipped highlights. The colours are representative, and the narrow bands still contain stellar continuum. These display images are unsuitable for photometry.

Compared with [ESA/Webb’s Westerlund 1 image](https://esawebb.org/images/potm2409a/) using the corresponding central crop. The official image includes six additional short-wave bands and a wider field. The reference supplied no pixels to the composite. Our rendering has a darker background around the bright stars and slightly stronger contrast along the diffraction spikes. The spikes are optical effects.

For 4K UHD, frame the central stars at (2020, 1430) and move toward the red filament at (1775, 600). The bright star at (1570, 1455) is a useful anchor. Coordinates start at the upper left. Limit a width-filling shot to 1.09×.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 1905 (PI Mario Giuseppe Guarcello), from MAST/STScI. Processing: Mind Margins.
