# NGC 4449 · Webb NIRCam and MIRI

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-4449-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/ngc-4449-webb-layers.zip) (248 MB). Each grayscale layer shows one stretched filter on the master image grid.

A bright chain of clusters runs across this irregular galaxy. The short wavelengths separate stars in and around the bar. The red filaments trace longer wavelength emission that is particularly strong in F770W, a band that includes emission from polycyclic aromatic hydrocarbons.

**Master** — `webb-10-filters.png`, 4960 × 2800 pixels at 16 bits per RGB channel. The ten greyscale 16-bit display stretches in `layers/` share the master geometry. `preview.jpg` is a reduced proof.

## Field and processing

The 0.040 arcsec grid covers about 198 × 112 arcsec. North points towards the lower right and east towards the upper right. The framing follows [ESA/Webb potm2405a](https://esawebb.org/images/potm2405a/) with the outer edges trimmed for continuous coverage. The reference served only to check framing, colour and contrast. The composite has more distinct point sources against a darker field and a warmer inner bar. Reference credit goes to ESA/Webb, NASA & CSA, A. Adamo (Stockholm University) and the FEAST JWST team.

All ten bands use the archive SCI and WHT planes. Each image is registered using its celestial WCS. The short wavelength NIRCam images are sampled down from 0.031 arcsec per pixel. The long wavelength NIRCam and MIRI data retain their coarser native resolution on the shared grid. Only small invalid NIRCam samples are interpolated from their own band. Both MIRI bands combine two visits, using a median offset over shared sky and distance-weighted blending. The 2024 visit supplies the right side. Cross-correlation with F444W indicated a small shared MIRI offset, corrected by 1.4 output pixels horizontally. The 2023 off-target observation o012 has no common sky and is excluded.

Each layer uses its own black point and inverse hyperbolic sine stretch. The mix follows increasing wavelength from blue to red. Blue midtone contrast, overall saturation and a soft shoulder on the highlights complete the display transform. The narrow bands retain continuum. These display images cannot be used for photometry. A few bright stars have coloured diffraction spikes, and MIRI is visibly softer than NIRCam. No AI processing, synthetic detail or enlargement of the final image.

## Programme 1783 · PI Angela Adamo

| Band | Colour | Observation date (UTC) | MAST product |
| --- | --- | --- | --- |
| F115W | Blue | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f115w_i2d.fits` |
| F150W | Blue | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f150w_i2d.fits` |
| F187N | Cyan | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f187n_i2d.fits` |
| F200W | Cyan | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f200w_i2d.fits` |
| F300M | Green | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f300m_i2d.fits` |
| F335M | Green | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f335m_i2d.fits` |
| F405N | Yellow | 2023-05-17 | `jw01783-o006_t006_nircam_f405n-f444w_i2d.fits` |
| F444W | Yellow | 2023-05-17 | `jw01783-o006_t006_nircam_clear-f444w_i2d.fits` |
| F560W | Orange | 2023-05-16 | `jw01783-o010_t012_miri_f560w_i2d.fits` |
| F560W | Orange | 2024-05-20 | `jw01783-o916_t012_miri_f560w_i2d.fits` |
| F770W | Red | 2023-05-16 | `jw01783-o010_t012_miri_f770w_i2d.fits` |
| F770W | Red | 2024-05-20 | `jw01783-o916_t012_miri_f770w_i2d.fits` |

Place the products in `objects/ngc-4449/webb/src-images/` and run `python -I tools/combine_ngc_4449.py --layers` with NumPy, OpenCV and Astropy installed.

## Viewing

A full-width 4K view needs almost no vertical trim. Move from the cluster chain near (1700, 1200) across the centre at (2400, 1180) to the dusty arc near (4110, 2340). Coordinates start at the upper left. For held views keep at least 3072 source pixels across a 3840-pixel frame. Reserve a 2560-pixel crop for a brief move.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 1783 (PI Angela Adamo), from MAST/STScI. Processing: Mind Margins.
