# D238 · NGC 2770 (Hubble)

[Full image · 3740 × 3420](hubble-4-filters.png) · [Spiral arms · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.157.0/ngc-2770-hubble-layers.zip)

The 3740 × 3420 master covers 2.47′ × 2.26′ at 0.03962″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (1115, 1085), with (0, 0) at upper left. North is 16.1° right of vertical.

Dithered exposures and visits sample different detector positions. F555W, F625W and F814W guide the display near gaps, using the local colour ratio in overlapping measured regions. Smoothing attenuates noise in faint areas. The ESA comparison includes a small alignment translation.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2001a/) comes from ESA/Hubble & NASA, A. Filippenko. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F438W, F555W + F625W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F438W | hst_14668_07_wfc3_uvis_f438w_id9607_drc.fits | 223,866 | 4,539 | 358,691 |
| F555W | hst_15166_05_wfc3_uvis_f555w_idi105_drc.fits | 407,883 | 4,321 | 24,200 |
| F625W | hst_14668_07_wfc3_uvis_f625w_id9607_drc.fits | 220,515 | 2,560 | 10,489 |
| F814W | hst_14668_47_wfc3_uvis_f814w_id9647_drc.fits | 145,362 | 2,800 | 17,768 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
