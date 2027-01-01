# D070 · NGC 6681 (Hubble)

[Full image · 2900 × 1890](hubble-4-filters.png) · [Cluster detail · 1100 × 1050](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.129.0/ngc-6681-hubble-layers.zip)

The 2900 × 1890 master covers 1.91′ × 1.25′ at 0.03962″ per pixel. The 1100 × 1050 detail is an exact crop beginning at (935, 334), with (0, 0) at upper left. North is 39.1° left of vertical.

The crop follows the area where the WFC3 filters and ACS F606W overlap. Position adjustments below one pixel refine registration between epochs. The brightest stars show diffraction lines, and some detector saturation remains. The display is representative colour. The published comparison uses a different rendering. Vertically extended high-contrast signals inconsistent with ACS F606W are guided by ACS in the display only, marked in the bleed masks. Red detector bleed and other saturated stellar colour artifacts may remain.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1215a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F390W, F555W + F606W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F390W | hst_12516_01_wfc3_uvis_f390w_ibqp01_drc.fits | 0 | 12 | 0 |
| F555W | hst_12516_01_wfc3_uvis_f555w_ibqp01_drc.fits | 0 | 117 | 0 |
| F606W | hst_10775_39_acs_wfc_f606w_j9l939_drc.fits | 0 | 4 | 0 |
| F814W | hst_12516_01_wfc3_uvis_f814w_ibqp01_drc.fits | 0 | 237 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
