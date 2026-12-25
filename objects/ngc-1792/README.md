# NGC 1792, revision 2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1792-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/ngc-1792-hubble-layers.zip) (123 MB). Each grayscale layer shows one stretched filter on the master image grid.

The disc stretches diagonally across a 4000 × 3760 field. Dark dust lanes separate the bright nucleus from the blue knots along both arms. At 0.03962 arcsec per pixel the frame covers 158.5 × 149.0 arcseconds. North is 151.12° counterclockwise from up.

## Observations

The five Hubble WFC3/UVIS DRC products from visit 14 on 25 May 2019 total 2,040,235,200 bytes. All five passed archive size, programme, filter and science and weight geometry checks. SHA-256 values are in `hubble/src-images/week1-sha256.json`.

| Product | Exposure | Principal colour |
|---|---:|---|
| `hst_15654_14_wfc3_uvis_f275w_idxr14_drc.fits` | 2190 s | Violet-blue |
| `hst_15654_14_wfc3_uvis_f336w_idxr14_drc.fits` | 1110 s | Blue |
| `hst_15654_14_wfc3_uvis_f438w_idxr14_drc.fits` | 1050 s | Cyan |
| `hst_15654_14_wfc3_uvis_f555w_idxr14_drc.fits` | 670 s | Green |
| `hst_15654_14_wfc3_uvis_f814w_idxr14_drc.fits` | 830 s | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc1792_laptop.py --layers
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc1792_v2_laptop.py
```

All five calibrated arrays share the same WCS. The script reprojects them with their weights and trims about 20 pixels per edge. Sparse poorly covered samples and isolated detector hits are interpolated from same-band neighbours. Local signal and exposure determine how much smoothing to apply. The script checks compact excesses against the other filters before the final stretch. Arcsinh stretches, colour mixing and highlight compression bring out both the centre and the dusty arms.

The second script reads the first 16-bit master. It adjusts the contrast of middle tones against the average brightness in a wide neighbourhood, with a small colour adjustment in the faint disc. This separates the outer dust lanes while protecting the bright centre, stellar cores and dark sky. Individual greyscale layers are identical to the first pass.

The revised directory `hubble/out/v2/` contains a 16-bit RGB PNG, five stretched 16-bit layers and a preview. An optional `--reuse --preview` run uses cached planes for a quick reduced draft before the last detector-hit check.

## Review and limitations

The comparison uses the [2020 five-filter release](https://esahubble.org/images/potw2049a/), which matches this input set. The nucleus, dust lanes and bright foreground stars agree with the reference. The centre has lower weight where it crosses the detector join. Fine texture and isolated coloured pixels remain visible at large magnifications. The 4K wide view and 1.5× stills retain useful detail. The 2× still softens the central knots. A move from the blue associations near (820, 2820) toward the nucleus near (2090, 1890) follows the long axis. Coordinates start at the upper left. Motion remains untested.

Data: NASA/ESA Hubble Space Telescope, WFC3/UVIS, programme 15654, PI Janice Lee, from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble & NASA, J. Lee. Acknowledgement: Leo Shatz.
