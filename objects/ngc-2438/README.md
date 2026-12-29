# DS-288 · NGC 2438

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2438-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/ngc-2438-hubble-layers.zip) (49 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes the [1,540 × 1,300 px crescent](auxiliary/hubble-4-filters-detail.png) and [1,580 × 590 px rim](auxiliary/hubble-4-filters-rim.png).

**3270 × 3320 px** at 0.04554″ per pixel. The 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Rendering and coverage

WFPC2 observed NGC 2438 on 19 September 2008 in Hubble GO 11827. The master uses the planetary-camera sampling of the archive drizzle grid. The three wide-field detectors have coarser native sampling. The staircase is the camera footprint. The region with no science support is black. The 1,540 × 1,300 px close-up begins at x = 830, y = 1,110. A small hole remains where the four chips meet. The 1,580 × 590 px panorama of the upper rim starts at x = 1,270, y = 1,070 and avoids this junction. Both crops are exact extracts of the master.

The oxygen, hydrogen, nitrogen and sulfur filters supply blue, green, orange and red respectively. Faint signal is smoothed before an inverse hyperbolic sine stretch. Local medians on either side of the planetary-camera boundaries near x = 1,634 and y = 1,678 show brightness steps of roughly one fifth. A tapered gain and a sulfur background correction reduce these steps. Some differences in noise, horizontal banding, detector seams and saturation at bright stars remain.

A 5 × 5 median check targets isolated positive outliers above twice the median plus 0.003 and above 0.006 when the comparison band is faint. The display replaces the rejected samples with the local median. Rejections are flagged in separate masks. Some compact emission may be suppressed. The NASA comparison is converted from WebP to JPEG at quality 98.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 2,154,812 positions with incomplete filter support. Those are black in the control. 2,116,034 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F502N | `hst_11827_01_wfpc2_pc_f502n_ub7v01_drz.fits` | 2008-09-19 | 2080.000 |
| F656N | `hst_11827_01_wfpc2_pc_f656n_ub7v01_drz.fits` | 2008-09-19 | 2080.000 |
| F658N | `hst_11827_01_wfpc2_pc_f658n_ub7v01_drz.fits` | 2008-09-19 | 1000.000 |
| F673N | `hst_11827_01_wfpc2_pc_f673n_ub7v01_drz.fits` | 2008-09-19 | 800.000 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to NASA, ESA, K. Knoll (NASA Goddard), S. Öttl (Leopold Franzens Universität Innsbruck) and colleagues. Processing by Gladys Kober (NASA/Catholic University of America). The [published reference](https://science.nasa.gov/missions/hubble/hubble-images-colorful-planetary-nebula-ringed-by-hazy-halo/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison image](https://science.nasa.gov/wp-content/uploads/2023/04/hubble_ngc2438_wfpc2_fullsize_1mb-jpg.webp) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_288_311_320.py 288 --prep --render --export
```
