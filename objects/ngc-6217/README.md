# NGC 6217

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6217-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/ngc-6217-hubble-layers.zip) (40 MB). Each grayscale layer shows one stretched filter on the master image grid.

A luminous bar crosses the nucleus and meets two spiral arms. Dark lanes trace the bar. Bright H-alpha knots pick out star-forming regions in the disc. The Hubble ACS/WFC image spans 2631 × 3289 pixels at 0.05 arcsec per pixel, or 131.55 × 164.45 arcseconds. The centre is RA 248.1632500°, Dec +78.1966167°. North lies 0.1° clockwise from up.

## Observations

Programme 11371, PI M. Sirianni. The science headers and archive sizes were checked on 25 December 2026. The eight combined images total 4,476,044,160 bytes. The SHA-256 inventory identifies each input.

| MAST product | Date | Seconds |
|---|---|---:|
| `hst_11371_01_acs_wfc_f435w_ja7z01_drc.fits` | 2009-06-13 | 1000 |
| `hst_11371_01_acs_wfc_f625w_ja7z01_drc.fits` | 2009-06-13 | 770 |
| `hst_11371_03_acs_wfc_f658n_ja7z03_drc.fits` | 2009-07-08 | 1000 |
| `hst_11371_03_acs_wfc_f814w_ja7z03_drc.fits` | 2009-07-08 | 770 |
| `hst_11371_a1_acs_wfc_f435w_ja7za1_drc.fits` | 2009-06-13 | 1000 |
| `hst_11371_a1_acs_wfc_f625w_ja7za1_drc.fits` | 2009-06-13 | 770 |
| `hst_11371_a3_acs_wfc_f658n_ja7za3_drc.fits` | 2009-07-08 | 1000 |
| `hst_11371_a3_acs_wfc_f814w_ja7za3_drc.fits` | 2009-07-08 | 770 |

## Processing

Run from the workshop root with the isolated interpreter.

    ../.venv-composites/Scripts/python.exe -I tools/combine_ngc6217_laptop.py --layers

The original visits 01 and A3 leave a detector gap across an arm and miss part of the outer disc. Visits A1 and 03 supply additional data in the same filters. The script starts from FITS world coordinates, then refines translations, rotation and scale from stellar peaks against visit 01 in F435W. The narrow F658N images use the registered A3 F814W pointing as their reference. Median fit residuals range from 0.079 to 0.329 pixel. The input pairs overlap by 65.3–72.0% and leave no gap in the mosaic.

The input drizzle context maps identify which detector exposures contribute at each position. The script estimates a sky correction for each context from samples outside the galaxy, then measures spatial variation in the background differences across the overlap. Inconsistent positive spikes receive less weight. The mosaic uses same-band data, favouring higher exposure time and tapering the edges of each pointing. Weighted local estimates handle isolated holes. A cross-band neighbourhood check rejects isolated detector events. Smoothing is strongest at low signal.

F435W, F625W and F814W supply blue, middle and red light respectively. The narrow F658N excess after broadband subtraction highlights emission in pink. A nonlinear stretch and local contrast bring out the spiral arms while compressing the bright nucleus. The grayscale16 layers record separate stretched bands. These display images are unsuitable for photometry. A soft curve and smoothing of the broadband continuum retain faint light at the edge of the disc. Residual speckles and background changes can remain in the outer regions covered by a single exposure. Native crops and 4K stills were checked. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

[ESA/Hubble comparison](https://esahubble.org/images/heic0910s/) by NASA, ESA and the Hubble SM4 ERO Team.
