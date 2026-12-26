# NGC 3274

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3274-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/ngc-3274-hubble-layers.zip) (91 MB). Each grayscale layer shows one stretched filter on the master image grid.

The [ESA/Hubble comparison](https://esahubble.org/images/potw1647a/) was released on 21 November 2016. Credit ESA/Hubble & NASA, D. Calzetti. The JPEG serves as a reference only.

## Data

Hubble WFC3/UVIS programme 13364 visit 39, 5–6 February 2014. F275W contributes 2361 s, F336W 1110 s, F438W 956 s, F555W 1134 s and F814W 980 s. The SHA-256 ledger is hubble/src-images/week1-sha256.json.

The 3950 × 3483 image uses 0.03962 arcsec per pixel with north 10.6 degrees left of vertical. A 45-pixel strip on the right was trimmed to avoid reduced coverage. PGC 213714 remains visible in the upper right.

## Method and limitations

Each drizzled science image and its weight map were projected together. Correlations of star patches across the field informed small alignment corrections relative to F438W. Each detector's background gradient was estimated from the field edges. Weakly supported samples below 18% of the median weight affected less than 0.003% of each band. These and isolated strong single-band outliers were interpolated from same-filter neighbours. Residual noise and small offsets can remain around bright stars.

The ultraviolet and blue bands contribute primarily blue, F555W primarily green and F814W primarily red. The nonlinear display stretch lifts faint structures and enhances local contrast in dust lanes while protecting highlights. The five 16-bit grayscale layers have their own common display stretch. The artwork is unsuitable for photometry.

Run the workshop Python with `-I tools/combine_ngc3274_laptop.py --layers` from composites-lab to generate the 16-bit master, layers and preview.

