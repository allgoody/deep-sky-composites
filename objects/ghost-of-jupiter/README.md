# DS-319 · Ghost of Jupiter · NGC 3242

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ghost-of-jupiter-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/ghost-of-jupiter-hubble-layers.zip) (7 MB). 7 grayscale layers, 13 masks, measured-only control, source checksums and processing notes.

**730 × 730 px** at 0.04553″ per pixel. The 16-bit RGB master is `hubble/out/hubble-7-filters.png`.

## Rendering and coverage

The central planetary-camera field of GO 6117 was observed on 19 April 1996. The 730 × 730 px crop follows the usable WFPC2 chip and excludes most of the transition to the wider-field detectors. The comparison shows the corresponding inner crop of the 737 px release. The other detectors do not provide continuous coverage of the entire outer envelope. The curved dark corners coincide with fading signal in F502N and F656N.

Sharp positive outliers above both local signal and noise thresholds are rejected around candidate detector hits. The median window is 9 px for the four short exposures and 5 px otherwise. Candidates exceed 6.1 times the adopted noise and 60% of the positive median. Nearby samples must exceed 2.1 times noise and 22% of the median. The central 12 px radius is protected. This heuristic may leave some detector hits or suppress compact features. All rejected locations are recorded separately.

F658N anchors the red knots, F502N and F656N supply the green and yellow shell, and F469N supplies the violet interior. F375N, F631N and F673N carry lower weights. The lobes and star are stretched separately through measured band ratios. Weak sky values receive additional smoothing.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark outliers in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 57,297 positions with incomplete filter support. Those are black in the control. 61 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated Hubble inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F375N | `hst_6117_01_wfpc2_pc_f375n_u32e01_drz.fits` | 1996-04-19 | 160.000 |
| F469N | `hst_6117_01_wfpc2_pc_f469n_u32e01_drz.fits` | 1996-04-19 | 160.000 |
| F502N | `hst_6117_01_wfpc2_pc_f502n_u32e01_drz.fits` | 1996-04-19 | 40.000 |
| F631N | `hst_6117_01_wfpc2_pc_f631n_u32e01_drz.fits` | 1996-04-19 | 1100.000 |
| F656N | `hst_6117_01_wfpc2_pc_f656n_u32e01_drz.fits` | 1996-04-19 | 100.000 |
| F658N | `hst_6117_01_wfpc2_pc_f658n_u32e01_drz.fits` | 1996-04-19 | 1200.000 |
| F673N | `hst_6117_01_wfpc2_pc_f673n_u32e01_drz.fits` | 1996-04-19 | 900.000 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to Bruce Balick and Jason Alexander (University of Washington), Arsen Hajian (U.S. Naval Observatory), Yervant Terzian (Cornell University), Mario Perinotto (University of Florence), Patrizio Patriarchi (Arcetri Observatory), NASA and ESA. The [published reference](https://esahubble.org/images/opo9738c3/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo9738c3.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_289_313_319.py 319 --prep --render --export
```
