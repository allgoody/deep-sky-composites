# D244 · NGC 5495 (Hubble)

[Full image · 2420 × 1534](hubble-4-filters.png) · [Spiral arms · 1161 × 736](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.158.0/ngc-5495-hubble-layers.zip)

The 2420 × 1534 master covers 1.60′ × 1.01′ at 0.03962″ per pixel. The 1161 × 736 detail is an exact crop beginning at (629, 399), with (0, 0) at upper left. North is 149° right of vertical.

This close view traces NGC 5495 from the ultraviolet to the near infrared. F814W guides the transition to the area outside infrared coverage. F336W with neighbouring optical measurements helps reduce vertical charge bleed at the bright star for display. Diffraction remains visible. Image correlation aligns the comparison.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2239a/) comes from ESA/Hubble & NASA, J. Greene Acknowledgement: R. Colombari. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F438W, F438W + F814W and F814W + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_13755_08_wfc3_uvis_f336w_icml08_drc.fits | 0 | 28 | 3,917 |
| F438W | hst_13755_08_wfc3_uvis_f438w_icml08_drc.fits | 9 | 164 | 85,278 |
| F814W | hst_13755_08_wfc3_uvis_f814w_icml08_drc.fits | 0 | 429 | 2,688 |
| F160W | hst_13755_08_wfc3_ir_f160w_icml08_drz.fits | 996,591 | 1 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
