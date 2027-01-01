# D106 · NGC 4731 (Webb)

[Full image · 3440 × 2490](webb-3-filters.png) · [Central bar · 1500 × 1240](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.135.0/ngc-4731-webb-layers.zip)

The 3440 × 2490 master covers 1.78′ × 1.29′ at 0.031″ per pixel. The 1500 × 1240 detail is an exact crop beginning at (990, 780), with (0, 0) at upper left. North is 55.7° right of vertical.

NIRCam shows the bar in the near infrared. The field is smaller than the full ESA optical portrait, omitting a saturated star below the bar. The display subtracts clipped local offsets measured along rows of each source image, mapped to the viewing grid. Broad residual stripes may remain. Original measurements, masks and control retain the recorded row pattern.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2422a/) comes from ESA/Hubble & NASA, D. Thilker. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F150W, F150W + F300M and F335M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F150W | jw03707-o096_t043_nircam_clear-f150w_i2d.fits | 40 | 22 | 75,675 |
| F300M | jw03707-o096_t043_nircam_clear-f300m_i2d.fits | 0 | 0 | 317 |
| F335M | jw03707-o096_t043_nircam_clear-f335m_i2d.fits | 0 | 1 | 33 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
