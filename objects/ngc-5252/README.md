# NGC 5252

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5252-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/ngc-5252-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble WFPC2 composite. The green arcs show ionised oxygen around a luminous galaxy. Amber marks stronger contributions from the red emission band. This is a colour interpretation for display.

## Comparison

[ESA/Hubble heic1507f, 2 April 2015](https://esahubble.org/images/heic1507f/). Credit NASA, ESA, W. Keel (University of Alabama, USA) and Z. Tsevtanov (Jet Propulsion Laboratory, USA). The official image in hubble/src-images/official.jpg was used only to compare framing and colour.

## Archive inputs

- 5426 visit 01 on 9 May 1994. F588N continuum (2400 s) and F673N redshifted H-alpha and [N II] (1800 s).
- 5479 visit 4k on 23 August 1994. F606W (500 s) adds measured broad-band light.
- 5616 visit 01 on 23 July 1995. Two additional calibrated FR533N images (u2s20101 and u2s20102, 1200 s each) supply the oxygen signal missing from the original three-product selection. Both headers confirm NGC5252 and a ramp setting of 5122 angstroms at the target, consistent with redshifted [O III] 5007. The field falls on WF2. Transmission varies with detector position, so outer arc brightness and hue are unsuitable for quantitative line ratios.

MAST filenames and SHA-256 digests are recorded in hubble/src-images/week1-sha256.json. The three drizzled inputs use science and weight extensions. The WF2 exposures use detector quality masks, pairwise hit rejection and distortion-aware WCS projection. See [Keel et al.](https://arxiv.org/abs/1408.5159) for scientific context.

## Processing

The 738 x 644 grid has north to the right, with 0.04554 arcsec pixels matching the finer planetary camera data. WF2 sampling is coarser at about 0.10 arcsec. Registration uses the nucleus to correct relative pointing. F606W has missing corners and cosmic rays in its single exposure. Residual and median tests mask outliers, and weight-normalised smoothing uses nearby measurements within each band. Invalid pixels are black in the respective layers. The continuum weights follow available coverage. Tiny residual detector artifacts can remain.

F588N and F606W form a pale continuum with stronger smoothing in faint regions. Empirical continuum subtraction and scale-dependent noise suppression separate the green and amber arcs. A softened highlight curve preserves the bright centre. Layer stretches are independent display exports.

Run the workshop environment's Python with `-I tools/combine_ngc5252_laptop.py --layers` from composites-lab. The output folder hubble/out contains hubble-4-filters.png (RGB16), preview.jpg and four registered 16-bit grayscale layers.
