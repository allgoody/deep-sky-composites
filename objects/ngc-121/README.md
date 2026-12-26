# NGC 121

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-121-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/ngc-121-hubble-layers.zip) (33 MB). Each grayscale layer shows one stretched filter on the master image grid. The two ACS layers match version 2. The alternate UV detail is private.

A globular cluster in the Small Magellanic Cloud. The full composition follows [The oldest cluster in its cloud, ESA/Hubble potw1428a](https://esahubble.org/images/potw1428a/) released 14 July 2014. Credit ESA/Hubble & NASA. Acknowledgement Stefano Campani. The official JPEG is for comparison only.

## Coverage and instrument choice

The scheduled WFC3/UVIS programme 13435 visit 01, observed on 16 October 2014, covers about 79% of the published framing. Its F336W detector gap and missing outer corners cannot be recovered from that visit. The comparison uses ACS/WFC. The matched programme 10396 visit 06 pair from 21 January 2006 provides F555W (2024 s) and F814W (1916 s). The two dates are kept separate. The MAST filenames and checksums for both sets are in hubble/src-images/week1-sha256.json.

The optional ultraviolet detail uses all three scheduled bands, F336W (2122 s), F438W (400 s) and F814W (100 s). The 3432 x 1900 crop is entirely on one chip at 0.03962 arcsec per pixel, with north 68.56 degrees right of up. Matching stellar peaks give median offsets under 0.06 pixel in each coordinate relative to F438W. The short F814W frame contains hits including a long linear streak. Excursions lacking optical or ultraviolet support are masked in that layer. The overall brightness and red-blue balance use the surviving measurements. Run the workshop environment's Python with `-I tools/combine_ngc121_uv_laptop.py --layers` to recreate the alternate in hubble/out/uv-detail.

## Version 2 ACS image

The native ACS frame is 3222 x 3148 pixels at 0.05 arcsec per pixel, with north about 19.6 degrees right of up. Small framing offsets were measured against the reference using common stars. More than 6300 matching compact peaks between F555W and F814W give a median residual of 0.033 pixel after translation. A separate cross-check against the scheduled UVIS F438W field found 6313 matched peaks with a median translation-corrected residual of 0.143 ACS pixel. The two dates therefore agree on field and scale. The JPEG supplied no image data.

Both ACS images have over 99.99% weighted coverage in this crop. Local quality masks remove residual hits and the extended saturation trails, especially around the bright foreground star at lower right. The display smooths small defects and masked parts of the trails using nearby samples within the same filter. Saturated cores remain unreliable for photometry. Residual changes in diffraction-spike brightness are possible across the masked area. The colour uses the F555W to F814W balance, with less saturation around bright cores and a soft highlight curve.

Version 2 uses a softer faint-end curve and a stronger colour contrast from the ratio of locally averaged F555W and F814W signals. The weakest parts of the detector strip receive mild smoothing. Colour is restrained near saturated stars and low coverage. The reference serves only for comparison and framing. Both grayscale layer stretches reflect the new faint-end treatment.

Run the workshop environment's Python with `-I tools/combine_ngc121_v2_laptop.py --layers` from composites-lab. The hubble/out/v2 folder contains the RGB16 hubble-2-filters.png, preview.jpg and registered 16-bit grayscale layers/F555W.png and layers/F814W.png.

