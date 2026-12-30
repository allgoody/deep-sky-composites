# DS-540 · G350.1−0.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g350-1-0-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/g350-1-0-3-chandra-layers.zip) (4 MB). 7 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [620 × 526 px ACIS only](auxiliary/chandra-only.png).

The RGB16 master measures **620 × 526 px** at native 0.492 arcsec ACIS sampling. North is up and east is left.

Golden X-ray structures cross a cyan 24 µm field. The ACIS-only supporting image preserves the same field and colour mapping at **620 × 526 px**. Every layer has full coverage here. To prevent a spurious ring around the bright compact X-ray source at x=492, y=278, the display separates events within six pixels of that source before smoothing the diffuse component and returns them at 1.15-pixel Gaussian sigma. It reduces bright infrared wings in the MIPS display using local 8 µm brightness. Some residual stellar halos, colour fringes and faint mottling remain.

## Observations

Mind Margins processed NASA/CXC Chandra ACIS level 2 event lists from NASA HEASARC. The recipe combines ObsIDs 20312, 20313, 21118, 21119 and 21120 (July 2018). The earlier 10102 event list was left out to avoid blurring motion across epochs. The soft, medium and hard layers cover 650–1700 eV (71,200 events), 1700–2420 eV (170,938 events), 2420–7000 eV (93,319 events), lower boundaries inclusive. Each chip is filtered by its good-time intervals and mapped through the event WCS. The display adapts smoothing to photon density and uses a narrower kernel for luminance. The exposure image estimates geometric support from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control displays unsmoothed counts with independent logarithmic stretches in red, green and blue. Masks mark missing measurements in white.

Spitzer GLIMPSE IRAC channels 1 and 4 provide stars and diffuse infrared structure at 3.6 and 8 µm. MIPSGAL provides 24 µm and a coverage map. NASA/JPL-Caltech, Spitzer Science Center and NASA/IPAC IRSA supplied the observations. The WCS resampling onto the ACIS grid preserves the coarser resolution of the original bands. Colour and contrast are for display. See the accompanying JSON ledgers for source URLs, ranges, input checksums and support statistics.

## Comparison and reproduction

[Published Chandra image](https://chandra.harvard.edu/photo/2012/g350/) by NASA/CXC/SAO/I.Lovchinsky et al. (X-rays), NASA/JPL-Caltech (infrared). The comparison follows the AVM geometry with a matched crop. No comparison pixels enter the master.

Restore the archived inputs with checksum ledgers in `objects/g350-1-0-3/chandra/src-images`, including `supplement`, `irac`, `mips`. The IRAC cutouts can also be rebuilt with `tools/fetch_week4_539_540.py 540`. Keep `tools/week4_acis_geometry.py` alongside the recipe and run from the workshop root.

    python.exe -I tools/combine_week4_539_540_545.py 540 --prepare --force --project --compute --export

The dimensions manifest records each image. Master readback showed zero fully clipped samples.
