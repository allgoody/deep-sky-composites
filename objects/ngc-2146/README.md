# D222 · NGC 2146 (Hubble)

[Full image · 710 × 704](hubble-4-filters.png) · [Dust lane · 340 × 337](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.154.0/ngc-2146-hubble-layers.zip)

The 710 × 704 master covers 1.52′ × 1.51′ at 0.1283″ per pixel. The 340 × 337 detail is an exact crop beginning at (185, 183), with (0, 0) at upper left. North is 79.5° right of vertical.

This infrared view emphasizes the excess of F128N above a scaled F110W and F160W continuum in warm tones. The F160W to F110W ratio darkens dust lanes in the display. This mapping is illustrative and cannot isolate a single emission line.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1134a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F110W, F128N + F160W and F164N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F110W | hst_12206_04_wfc3_ir_f110w_ibjf04_drz.fits | 0 | 0 | 0 |
| F128N | hst_12206_04_wfc3_ir_f128n_ibjf04_drz.fits | 0 | 0 | 0 |
| F160W | hst_12206_04_wfc3_ir_f160w_ibjf04_drz.fits | 0 | 0 | 0 |
| F164N | hst_12206_04_wfc3_ir_f164n_ibjf04_drz.fits | 1 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
