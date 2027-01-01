# DS-435 · Arp 195

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-195-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.113.0/arp-195-hubble-layers.zip) (77 MB). 4 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [1,600 × 1,050 px native detail](auxiliary/hubble-detail.png).

The **3785 × 2550 px** RGB16 master is `hubble-4-filters.png`. The **1600 × 1050 px** supporting view `hubble-detail.png` is an exact crop beginning at (1120, 525), with coordinates counted from the upper left. The detail shows the luminous bridge and the galaxies it connects. The full composition includes the faint trailing arm.

## Observations

The main structure comes from the 780 s Hubble ACS/WFC F606W exposure set in GO 15446, obtained through MAST as `hst_15446_45_acs_wfc_f606w_jdrz45_drc.fits`. The [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/) DR10 g, r and z images supply colour and limited support at chip gaps. Those data are sampled at 0.262 arcsec per pixel with ground-based seeing. The four-band display has Hubble luminance resolution and much coarser colour resolution.

The [published comparison](https://esahubble.org/images/potw2130a/) is credited to ESA/Hubble & NASA, J. Dalcanton. Only its framing metadata sets the comparison grid. No published image pixels were used in the composite. Processing by Mind Margins.

## Processing and limits

All four bands were registered by sky coordinates to a tangent plane at 0.049954 arcsec per pixel. The ground bands were smoothed at signal-dependent scales before mapping g to blue, r to green and z to red. The luminance uses a sky-subtracted inverse hyperbolic sine stretch, with stronger noise reduction in dim areas and local contrast enhancement in bright regions. The palette and contrast are interpretive and unsuitable for photometry.

All pixels have measured support. White pixels in the gap masks flag missing values in the reprojected bands, including the 1,129 positions with no ACS weight. In those positions the master blends neighbouring ACS light with co-located ground measurements. The ACS-rejected mask flags 53,379 high outlier pixels or their affected neighbours, selected by local median and ground intensity. For display these are suppressed with the local median and an optical brightness constraint. This may attenuate some faint point sources. Faint residual cosmic rays can remain. The foreground star at the left edge is saturated and has strong diffraction spikes and charge bleeding. Missing ground data near this star and the leftmost 530 columns are excluded from the colour estimate, with a soft transition to ACS monochrome. The z-excluded mask flags a narrow streak beneath the bridge visible only in z. Its display colour uses r and the local z-to-r ratio measured outside the streak. The original z layer is preserved.

The four grayscale layers retain the individual registered stretches with zero in gaps. The RGB16 control is the direct monochrome F606W stretch before rejection and blending.

## Reproduction

Restore the two checksummed FITS inputs to `hubble/src-images` and its `optical` subfolder with the source ledgers, `official.jpg` and `official-source.json`. From the private workshop root run

    python.exe -I tools/combine_week4_423_435_446.py 435 --prepare --export

The processing record lists the output grid, crop, inputs, dimensions, mask counts and image checksums.

## Licence of this image

This image contains data from the Legacy Surveys viewer, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The viewer credit must stay visible and unaltered. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Legacy Surveys / D. Lang (Perimeter Institute) (CC BY 4.0); NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
