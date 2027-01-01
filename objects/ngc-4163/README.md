# D054 · NGC 4163 (Hubble)

[Full image · 3740 × 1860](hubble-5-filters.png) · [Stellar detail · 1210 × 1040](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.126.0/ngc-4163-hubble-layers.zip)

The 3740 × 1860 master covers 3.12′ × 1.55′ at 0.05″ per pixel. The 1210 × 1040 detail is an exact crop beginning at (1290, 430), with (0, 0) at upper left. North is 61° left of vertical.

A resolved central field of NGC 4163. Optical F475W and F814W supply fine stellar structure, with three coarser infrared channels contributing longer-wavelength light. Tapered weighting at the boundary of the infrared detector reduces colour seams. Bright stars can carry diffraction features or saturation artifacts across different epochs.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/heic0819e/) comes from NASA, ESA, J. Dalcanton and B. Williams (University of Washington). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F475W, F814W and F127M + F139M + F153M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F475W | hst_10915_1l_acs_wfc_f475w_j9ra1l_drc.fits | 0 | 35 | 0 |
| F814W | hst_10915_1l_acs_wfc_f814w_j9ra1l_drc.fits | 0 | 19 | 0 |
| F127M | hst_16162_10_wfc3_ir_f127m_ied310_drz.fits | 2,610,535 | 51 | 0 |
| F139M | hst_16162_10_wfc3_ir_f139m_ied310_drz.fits | 2,611,676 | 45 | 0 |
| F153M | hst_16162_10_wfc3_ir_f153m_ied310_drz.fits | 2,611,051 | 48 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
