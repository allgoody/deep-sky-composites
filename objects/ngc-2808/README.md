# DS-326 · NGC 2808

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2808-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/ngc-2808-hubble-layers.zip) (129 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**3856 × 3864 px** at 0.05″ per pixel. The 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Rendering and coverage

The ACS/WFC observations of 1 March 2006 from GO 10775 cover the same field as the comparison. They use F606W and F814W. The release includes the bluer F475W from other epochs. F606W drives the blue channel here. A smoothed colour difference contributes to red and blue, with the mean of two inverse hyperbolic sine stretches setting brightness.

Five stellar phase correlations measured subpixel offsets. F606W samples (+0.235, −0.116) px relative to the projected F814W frame. The two 23 s exposures sample (+0.38, −0.426) px and (+0.245, −0.211) px respectively. The comparison receives a small rotation for registration. No comparison values enter the reconstruction.

The shorter individual exposures already contribute to the combined visits. They receive extra weight at bright stellar cores and around charge bleeds and replace missing samples where possible. Fractional short masks record their contribution. Saturation and streaks remain, especially along the central chip gap of the short exposures.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 32 positions with incomplete filter support. Those are black in the control. 3 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F606W | `hst_10775_47_acs_wfc_f606w_j9l947_drc.fits` | 2006-03-01 | 1823.000 |
| F814W | `hst_10775_47_acs_wfc_f814w_j9l947_drc.fits` | 2006-03-01 | 1873.000 |
| F606W-extra | `supplement/hst_10775_47_acs_wfc_f606w_j9l947j3_drc.fits` | 2006-03-01 | 23.000 |
| F814W-extra | `supplement/hst_10775_47_acs_wfc_f814w_j9l947jf_drc.fits` | 2006-03-01 | 23.000 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to European Space Agency, NASA, G. Piotto (University of Padua, Italy) and A. Sarajedini (University of Florida, USA). Acknowledgement to Davide de Martin (ESA/Hubble). The [published reference](https://esahubble.org/images/heic0708a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0708a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_287_324_326.py 326 --prep --render --export
```
