# DS-539 · G306.3−0.9

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g306-3-0-9-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/g306-3-0-9-chandra-layers.zip) (13 MB). 8 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [700 × 700 px native detail](auxiliary/chandra-multi-detail.png).

The RGB16 master measures **2,000 × 1,200 px** at native 0.492 arcsec ACIS sampling. North is up and east is left.

The X-ray shell appears blue, with brighter pink and lavender where it overlaps the warmer 24 µm dust and violet 1.36 GHz emission. A native **700 × 700 px** cut starts at x=650, y=250. The 16.4 × 9.84 arcminute field is a closer framing than the 20 arcminute original. Our radio signal comes from the MeerKAT Galactic Plane Survey, not the ATCA map used in the comparison. The [SMGPS](https://doi.org/10.48479/3wfd-e270) Stokes I continuum plane has an 8 arcsec beam at roughly 1.36 GHz. We emphasize radio structure where diffuse ACIS signal is present.

The radio and MIPS coverage is complete. At 141,522 of 2,400,000 locations without geometric ACIS coverage the X-ray signal is omitted. It tapers off below 18 ks of support. IRAC 3.6 and 8 µm lack finite positive measurements at 416 and 175 positions respectively. Bright stars can retain diffraction and saturation signatures.

## Observations

Mind Margins processed NASA/CXC Chandra ACIS level 2 event lists from NASA HEASARC. The recipe combines ObsIDs 13419 and 14812 (June 2011 and September 2013). The longer observation supplies most of the signal. Epoch mixing may broaden fine structures. The soft, medium and hard layers cover 650–1750 eV (62,271 events), 1750–2450 eV (19,112 events), 2450–7200 eV (20,786 events), lower boundaries inclusive. Each chip is filtered by its good-time intervals and mapped through the event WCS. The display adapts smoothing to photon density and uses a narrower kernel for luminance. The exposure image estimates geometric support from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control displays unsmoothed counts with independent logarithmic stretches in red, green and blue. Masks mark missing measurements in white.

Spitzer GLIMPSE IRAC channels 1 and 4 provide stars and diffuse infrared structure at 3.6 and 8 µm. MIPSGAL provides 24 µm and a coverage map. NASA/JPL-Caltech, Spitzer Science Center and NASA/IPAC IRSA supplied the observations. The WCS resampling onto the ACIS grid preserves the coarser resolution of the original bands. Colour and contrast are for display. See the accompanying JSON ledgers for source URLs, ranges, input checksums and support statistics.

## Comparison and reproduction

[Published Chandra image](https://chandra.harvard.edu/photo/2013/g306/) by NASA/CXC/Univ of Michigan/M.Reynolds et al. (X-rays), NASA/JPL-Caltech (infrared), CSIRO/ATNF/ATCA (radio). The comparison follows the AVM geometry with a matched crop. No comparison pixels enter the master.

Restore the archived inputs with checksum ledgers in `objects/g306-3-0-9/chandra/src-images`, including `supplement`, `irac`, `mips`, and `meerkat`. The IRAC cutouts can also be rebuilt with `tools/fetch_week4_539_540.py 539`. Keep `tools/week4_acis_geometry.py` alongside the recipe and run from the workshop root.

    python.exe -I tools/combine_week4_539_540_545.py 539 --prepare --force --project --compute --export

The dimensions manifest records each image. Master readback showed zero fully clipped samples.
