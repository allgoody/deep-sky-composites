# LEDA 36252

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [leda-36252-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/leda-36252-hubble-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid.

The compact blue head and the pink regions of star formation stand out against the fainter body of this asymmetric galaxy. The display is based on seven calibrated Hubble WFC3/UVIS bands from programme 13723.

## Comparison

[ESA/Hubble heic1612a, 28 June 2016](https://esahubble.org/images/heic1612a/). Credit NASA, ESA, and D. Elmegreen (Vassar College), B. Elmegreen (IBM's Thomas J. Watson Research Center), J. Almeida, C. Munoz-Tunon, and M. Filho (Instituto de Astrofisica de Canarias), J. Mendez-Abreu (University of St. Andrews), J. Gallagher (University of Wisconsin-Madison), M. Rafelski (NASA Goddard Space Flight Center), and D. Ceverino (Center for Astronomy at Heidelberg University). The official comparison JPEG is in hubble/src-images/official.jpg and is kept separate from the science data.

## Source and coverage

- Visit 01, 16 February 2015. F225W (2508 s) and F336W (2624 s).
- Visit 02, 2 July 2015. F438W (1248 s), F547M (1248 s), F606W (1310 s), F657N (2624 s) and F814W (1310 s).

MAST filenames and SHA-256 digests are recorded in hubble/src-images/week1-sha256.json. The science and weight maps were projected to a north-up grid retaining the 0.03962 arcsec pixels. The selected 1260 x 1048 frame trims the missing upper right corner around the comparison field while preserving the galaxy and its main neighbours.

F438W, F547M, F606W, F657N and F814W each cover the full output. The two ultraviolet images cover only 71.2% and end before the right side of the galaxy. Their contributions taper over the last 84 supported pixels. Their missing pixels remain black in the respective layers. F438W carries blue across the full image and the UV measurements modify it only on their own footprints.

## Processing

Matched compact sources refine registration by up to about two pixels per axis. The script subtracts sky estimates from background blocks and uses relative calibration gains. Local weighting and smoothing reduce noise and isolated detector hits. Suspect excursions are masked in the layers and smoothed using neighbouring same-band samples for display. A continuum estimate highlights F657N excess in pink. A nonlinear stretch and mild local contrast reveal the knots. These images are for visual review. Use the FITS products to measure flux.

Run the workshop environment's Python with `-I tools/combine_leda36252_laptop.py --layers` from composites-lab. The hubble/out folder contains the RGB16 hubble-7-filters.png, preview.jpg and seven registered grayscale 16-bit PNGs in layers.

