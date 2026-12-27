# Saturn and the Cassini Division

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [saturn-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/saturn-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The Hubble WFC3/UVIS master is a 1170 × 744 px RGB16 crop at the original drizzled pixel scale. OPAL programme 15502, visit 30, observed Saturn on 19 June 2019 UTC. The F631N, F502N and F395N exposures began about 7.4 minutes apart from first to last. The planet rotates during this interval, so coloured cloud edges may reflect motion.

A fit to the outer ring in each exposure registers the images independently. The major axes agree within 0.8 px across roughly 1047 px. The render turns the frames 68 degrees together to match the published orientation. The crop avoids moving satellites, keeps the full rings and has usable support in all three filters at every output position. White in the masks would indicate missing support. All three are black. The display maps the bands to red, green and blue with a gentle power curve, colour balancing and a local contrast adjustment at 12 px. The three greyscale layers are individually stretched, not photometric measurements.

Rebuild with the files identified in hubble/src-images/inputs-sha256.json and provenance.json. From the workshop root run the isolated environment with `python -I tools/combine_week2_saturn.py --export`.

The [ESA/Hubble comparison](https://esahubble.org/images/heic1917a/) is cropped to comparable framing. The original JPEG supplies no science pixels. Credit NASA, ESA, A. Simon (Goddard Space Flight Center), and M.H. Wong (University of California, Berkeley).

