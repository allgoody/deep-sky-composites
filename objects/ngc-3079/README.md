# D276 · NGC 3079 (Webb)

[Full image · 888 × 700](webb-4-filters.png) · [Dust lane · 506 × 424](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.163.0/ngc-3079-webb-layers.zip)

The 888 × 700 master covers 1.64′ × 1.29′ at 0.11092″ per pixel. The 506 × 424 detail is an exact crop beginning at (128, 113), with (0, 0) at upper left. North is 42.5° right of vertical.

Four Webb MIRI filters trace infrared emission along the central dust lane. F560W contributes blue, F770W and F1500W green, and F1800W red. Where F770W is missing, the remaining bands guide display. The optical comparison traces different material.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/opo0128b/) comes from NASA / ESA , Gerald Cecil (University of North Carolina), Sylvain Veilleux (University of Maryland), Joss Bland-Hawthorn (Anglo-Australian Observatory), and Alex Filippenko (University of California at Berkeley). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F560W, F770W + F1500W and F1800W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F560W | jw05627-o017_t026_miri_f560w_i2d.fits | 3 | 9 | 126 |
| F770W | jw05627-o017_t026_miri_f770w_i2d.fits | 76 | 0 | 0 |
| F1500W | jw05627-o017_t026_miri_f1500w_i2d.fits | 3 | 0 | 0 |
| F1800W | jw05627-o017_t026_miri_f1800w_i2d.fits | 3 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
