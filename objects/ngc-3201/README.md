# D232 · NGC 3201 (Hubble)

[Full image · 3680 × 3400](hubble-5-filters.png) · [Cluster stars · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.156.0/ngc-3201-hubble-layers.zip)

The 3680 × 3400 master covers 2.43′ × 2.25′ at 0.03962″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (1085, 1075), with (0, 0) at upper left. North is 20.4° left of vertical.

This close view of NGC 3201 combines three ultraviolet and blue filters with two optical measurements. F606W guides suppression of streaks in F438W. Genuine stellar peaks may be softened. The optical bands also guide edge transitions. The ESA comparison includes a small translation measured by image correlation.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1804a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W, F438W + F606W and F606W + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_02_wfc3_uvis_f275w_icau02_drc.fits | 643 | 11,241 | 0 |
| F336W | hst_13297_01_wfc3_uvis_f336w_icau01_drc.fits | 0 | 2,771 | 0 |
| F438W | hst_13297_02_wfc3_uvis_f438w_icau02_drc.fits | 408,965 | 11,087 | 0 |
| F606W | hst_10775_46_acs_wfc_f606w_j9l946_drc.fits | 0 | 12 | 0 |
| F814W | hst_10775_46_acs_wfc_f814w_j9l946_drc.fits | 0 | 19 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
