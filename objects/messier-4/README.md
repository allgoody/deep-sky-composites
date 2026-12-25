# Messier 4

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-4-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/messier-4-hubble-layers.zip) (40 MB). Each grayscale layer shows one stretched filter on the master image grid.

The centre of the globular cluster NGC 6121 fills this field. The master has 2900 × 2910 pixels at 0.05 arcseconds per pixel, spanning 145 × 145.5 arcseconds. The centre is RA 245.897156°, Dec −26.524241°. North lies 49.66° clockwise from up.

## Observations

The four combined Hubble products total 1,643,863,680 bytes. The two WFC3/UVIS measurements come from programme 13297 led by Giampaolo Piotto. The ACS/WFC pair comes from programme 10775 led by Ata Sarajedini. The inventory records the SHA-256 digests of the science files.

| MAST science product | Date | Seconds | Display contribution |
|---|---|---:|---|
| `hst_13297_0f_wfc3_uvis_f275w_icau0f_drc.fits` | 2015-02-17 | 1470 | Ultraviolet, deep blue |
| `hst_13297_0f_wfc3_uvis_f336w_icau0f_drc.fits` | 2015-02-17 | 600 | Near ultraviolet, blue |
| `hst_10775_64_acs_wfc_f606w_j9l964_drc.fits` | 2006-03-05 | 111.5 | Optical, blue-white |
| `hst_10775_64_acs_wfc_f814w_j9l964_drc.fits` | 2006-03-05 | 121.5 | Near infrared, warm orange |

## Registration and coverage

A fit to 24 stars established the framing of [NASA’s Hubble Messier catalogue image](https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-4/). The crop trims the corners to retain full coverage from both ACS images. The registration uses FITS world coordinates, then refines translations, scale and rotation with stellar centroids relative to F606W.

The F814W fit has 3557 inliers with a median residual of 0.014 pixel. F275W has 2139 with a residual of 0.136 pixel. F336W has 2766 with a residual of 0.133 pixel. Stars can move or vary between the two epochs. Their individual positions are left intact. The cluster registration does not correct individual proper motions.

## Processing

Run with the isolated interpreter from the workshop root.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_m4_v2_laptop.py --layers

The code subtracts a field median in each band and reduces narrow saturation trails by estimating the underlying profile from adjacent pixels of the same filter. A width test protects broad stellar cores. The script checks residual fragments against the other ACS band and interpolates in the original band. Near saturated stars a broader optical aperture reduces colour fringes. The stronger suppression of blue halos in this revision also mutes colour in some faint companions near bright stars. The optical pair sets brightness. This revision lifts faint stars using a stronger stretch and a smoothed component of the measured light, then compresses highlights. A diffuse F814W excess just below centre has no clear counterpart in F606W. Both bands have full coverage there. The cause is uncertain. To limit false colour from low background levels, saturation tapers with weak optical signal throughout the frame. The individual layers retain the original display stretches. The ACS colour ratio provides the base colour and the ultraviolet bands adjust it where both are detected. We taper their weight at incomplete detector edges. Missing samples are black in the corresponding 16-bit grayscale layers. The master combines an inverse hyperbolic sine stretch, gentle local contrast and highlight compression.

## Comparison

The brighter chains of stars and diffraction spikes match the published field. Stellar colours and the faintest stars differ with filter selection, noise reduction and the stretch. Some saturated cores, coloured fringes and short residual charge trails remain. The rendering is intended for display. Native crops and 4K stills were inspected. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA, G. Piotto (Universita degli Studi di Padova), S. Anderson (University of Washington), A. Sarajedini (Florida Atlantic University), L. Bedin (INAF - Osservatorio Astronomico di Padova). Image processing by Gladys Kober (NASA/Catholic University of America).
