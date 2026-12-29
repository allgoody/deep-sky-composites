# DS-289 · Omega Centauri · NGC 5139

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [omega-centauri-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/omega-centauri-hubble-layers.zip) (155 MB). 3 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

**3720 × 3720 px** at 0.05″ per pixel. The 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Rendering and coverage

The central 186 × 186 arcseconds come from three ACS/WFC filters in GO 9442, visit 05, on 27 June 2002. The comparison is a registered crop within the wider 13,719 × 13,719 px multi-epoch Hubble mosaic. The master uses only this visit. Match positions differ slightly across epochs.

F625W anchors registration. Five overlapping phase-correlation checks measured offsets of (+5.02, −43.47) px for F435W and (+4.74, −43.75) px for F658N after sky projection. The short F435W and F625W offsets were (+4.84, −43.32) and (−0.05, −0.08) px. Signs specify the input sampling offset in display coordinates.

The two short exposures already contribute to the combined visits. Their individual calibrated images replace portions of the same filters at bright stars, bleed columns and missing samples. The short masks encode their fractional contribution, white at full weight. Some saturated stellar cores, diffraction spikes and charge streaks remain. The red and blue broad filters set the colour difference and the narrow band contributes to brightness. The display smooths the colour difference and applies an inverse hyperbolic sine stretch and highlight roll-off.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark outliers in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 95 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated Hubble inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F435W | `hst_9442_05_acs_wfc_f435w_j6lp05_drc.fits` | 2002-06-27 | 1032.000 |
| F625W | `hst_9442_05_acs_wfc_f625w_j6lp05_drc.fits` | 2002-06-27 | 1028.000 |
| F658N | `hst_9442_05_acs_wfc_f658n_j6lp05_drc.fits` | 2002-06-27 | 1760.000 |
| F435W-extra | `supplement/hst_9442_05_acs_wfc_f435w_j6lp05w3_drc.fits` | 2002-06-27 | 12.000 |
| F625W-extra | `supplement/hst_9442_05_acs_wfc_f625w_j6lp05v9_drc.fits` | 2002-06-27 | 8.000 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Hubble & NASA, M. Häberle (MPIA). The [published reference](https://esahubble.org/images/heic2409a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic2409a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_289_313_319.py 289 --prep --render --export
```
