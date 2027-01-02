# D287 · NGC 1559 (Webb)

[Full image · 3740 × 3420](webb-4-filters.png) · [Inner spiral · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.165.0/ngc-1559-webb-layers.zip)

The 3740 × 3420 master covers 1.93′ × 1.77′ at 0.031″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (1115, 1085), with (0, 0) at upper left. North is 74.7° left of vertical.

The 3.0 and 3.35 micron NIRCam measurements resolve stellar and aromatic detail. MIRI observations at 7.7 and 21 microns emphasise the dust. F187N is excluded because it shows strong horizontal readout structure. The comparison and composite share observations. Some peripheral MIRI pixels have no mid-infrared coverage (0.85 percent). Each NIRCam band also lacks eight individual samples. Every pixel has at least one measured band.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esawebb.org/images/potm2402a/) comes from ESA/Webb, NASA & CSA, A. Leroy, J. Lee and the PHANGS Team. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F300M, F335M + F770W and F770W + F2100W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F300M | jw03707-o014_t008_nircam_clear-f300m_i2d.fits | 8 | 0 | 519 |
| F335M | jw03707-o014_t008_nircam_clear-f335m_i2d.fits | 8 | 0 | 9 |
| F770W | jw03707-o013_t008_miri_f770w_i2d.fits | 108,075 | 0 | 12 |
| F2100W | jw03707-o013_t008_miri_f2100w_i2d.fits | 107,732 | 0 | 21 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
