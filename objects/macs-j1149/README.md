# MACS J1149.5+2223

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [macs-j1149-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/macs-j1149-hubble-layers.zip) (43 MB). Each grayscale layer shows one stretched filter on the master image grid.

A seven-band view of the cluster and the multiply imaged spiral galaxy that hosted SN Refsdal. This composite combines different observing dates. It cannot establish the presence or brightness of a supernova at any one epoch.

## Comparison sources

- [ESA/Hubble heic1505b, 5 March 2015](https://esahubble.org/images/heic1505b/) provides the wider comparison field. Credit NASA, ESA, S. Rodney (John Hopkins University, USA) and the FrontierSN team, T. Treu (University of California Los Angeles, USA), P. Kelly (University of California Berkeley, USA) and the GLASS team, J. Lotz (STScI) and the Frontier Fields team, M. Postman (STScI) and the CLASH team, and Z. Levay (STScI).
- [ESA/Hubble heic1525a, 16 December 2015](https://esahubble.org/images/heic1525a/) shows the host and a time sequence. Credit NASA & ESA and P. Kelly (University of California, Berkeley). The detail comparison reproduces the left colour panel with its original cyan marker. The October and December 2015 follow-up panels are outside this dataset.

The official JPEGs in hubble/src-images are for visual review only. The seven source products are from the Hubble Frontier Fields programme 13504, PI Lotz. MAST filenames and SHA-256 digests are recorded in week1-sha256.json.

## Dates and data

- WFC3/IR F140W on 20 November 2014, F105W and F160W on 26 December 2014, F125W on 7 January 2015.
- ACS/WFC F435W on 25 April 2015, F606W on 19 May 2015 and F814W on 21 April 2015.

## Framing and colour

The 2270 x 1948 image is north up at the ACS grid spacing of 0.05 arcsec per pixel. WFC3 infrared images were recorded at about 0.12825 arcsec per pixel. The cluster field retains common coverage in all filters, cropping the comparison's top edge around a detector blemish and trimming the southern border. The 476 x 476 detail is an unscaled crop of this field. The different exposure depths, resolution and dates account for differences in faint structure and bright star colours.

Science and weight extensions are mapped to a common grid. Median offsets from matching compact sources refine registration within a pixel. Background estimates from sky blocks and calibration keywords set a relative surface brightness scale. Weighted smoothing and single-band outlier rejection reduce noise and likely detector hits. Suspect ACS excursions are masked in the layers and smoothed locally from the same band for the display. Some grain remains near the less exposed detector strips. The visual mapping moves from blue optical to warm infrared tones, with a nonlinear stretch, local contrast and soft highlight rolloff. These exports are intended for visual review. Use the FITS files for photometry.

## Reproduce

Run the workshop environment's Python with `-I tools/combine_macsj1149_laptop.py --layers` from composites-lab. The hubble/out folder contains the RGB16 hubble-7-filters.png, preview.jpg, host-comparison.jpg and seven registered grayscale 16-bit PNGs in layers. The comparison step reads the colour panel of src-images/official.jpg. The field reference is src-images/official-cluster.jpg.
