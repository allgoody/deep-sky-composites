# IC 289

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-289-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/ic-289-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

The central star lies near (344, 350) in a 700 × 700 field. The brighter shell tilts toward an [O III]–bright green rim at the upper right. A second, much fainter envelope extends beyond the warm ring. The field spans 70.2 arcseconds at 0.1003 arcsec per pixel, with north 33.7° clockwise from up.

## Observations

The five calibrated MAST WFPC2 drizzle products from visit 04 total 1,278,057,600 bytes. Each input passed checks of size, programme, filter and science and weight array geometry. SHA-256 values are in `hubble/src-images/week1-sha256.json`.

| UTC date | Product | Time | Principal display colour |
|---|---|---:|---|
| 2008-11-30 | `hst_11956_04_wfpc2_pc_f469n_ub9604_drz.fits` | 2000 s | He II, blue |
| 2008-11-29 | `hst_11956_04_wfpc2_pc_f502n_ub9604_drz.fits` | 2000 s | [O III], green |
| 2008-11-29 | `hst_11956_04_wfpc2_pc_f656n_ub9604_drz.fits` | 2000 s | Hα, red |
| 2008-11-29 | `hst_11956_04_wfpc2_pc_f658n_ub9604_drz.fits` | 2000 s | [N II], green |
| 2008-11-29 | `hst_11956_04_wfpc2_pc_f673n_ub9604_drz.fits` | 2000 s | [S II], red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ic289_laptop.py --layers
```

The script projects the weighted science arrays onto a common wide-field chip scale. The 700-pixel trim avoids the detector edges and retains positive weight in all five channels at every output pixel. Centroids of the central star and three bright field stars agree within a pixel across all filters. Adaptive smoothing reduces noise most strongly in faint sky, F469N and F673N. Compact sources detected in both F658N and F673N retain finer sampling. Individual arcsinh stretches, colour mixing and highlight compression give a display image. Line emission and stellar continuum share these passbands.

The output directory `hubble/out/` contains the 16-bit RGB PNG, preview JPEG and five stretched 16-bit layers. The optional `--reuse` flag reads cached registered planes.

## Review and limitations

The shell, wisps and stars match the orientation of the [Hubble release](https://esahubble.org/images/potw1327a/). The release lists four bands. This rendering also uses F673N for a small red contribution and star detection. The outer envelope remains grainy. The 4K full-field and 1.5× and 2× still checks show limited enlargement latitude. Prefer the whole field or a gentle move toward the bright arc near (510, 305). A full 4K frame already magnifies the source. Motion remains untested.

Data: NASA/ESA Hubble Space Telescope, WFPC2, programme 11956, from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble & NASA. Acknowledgement: Serge Meunier.
