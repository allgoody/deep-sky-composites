# DS-545 · SXP 1062 and NGC 602 · v3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sxp-1062-remnant-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/sxp-1062-remnant-chandra-layers.zip) (12 MB). 13 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Includes a [520 × 520 px native detail](auxiliary/chandra-multi-detail.png). Includes a [520 × 520 px original optical and X-ray detail](auxiliary/original-chandra-multi-detail.png).

The **1660 × 1340 px** RGB16 master at `chandra-multi.png` is north-up and east-left, sampled at 0.492 arcsec per pixel. The **520 × 520 px** companion at `chandra-multi-detail.png` is an exact crop of the SXP 1062 region, beginning 1100 pixels right and 370 pixels down from the top left. The stars and red-gold optical gas on the left surround NGC 602.

## Data

* NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Observations 15785, 15786 and 15787 use timed imaging. Continuous-clocking exposure 15784 lacks a second usable imaging axis and is excluded. We selected events within chip good-time intervals and the projected field. Registration against the pulsar shifts 15786 by one pixel right and one pixel up. The display crop contains 304, 2695 and 10482 events in 300–1050 eV, 1050–2500 eV and 2500–7500 eV respectively, with upper boundaries excluded.
* ESA XMM-Newton EPIC observation 0721960101 supplies an independent broad-band image, background and exposure. ACIS subarrays cover only about 2.91% of the field. Blue marks the wider X-ray glow from XMM. The white core uses the timed ACIS data.
* Blanco 4 m Mosaic stacks from the NOIRLab Astro Data Archive, program 2009B-0523. Files tu250021 and tu249497 provide Hα and [S II] respectively. Each combines three exposures on a 0.25 arcsec grid.
* [DESI Legacy Imaging Surveys DR10](https://www.legacysurvey.org/acknowledgment/). The g and r images at 0.6 arcsec sampling supply additional star colours and resolved stars. The display uses the narrowband stellar field where g or r values suggest saturation or negative artifacts. The legacy-limited mask marks these areas and the contribution fades over five pixels.
* NOIRLab CTIO Mosaic II program 2011B-0537, three 450 s O3 4990 exposures from CCD 5, plus the same-night dome flat ct3395003. The registered product is a median of valid measurements after overscan and flat correction, local sky subtraction and empirical registration to the DR10 g stars. A linear trail is masked on one exposure. Within the 520 × 520 px detail, 261,037 positions have three measurements and 9,363 have two. The calibration is in relative counts.

The [O III] layer is deliberately confined to the SXP 1062 detail field, where the sky model preserves fine filament structure. It fades over 45 pixels at the detail boundary and over 19 pixels at coverage edges. The oxygen-excluded mask identifies positions outside that field. Oxygen-unsupported marks pixels with no valid measurement. The exposure data for the blue spot below the shell come from XMM alone. The coverage layer records the number of registered contributors, scaled to its maximum. The continuum estimate uses scaled DR10 g after smoothing the narrowband image. This can suppress genuine emission near bright stars. The rose and amber filaments come from measured optical images. No interpolation across missing shell segments is attempted.

## Display method

Local excess above a smoothed background isolates stars. The gas display combines Hα with a scaled [S II] subtraction to suppress light common to both filters, including stellar wings. This can suppress real emission present in both bands. A local orientation estimate from measured gradients controls smoothing along faint emission ridges. Four oriented Gaussian kernels preserve fine arcs where the gradients agree. A second broad-scale contrast check reduces isolated random peaks. Bright gas uses a separate nonlinear colour stretch, with golden edges and a pale core. The blue-white stars use colour from both g and r, plus a shared narrowband signal.

The EPIC display subtracts the archive background and divides by smoothed exposure over matched scales, suppressing low-confidence regions. The XMM support mask excludes 87 positions. The ACIS exposure image estimates relative geometric support from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control applies independent logarithmic stretches to the three groups of unsmoothed ACIS counts. White in unsupported masks marks missing or excluded coverage. The PNG layers are scaled display diagnostics. Image sizes and hashes are recorded alongside the products.

These are illustrative colours. Faint arcs may include noise or residuals from continuum subtraction. Bright-source wings can reflect the telescope response. The X-ray and optical epochs differ. The image does not measure calibrated flux or line ratios.

## Credits and reproduction

Processing by Mind Margins. [Published comparison](https://chandra.harvard.edu/photo/2011/sxp1062/) credited to NASA/CXC/Univ. Potsdam/L. Oskinova et al. and ESA/XMM-Newton for X-rays, AURA/NOAO/CTIO/Univ. Potsdam/L. Oskinova et al. for optical data. The comparison follows the release AVM projection. No reference pixels enter the render.

Restore original inputs and checksum ledgers in `objects/sxp-1062-remnant/chandra/src-images`, including `supplement`, `xmm`, `ctio` and `v3`. Keep `tools/week4_acis_geometry.py` and `tools/combine_week4_539_540_545.py` next to the recipe. Run from the workshop root.

    python.exe -I tools/align_week4_545_oxygen.py
    python.exe -I tools/combine_week4_545_v3.py 545 --prepare --export

The first command rebuilds the registered oxygen input from raw exposures. If the verified registered product is already in place, run only the second command.

## Original detail

The original 520 × 520 px optical and X-ray detail is also available as `original-chandra-multi-detail.png`. It uses the original CTIO Hα and [S II] layers without the later [O III] or Legacy Surveys contributions. The image has the same field of view as the revised detail and uses the same X-ray observations. Reproduce the original with the following command and take the native detail from the original output folder.

    python.exe -I tools/combine_week4_539_540_545.py 545 --prepare --force --project --compute --export
