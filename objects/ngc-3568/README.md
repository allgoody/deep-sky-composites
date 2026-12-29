# DS-329 · NGC 3568

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-3568-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/ngc-3568-hubble-layers.zip) (153 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

**4860 × 4214 px** at 0.03962″ per pixel. The 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Rendering and coverage

HST programme GO 16424. The 99° clockwise north angle matches potw2150a. ACS/WFC F814W supplies red, F475W supplies blue and their mean supplies green. Positive WFC3/UVIS F275W accents trace hot young stars within the UV footprint. Two optical layers carry the field outside it. We registered drizzled SCI with positive WHT by WCS. Optical alignment was within a fraction of a pixel in the tested star field and UV agreement was about one pixel.

Compact outliers with little optical support, detector hits near the chip gap and narrow saturated bleeds around luminous field stars are excluded as indicated in the rejection masks. Bright stellar centres are retained. The optical display uses normalised local Gaussian estimates in these gaps. Saturation, diffraction spikes and small residuals remain. The display suppresses background noise before an asinh stretch, gently strengthens warm colour differences and adds fine contrast.

Bilinear registration uses calibrated science data with coverage checks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 4,946,479 positions with incomplete filter support. Those are black in the control. 630 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F275W | `hst_16424_02_wfc3_uvis_f275w_iegq02_drc.fits` | 2021-01-01 | 2529.0 |
| F475W | `hst_16424_01_acs_wfc_f475w_jegq01_drc.fits` | 2020-12-30 | 1366.0 |
| F814W | `hst_16424_01_acs_wfc_f814w_jegq01_drc.fits` | 2020-12-30 | 674.0 |

Data from the NASA/ESA Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Hubble & NASA, M. Sun. The [published reference](https://esahubble.org/images/potw2150a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison image](https://cdn.esahubble.org/archives/images/large/potw2150a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_312_329_330.py 329 --prep --render --export
```
