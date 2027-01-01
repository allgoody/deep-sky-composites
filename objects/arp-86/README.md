# DS-453 · Arp 86

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-86-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.114.0/arp-86-hubble-layers.zip) (172 MB). 6 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes a [1,880 × 1,530 px native detail](auxiliary/hubble-detail.png).

The **3824 × 3874 px** RGB16 master is `hubble-4-filters.png`. The **1880 × 1530 px** supporting view `hubble-detail.png` is an exact crop beginning at (375, 553), with coordinates counted from the upper left. The detail follows the main spiral and its dust lanes. The full composition includes the satellite and bridge.

## Observations

The main structure comes from the 780 s Hubble ACS/WFC F606W exposure set in GO 15464, obtained through MAST as `hst_15446_1c_acs_wfc_f606w_jdrz1c_drc.fits`. The [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/) DR10 g, r and z images supply colour and limited support at chip gaps. Those data are sampled at 0.262 arcsec per pixel with ground-based seeing. The four-band display has Hubble luminance resolution and much coarser colour resolution.

The [published comparison](https://esahubble.org/images/potw2142a/) is credited to ESA/Hubble and NASA, Dark Energy Survey, J. Dalcanton. Only its framing metadata sets the comparison grid. No published image pixels were used in the composite. Processing by Mind Margins.

## Processing and limits

All four bands were registered by sky coordinates to a tangent plane at 0.049978 arcsec per pixel. The ground bands were smoothed at signal-dependent scales before mapping g to blue, r to green and z to red. The luminance uses a sky-subtracted inverse hyperbolic sine stretch, with stronger noise reduction in dim areas and local contrast enhancement in bright regions. The palette and contrast are interpretive and unsuitable for photometry.

All pixels have measured support. White pixels in the gap masks flag missing values in the reprojected bands, including the 1,413 positions with no ACS weight. In those positions the master blends neighbouring ACS light with co-located ground measurements. The ACS-rejected mask flags 30,475 high outlier pixels or their affected neighbours, selected by local median and ground intensity. For display these are suppressed with the local median and an optical brightness constraint. This may attenuate some faint point sources. Faint residual cosmic rays can remain. In the immediate vicinity of saturated stars, a display floor derived from the measured ground-based r intensity and distance from very bright ACS samples suppresses dark rings caused by local filtering. The star-guide mask shows all 656 affected pixels. This does not recover saturated photometry. The working grid omits 84 pixels at the left edge and six at the top to exclude the detector margins. Saturation and colour fringes can affect bright stars.

Pan-STARRS1 via the Legacy Surveys Viewer provides colour at 43,206 missing g and 353,190 missing r positions. The query requested grz but delivered gri. Only g and r were used. A median offset and multiplicative factor from the overlap put those measurements on a common display scale before smoothing. Extra guide layers and white usage masks identify the contribution. The original DR10 gap masks are preserved. Missing z locations are desaturated. Credit to the Pan-STARRS1 Surveys and participating institutions.

The four primary grayscale layers retain the individual registered stretches with zero in gaps. The RGB16 control is the direct monochrome F606W stretch before rejection and blending.

## Reproduction

Restore the checksummed FITS inputs to `hubble/src-images` and its `optical` subfolder and the Pan-STARRS1 data in `ps1` with the source ledgers, `official.jpg` and `official-source.json`. From the private workshop root run

    python.exe -I tools/combine_week4_453_459_464.py 453 --prepare --export

The processing record lists the output grid, crop, inputs, dimensions, mask counts and image checksums.

## Licence of this image

This image contains data from the Legacy Surveys viewer, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The viewer credit must stay visible and unaltered. No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Legacy Surveys / D. Lang (Perimeter Institute) (CC BY 4.0); NASA/ESA Hubble Space Telescope, from MAST/STScI; Pan-STARRS1 Surveys. Processing: Mind Margins.
