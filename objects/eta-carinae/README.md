# DS-313 · Eta Carinae · Homunculus Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [eta-carinae-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/eta-carinae-hubble-layers.zip) (8 MB). 5 grayscale layers, 9 masks, measured-only control, source checksums and processing notes.

**848 × 777 px** at 0.025″ per pixel. The 16-bit RGB master is `hubble/out/hubble-5-filters.png`.

## Rendering and coverage

The ACS/HRC observation of 14 November 2003 provides all five primary bands. The alternate roll on 13 September 2003 fills missing broadband coverage, including the occulting finger and detector edges. The blend tapers to zero within 21 px of the primary detector boundary. The primary alone supplies the bright central source and most lobe structure. The extra masks encode the contribution from September, white at full weight. The visits are 62 days apart. Eta Carinae is variable and the composite cannot be used for time-dependent measurements.

Frame registration uses the central peak, field stars and phase correlation. The four September bands measured offsets of about +14 and −30 px against the November frame, with phase responses 0.82 to 1.00. The multiplicative gains 1.078, 1.023, 0.973 and 0.941 are median ratios in the bright overlap. GO 9721 F660N uses (+10, −8) px relative to the primary projected peak. A rigid registration to the public field uses stellar positions. The crop retains the two bright stars left of the lobes.

F660N has a single roll. At its masked edges and occulting finger the display estimates red-channel brightness using the optical continuum scaled by the local ratio to available F660N, with a 14 px transition. Its science layer and mask have no substituted values. UV light provides the blue and teal accents. The optical and narrow bands show the warm dust. The very bright central region is compressed for display. Diffraction and some saturation remain.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark outliers in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 69,539 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated Hubble inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F220W | `hst_9973_6a_acs_hrc_f220w_j8ma6a_drz.fits` | 2003-11-14 | 84.000 |
| F250W | `hst_9973_6a_acs_hrc_f250w_j8ma6a_drz.fits` | 2003-11-14 | 633.600 |
| F330W | `hst_9973_6a_acs_hrc_f330w_j8ma6a_drz.fits` | 2003-11-14 | 121.600 |
| F550M | `hst_9973_6a_acs_hrc_f550m_j8ma6a_drz.fits` | 2003-11-14 | 43.416 |
| F660N | `hst_9721_01_acs_hrc_f660n_j8pl01_drz.fits` | 2003-11-14 | 1692.416 |
| F220W-extra | `supplement/hst_9973_5a_acs_hrc_f220w_j8ma5a_drz.fits` | 2003-09-13 | 84.000 |
| F250W-extra | `supplement/hst_9973_5a_acs_hrc_f250w_j8ma5a_drz.fits` | 2003-09-13 | 633.600 |
| F330W-extra | `supplement/hst_9973_5a_acs_hrc_f330w_j8ma5a_drz.fits` | 2003-09-13 | 121.600 |
| F550M-extra | `supplement/hst_9973_5a_acs_hrc_f550m_j8ma5a_drz.fits` | 2003-09-13 | 43.416 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Hubble & NASA. The [published reference](https://esahubble.org/images/potw1208a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1208a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_289_313_319.py 313 --prep --render --export
```
