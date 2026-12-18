# SN 1006, northwest shock front

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `sn-1006-hubble-layers.zip` (4 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The northwest rim of SN 1006 appears as a thin ribbon across a field of foreground stars and background galaxies. The 2560 × 1440 colour image uses February 2006 line emission and April 2008 starlight. A separate blink compares the shock front in three epochs. All colour comes from the calibrated exposures.

## Colour image

The native scale is 0.05 arcsec per pixel, spanning 128 × 72 arcsec. North points 71.59 degrees left of vertical. The crop starts at (347, 156) on the 2964 × 2752 working grid and avoids the ACS chip gap. The visual reference is [ESA/Hubble opo0822a](https://esahubble.org/images/opo0822a/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA), with acknowledgment to W. Blair (Johns Hopkins University). Its metadata and star positions guide framing and alignment. The reference supplies no image values.

| Camera and programme | Observations | Filter | Total exposure | Display colour and level |
| --- | --- | --- | ---: | --- |
| WFPC2 11017 | 7–8 Apr 2008 | F439W, blue starlight | 1560 s | (0.13, 0.37, 1) × 1.05 |
| WFPC2 11017 | 7–8 Apr 2008 | F555W, visible starlight | 960 s | (0.15, 1, 0.46) × 0.82 |
| ACS/WFC 10577 | 15–17 Feb 2006 | F658N, hydrogen-alpha and neighbouring nitrogen lines | 25,266 s | (1, 0.42, 0.385) × 1.35 |
| WFPC2 11017 | 7–8 Apr 2008 | F814W, near-infrared starlight | 960 s | (1, 0.26, 0.18) × 0.95 |

The first ACS visit anchors the star field. The other visits are registered by stellar matches and combined with exposure weights. We suppress isolated detector hits, reduce the stellar component of F658N with local estimates from the same band, and use the broad filters for stellar colour. Different smoothing scales preserve the sharp leading edge and reduce sky noise. An asinh stretch, mild local contrast and a soft shoulder finish the display. The four grayscale layers and blur maps reconstructed the master exactly in the local test.

The ribbon, its split near the bright star pair and the galaxy groups agree with Hubble. The ridge has stronger contrast here. Some red haze remains around stars and galaxies, and fine mottling is visible on the ribbon. WFPC2 coverage is 99.70%, 99.71% and 99.74% for F439W, F555W and F814W respectively. Chip boundaries may omit faint stars or their colour, especially around y = 1130. ACS covers the entire crop. No other gas epoch contributes to the colour image.

For 4K, show the full frame at 1.5×. Follow the ridge from (780, 1120) through (1370, 770) to the pair around (2100, 300). The 2× test is soft, especially on stars, so use only a brief push. Individual filters are for display, not photometry.

## Motion experiment

The 1920 × 1080 blink shows three actual epochs. Each holds for 1.5 seconds and the sequence repeats three times. No in-between positions are synthesized. All epochs use ACS/WFC F658N on the same stellar grid. The field begins at (864, 805) on the working grid, covering 64 × 32 arcsec. All pixels have coverage. The scale bar marks five arcseconds.

- February 2006 uses the three visits above.
- 11 and 14 May 2013 use programme 12962, visits 01, 02 and 03 with POL0V, POL60V and POL120V. The nine 2410-second observations total 21,690 seconds. We combine the three analyser angles for a display of the ridge. The stripe correction and stronger smoothing compensate for lower signal. Some residual bands and grain remain.
- 12 March 2019 uses programme 15120, visit 01, 8419.4 seconds.

The measured peak shifts use the registered arrays before display smoothing. A quadratic through the 2006 ridge defines nine local normals at x = 1120 through 1760, spaced by 80 pixels. Along each normal we locate the peak of the smoothed median of 81 parallel profiles. The median outward shift relative to 2006 is 39 pixels (1.95 arcsec) in 2013 and 71 pixels (3.55 arcsec) in 2019. The 2006–2019 shifts range from 68 to 75 pixels. The 2019 registration has 187 stellar matches with a median residual of 0.71 pixel. This checks visible motion for this segment only. The varying detector noise, exposure time, polariser response and display scaling make brightness changes unreliable. The blink resets from 2019 to 2006 at every repeat.

## Source products and reproduction

Checked MAST programme data and FITS headers on 18 December 2026. Combined HAP product names use the following substitutions.

- `hst_10577_VV_acs_wfc_f658n_j9c3VV_drc.fits` for VV = 01, 02, 03.
- `hst_11017_VV_wfpc2_pc_FILTER_u9tvVV_drz.fits` for VV = 01, 02 and FILTER = f439w, f555w, f814w.
- `hst_12962_VV_acs_wfc_f658n-polANGLEv_jc3dVV_drz.fits` for VV = 01, 02, 03 and ANGLE = 0, 60, 120.
- `hst_15120_01_acs_wfc_f658n_jdo001_drc.fits`.

Place the 2006 and 2008 files along with `opo0822a-published.jpg` under `objects/sn-1006/hubble/src-images/`. Run from the workshop root.

```
python -I tools/fetch_sn1006.py
python -I tools/polar_sn1006.py 01 02 03
python -I tools/combine_sn1006.py --register 06 b v i 19 13 --render --layers --motion --mp4
```

The two fetch scripts retrieve 932,135,040 bytes of additional MAST products. The final script requires FFmpeg for the blink. The master, layer archive inputs, full-scale crops, 4K checks, registration details and motion measurements are in `hubble/out/`. The workshop generates `sn1006-blink.mp4` locally. The public download contains the still image layers only.

Data: Hubble, programmes 10577 (PI John Raymond), 11017 (PI Keith S. Noll), 12962 (PI William B. Sparks) and 15120 (PI Brian Williams), from MAST/STScI. Processing: Mind Margins.
