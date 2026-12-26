# UGC 4305 – Holmberg II

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-4305-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/ugc-4305-hubble-layers.zip) (82 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes uv-detail.jpg, a separate WFC3 view.

[ESA/Hubble heic1114a](https://esahubble.org/images/heic1114a/) was published on 29 September 2011. Credit NASA & ESA. The JPEG serves as a visual reference only. Two independent Hubble visits are shown separately. The complete seven-file SHA-256 ledger is hubble/src-images/week1-sha256.json.

## Main image

The initial WFC3 selection covers approximately 65% of the published field and omits the red and narrow optical emission bands. The full-field master instead uses the four ACS/WFC filters in the published comparison. [ESA Hubble archive](https://hst.esac.esa.int/ehst/) programme 10522 visit 03, target HOLMBERGII-ACS, 28 January 2006. F502N 1650 s, F550M 1505 s, F658N 1680 s and F814W 600 s. MAST provided the calibrated drizzled products.

The projected grid has north 160 degrees right of vertical. The 3672 × 3610 master uses 0.05 arcsec per pixel with a narrow reduced-weight strip trimmed at bottom. Phase correlations across stellar patches checked the alignment. Local same-filter interpolation addresses low-weight samples, strong isolated hits and thin charge trails in the three brightest stars. Saturated cores, residual spikes and detector artifacts can remain. The image is for display, unsuitable for photometry.

F550M and F814W give the stellar continuum. F658N excess contributes red and pink, and F502N excess contributes blue and cyan. Continuum scaling and brightness thresholds are approximate display choices. The four stretched grayscale layers retain independent signals.

## UV detail

The separate uv-detail.jpg uses WFC3/UVIS programme 13364 visit 60 from August 2013. F275W contributes 2424 s, F336W 1146 s and F438W 992 s. The three filters are mapped from blue through green to red to distinguish relative UV brightness. Colour does not indicate visible wavelength. The footprint is offset and rotated, with north 163 degrees left of vertical, cropped to 3718 × 3980 supported pixels at 0.03962 arcsec per pixel before reduction for preview. Seven stellar patches matched within 0.05 pixel on each axis. These data are independent of the ACS master.

Run the workshop Python from composites-lab with `-I tools/combine_ugc4305_laptop.py --layers` for the main image and `-I tools/combine_ugc4305_uv_laptop.py` for the separate UV detail.

