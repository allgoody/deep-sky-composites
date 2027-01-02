# D353 · NGC 1309 (Hubble)

[Full image · 3740 × 3420](hubble-4-filters.png) · [Inner spiral · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.176.0/ngc-1309-hubble-layers.zip)

The 3740 × 3420 master covers 3.12′ × 2.85′ at 0.05″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (1115, 1085), with (0, 0) at upper left. North is 3° left of vertical.

This field shows the central region within the available detector footprint. Colours depend on the assigned bands and can differ from the reference. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries. F160W contributes to red only within the smaller infrared field. F814W supplies the red channel elsewhere.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/opo0607c/) comes from NASA , ESA , The Hubble Heritage Team, ( STScI / AURA ) and A. Riess ( STScI. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W, F555W and F814W + F814W + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_10711_01_acs_wfc_f435w_j9ee01_drc.fits | 0 | 74 | 1,626 |
| F555W | hst_10497_08_acs_wfc_f555w_j9cb08_drc.fits | 0 | 76 | 1,150 |
| F814W | hst_10497_12_acs_wfc_f814w_j9cb12_drc.fits | 0 | 30 | 632 |
| F160W | hst_11570_20_wfc3_ir_f160w_ib1f20_drz.fits | 5,863,375 | 2 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
