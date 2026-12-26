# Hen 2-90 · DS-166

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hen-2-90-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/hen-2-90-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes an unrepaired control.

The [earlier Hα image](https://esahubble.org/images/opo0024b/) was released in 2000. This independent four-band composite uses Hubble WFPC2 data from 25 September 2001, programme 9102 visit 02. The knots and diffraction spikes can differ across observations. Credit for the reference goes to NASA / ESA, Raghvendra Sahai (NASA / ESA Jet Propulsion Laboratory), Lars-Ake Nyman (European Southern Observatory, Chile & Onsala Space Observatory, Sweden). The reference supplies no image data.

The RGB16 master, preview, four stretched grayscale layers, masks and HAP-only control are 680 × 186 px, sampled at the approximately 0.04554 arcsec PC scale. A rotation of 29° clockwise from north up places the jet near horizontal. Two field stars give relative array offsets from F656N of (+0.92, +0.10) for F658N, (+27.75, +5.80) for F502N and (+27.70, +5.24) for F487N, in native pixels with y increasing upward. Residual offsets on the two stars are under 0.9 px. The two blue core centroids agree to 0.3 px.

The visit products (1205 s in F656N and 1210 s each in the other bands) suppress much of the bright red core. The 5 s F656N and 10 s F658N calibrated exposures supply the core count rates after rejecting flagged samples, rotating via WCS and registering against the mean blue centroid. The red short exposures required additional output shifts of about −23.4, −0.2 and −22.5, +0.9 px respectively with y down. Short and long annular median rates from 27 to 35 px agree to about 12% in Hα and 4% in [N II]. The two single blue exposures and associated quality files serve as checks only. The visit products already include data from the short exposures.

The two short-exposure masks record blend weights, with white denoting the short exposure. The central 24 px radius uses the short exposures, tapering to 30 px with isolated low outliers addressed out to 39 px. DQ-aware smoothing reduces short-exposure noise. The short data contribute at 2848 and 2958 positions. The four support masks are white throughout. The unrepaired control uses only the HAP products. Filtering also affects immediate neighbours of the short-exposure masks.

Adaptive smoothing, isolated outlier suppression and asinh stretches emphasize Hα and [N II] in red and orange, with [O III] and Hβ adding cooler highlights. Core brightness and hues are for display. Residual speckling and diffraction spikes remain, especially away from the jet.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_hen18.py --export
