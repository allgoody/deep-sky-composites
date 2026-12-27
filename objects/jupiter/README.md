# Jupiter in the near infrared

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [jupiter-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/jupiter-webb-layers.zip) (20 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

Webb NIRCam • 27 July 2022 • 1,576 × 1,496 px • three filters • false colour

## Inputs

JWST ERS 1373, target 006, obtained from MAST. F150W2+F164N (blue cloud structure) and F360M (red auroral and storm signal) were acquired together during observation 006 between 10:24:18 and 10:36:18 UTC. F212N (green, mostly broad colour) is from observation 008 between 10:51:50 and 11:00:26 UTC. The comparison lists a rounded blue wavelength of 1.5 µm. Here the blocking filter F150W2 is paired with F164N at 1.64 µm. These are three combined calibrated images plus the 20 contributing calibrated detector frames for observation 006, four dithers of four short-wave chips and one long-wave chip. Dither frames and their combined images are overlapping products of the same observations. Input checksums and provenance are under webb/src-images and its dithers folder.

## Processing and limits

Run the workshop interpreter with `-I tools/combine_week2_jupiter.py --export` from the workshop root after restoring all inputs. The script maps each celestial WCS to a common moving-target grid at F164N sampling. A first-order oblate-disc longitude correction of 0.0394 radians per dither interval follows displacement of the Great Red Spot. The later green mosaic uses a fitted 8.75-interval offset. Corrections taper near the limb. Detector samples rejected for use by the pipeline or lacking finite flux are excluded. Remaining slopes may include partially saturated ramps. Robust combination of the individual calibrated frames with feathered detector edges preserves bright moving knots that the standard combined images can reject. Those combined images supply fallback coverage. Each channel is compressed before a colour mix, local contrast and a soft highlight roll-off. The later green band receives less weight across the cloud belts.

The layers contain aligned, stretched measurements, with unavailable positions at zero. White in each mask means unavailable. Missing totals are 3,852 pixels in F164N, 2,228 in F212N and 120,317 in F360M. Most are in the sky around the planet. Of the 122,545 positions missing at least one band, 2,294 lie inside the nominal 720 × 670 pixel semiaxes. Small near-planet holes receive same-band interpolation for display. At the saturated polar rim the display also blends in the measured F212N shape with an approximate three-pixel radial adjustment along the vertical axis. This estimates the missing red colour. Farther out, unsupported channel signal is zero. In measured-only.png the union of all three masks is black. Residual timing, detector edges and colour differences remain most visible at the limbs, above the Great Red Spot and along the southern aurora. No quantitative wind or brightness measurements should be made from this rendering.

## Comparison

[Webb Jupiter auroras](https://esawebb.org/images/jupiter-auroras1/) • NASA, ESA, Jupiter ERS Team. Image processing by Judy Schmidt. The released picture is a separate comparison. All composite pixels derive from the archival detector data.

