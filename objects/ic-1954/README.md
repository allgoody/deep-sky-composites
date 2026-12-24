# IC 1954

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-1954-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/ic-1954-hubble-layers.zip) (107 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 4000 × 3820 frame covers 158.3 × 151.2 arcseconds at 0.03958 arcsec per pixel. North is 73.78° counterclockwise from up. The dark lanes wind around the bright nucleus. The younger blue associations stand out near both ends of the long axis.

## Observations

The initial visit 01 archive products showed a severe diagonal exposure mismatch through the nucleus and covered less of the published field. None enters this composite. The [PHANGS-HST archive](https://archive.stsci.edu/hlsps/phangs-hst/ic1954/) identifies repeat visit 57 for the five filters. The replacement inputs are the public MAST WFC3/UVIS DRC products from that same visit, including their exposure maps. They total 1,728,936,000 bytes. File hashes are in `hubble/src-images/visit57-sha256.json`.

| UTC date | Product | Time | Display colour |
|---|---|---:|---|
| 2020-07-23 | `hst_15654_57_wfc3_uvis_f275w_idxr57_drc.fits` | 2190 s | Purple |
| 2020-07-22 | `hst_15654_57_wfc3_uvis_f336w_idxr57_drc.fits` | 1110 s | Blue |
| 2020-07-23 | `hst_15654_57_wfc3_uvis_f438w_idxr57_drc.fits` | 1050 s | Cyan |
| 2020-07-22 | `hst_15654_57_wfc3_uvis_f555w_idxr57_drc.fits` | 670 s | Green |
| 2020-07-22 | `hst_15654_57_wfc3_uvis_f814w_idxr57_drc.fits` | 875 s | Red |

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ic1954_laptop.py --layers
```

All five calibrated images share a common WCS. Reprojection uses exposure weights and the orientation of the [five-band Hubble release](https://esahubble.org/images/potw2131a/). A narrow trim excludes poorly covered edges. The central detector join retains measured light. The script rejects isolated detector hits, interpolates sparse low-weight samples from same-band neighbours, and adapts smoothing to local signal and coverage. Each band has a separate black point and arcsinh stretch. A common highlight roll-off preserves the luminous centre.

The script writes a 16-bit RGB PNG, five 16-bit greyscale layers and a preview to `hubble/out/`. Cached registered and smoothed planes allow a quick test with `--reuse --preview`.

## Review and limitations

The nucleus and spiral arms agree with the release. The UV layers are the noisiest and fine sky texture remains more visible near the lower-weight detector join. The 4K full-field and enlarged stills show useful structure through 1.5×. Reserve 2× for brief moves because the individual stellar knots soften. Move from the blue group near (1040, 3250) toward the nucleus near (2050, 1910), measured from the top left. Motion remains untested.

Data: Hubble WFC3/UVIS, programme 15654, PI Janice Lee, from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble & NASA, J. Lee and the PHANGS-HST Team.
