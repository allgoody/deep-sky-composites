# UGC 8201

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-8201-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.34.0/ugc-8201-hubble-layers.zip) (47 MB). Each grayscale layer shows one stretched filter on the master image grid.

The [ESA/Hubble comparison](https://esahubble.org/images/potw1510a/) was published on 9 March 2015. Credit ESA/Hubble & NASA. The reference JPEG is for comparison only.

## Data and processing

Hubble ACS/WFC programme 10605 visit 08, 17 March 2006. Each drizzled band integrates 4768 s. The SHA-256 ledger is hubble/src-images/week1-sha256.json. F555W is mapped toward blue and F814W toward red with both contributing to green.

The two science and weight pairs were projected at 0.05 arcsec per pixel, with north 11.4 degrees right of vertical. Five stellar patches measured residual offsets below 0.1 pixel along each axis. A slight trim at the top and right removes uncovered corners. The final field measures 3860 × 3942 pixels.

Low-weight samples below 18% of the median, less than 0.017% of the cropped field per band, were reconstructed from weighted neighbours within the same filter. An apparent detector streak near the upper left was suppressed by measuring excess signal along the narrow trail in each band. Some residual noise or streaking can remain near the detector gap. The nonlinear stretch lifts intermediate brightness and rolls off highlights, preserving warm and cool star colours. This rendering is for display.

Run the workshop Python with `-I tools/combine_ugc8201_laptop.py --layers` from composites-lab to generate the 16-bit RGB master, two 16-bit stretched layers and preview.

