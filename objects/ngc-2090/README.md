# D142 · NGC 2090 (Webb)

[Full image · 3410 × 1720](webb-3-filters.png) · [Central disk · 1680 × 1380](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.141.0/ngc-2090-webb-layers.zip)

The 3410 × 1720 master covers 1.76′ × 0.89′ at 0.031″ per pixel. The 1680 × 1380 detail is an exact crop beginning at (810, 114), with (0, 0) at upper left. North is 80.5° left of vertical.

This NIRCam-only view uses F150W, F300M and F335M. To show excess F335M emission the red display component subtracts part of the normalized F300M blend. It is not a calibrated feature map. Clipped local row offsets in each input are reduced only in the display. A faint upright detector trace near the upper left and residual granularity may remain. The field excludes the bright saturated star near the top of the comparison. The ESA image includes longer wavelengths.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esawebb.org/images/potm2411a/) comes from ESA/Webb, NASA & CSA, A. Leroy. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F150W, F150W + F300M and F335M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F150W | jw03707-o022_t013_nircam_clear-f150w_i2d.fits | 38 | 1 | 1,168 |
| F300M | jw03707-o022_t013_nircam_clear-f300m_i2d.fits | 0 | 0 | 0 |
| F335M | jw03707-o022_t013_nircam_clear-f335m_i2d.fits | 0 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
