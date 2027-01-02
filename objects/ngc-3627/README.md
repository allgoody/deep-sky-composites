# D324 · NGC 3627 (Webb)

[Full image · 1820 × 3190](webb-5-filters.png) · [Infrared detail · 1210 × 1360](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.171.0/ngc-3627-webb-layers.zip)

The 1820 × 3190 master covers 1.91′ × 3.34′ at 0.0629″ per pixel. The 1210 × 1360 detail is an exact crop beginning at (331, 585), with (0, 0) at upper left. North is 22° right of vertical.

The NIRCam 3 micron image traces stars and the MIRI bands trace warm dust. The ESA comparison shares observations. The NIRCam pixel scale is finer than the intrinsic MIRI resolution. Sparse missing MIRI samples are bridged with the available measurements.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esawebb.org/images/weic2403n/) comes from NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F300M, F300M + F1000W + F2100W and F770W + F1130W + F2100W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F300M | jw02107-o029_t011_nircam_clear-f300m_i2d.fits | 0 | 0 | 56,381 |
| F770W | jw02107-o011_t011_miri_f770w_i2d.fits | 0 | 0 | 0 |
| F1000W | jw02107-o011_t011_miri_f1000w_i2d.fits | 0 | 0 | 0 |
| F1130W | jw02107-o011_t011_miri_f1130w_i2d.fits | 2 | 0 | 23 |
| F2100W | jw02107-o011_t011_miri_f2100w_i2d.fits | 194 | 6 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
