# Hubble 5 — twin lobes of ionised gas

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hubble-5-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/hubble-5-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble programme 6502, visit 01, observed this bipolar planetary nebula on 9 September 1997 using WFPC2. The [published field](https://esahubble.org/images/opo9738f/) is credited to Bruce Balick (University of Washington), Vincent Icke (Leiden University, The Netherlands), Garrelt Mellema (Stockholm University), and NASA / ESA. The published image guided colour and framing. The intensities come from calibrated [MAST](https://mast.stsci.edu/) observations.

The 629 × 535 field retains the full release framing at the Wide Field camera sampling of 0.1 arcsecond per pixel, with north 45.4° left of vertical. The calibrated drizzle products were integrated at four subpixel positions per output sample. Pattern matching showed a displacement in the oxygen image. A correction of (+5.38, +0.28) pixels in the sampling coordinates brought the median residual offsets below 0.05 pixel on 21 common oxygen patches and 45 nitrogen patches relative to hydrogen.

- F502N, 1000 seconds, emphasises [O III] in blue.
- F656N, 1300 seconds, emphasises Hα in green.
- F658N, 1200 seconds, emphasises [N II] in red.

White in each band mask marks samples with at most 1.5% of typical positive drizzle weight. Three F502N samples, one F656N sample and seven F658N samples use local interpolation from the same band. None lies farther than one pixel from support. A separate F656N-hits mask identifies 15 samples around sharp outliers without a matching peak in the other bands. A local Hα median suppresses those outliers.

The display uses signal-dependent smoothing, an asinh stretch and selective contrast adjustment in the bright gas. Colour balance shifts toward white in the strongest central emission. The faint orange lobes retain some mottling. The master and three registered grayscale layers are 16-bit PNGs. The layers show the stretched bands before colour mixing.

To reproduce, restore the FITS products to `hubble/src-images/` using the recorded URLs and SHA-256 hashes, place the 629 × 535 reference JPEG there as `official.jpg`, and run `python -I tools/combine_hubble5_laptop.py --reproject --export` from the workshop.
