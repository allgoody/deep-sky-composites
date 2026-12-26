# UGC 8091 (GR 8) – Hubble ultraviolet, optical and line emission

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-8091-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ugc-8091-hubble-layers.zip) (30 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

[ESA/Hubble heic2313a](https://esahubble.org/images/heic2313a/) credits ESA/Hubble, NASA, Y. Choi (NOIRLab), K. Gilbert (Space Telescope Science Institute), and J. Dalcanton (Flatiron Institute and University of Washington). The original image includes additional filters and covers a wider area. The comparison uses a central crop to show the same field as the calibrated data. Reference pixels are used only to check registration and compare colour.

HST programme 15275 visit 09 supplies WFC3/UVIS F275W (2,550 seconds) and F336W (2,430 seconds). Programme 10915 visit 1R supplies ACS/WFC F475W (2,244 seconds) and F814W (2,259 seconds). Programme 16292 supplies WFC3/UVIS F502N (2,344 seconds, visit 61) and F656N (2,340 seconds, visit 12). The 0.04 arcsec grid follows the higher resolution WFC3 products. The ACS data retain their effective 0.05 arcsec sampling after registration.


## Coverage and colour

The six observations span January 2007 (ACS), April 2018 (UV), May 2021 (Hα), and July 2021 ([O III]). Registration begins with the FITS sky coordinates. Local phase correlations with the corresponding reference field constrain a robust similarity transform per band. F656N uses the red channel as its registration target. Median patch residuals range from 0.15 to 0.39 output pixels. The two line filters trace distinct distributions, so individual knots can still differ.

The 3326 × 1913 field keeps 78% of each original axis. F475W and F814W have support throughout. An additive diagonal trail in F475W was measured across its width at both ends in sky regions. Its median profile above local sky was subtracted in that filter before stretching. The trail mask identifies the 199,559 adjusted samples. Small residual background variations may remain.

F275W and F336W omit one and two samples respectively. The narrowband weight cutoff excludes 251,728 F502N and 242,387 F656N samples. Each line contribution fades from seven to 34 pixels inside its valid footprint, including near detector gaps. Masks record the omissions and taper separately. Stars and diffuse continuum remain visible there from the supported broadband measurements. Variations in line colour near these masks can reflect coverage.

A brightness-dependent blend of fine and smoothed signal precedes a nonlinear stretch. UV and F475W carry blue light, F502N contributes cyan-green, and F814W carries warm starlight. F656N excess over the continuum adds pink-red colour. Broad blue light derives from measured F475W. This display mapping is unsuitable for quantitative line ratios.

## Reproduction

Run `python -I tools/combine_ugc8091_laptop.py --reproject --export` from the workshop root with the six FITS files and the original reference JPEG under `objects/ugc-8091/hubble/src-images/`. The master and six display layers use 16-bit samples. The locator and paired crops document framing.

