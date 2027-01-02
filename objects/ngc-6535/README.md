# D263 · NGC 6535 (Hubble)

[Full image · 3284 × 3140](hubble-5-filters.png) · [Cluster stars · 1490 × 1270](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.161.0/ngc-6535-hubble-layers.zip)

The 3284 × 3140 master covers 2.17′ × 2.07′ at 0.03962″ per pixel. The 1490 × 1270 detail is an exact crop beginning at (901, 915), with (0, 0) at upper left. North is 94° left of vertical.

Five Hubble filters sample this crowded cluster. Registered F606W and F814W guide the ultraviolet detector edges. Fainter stars can be lost in the sky cut. Diffraction remains visible around the brightest stars. Image correlation registers the comparison.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1452a/) comes from ESA/Hubble & NASA Acknowledgement: Gilles Chapdelaine. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F438W + F275W + F606W, F438W + F606W and F606W + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_0u_wfc3_uvis_f275w_icau0u_drc.fits | 15 | 9,174 | 0 |
| F336W | hst_13297_0u_wfc3_uvis_f336w_icau0u_drc.fits | 17 | 3,768 | 0 |
| F438W | hst_13297_0v_wfc3_uvis_f438w_icau0v_drc.fits | 242,279 | 12,134 | 0 |
| F606W | hst_10775_35_acs_wfc_f606w_j9l935_drc.fits | 0 | 0 | 0 |
| F814W | hst_10775_35_acs_wfc_f814w_j9l935_drc.fits | 0 | 2 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
