# D149 · NGC 3077 (Hubble)

[Full image · 2800 × 2610](hubble-3-filters.png) · [Dust and stars · 1470 × 1290](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.142.0/ngc-3077-hubble-layers.zip)

The 2800 × 2610 master covers 2.33′ × 2.17′ at 0.049931″ per pixel. The 1470 × 1290 detail is an exact crop beginning at (990, 388), with (0, 0) at upper left. North is 27° left of vertical.

This ACS crop is on the published orientation. It retains the dark lanes north of the central star-forming region and some fainter outer light. The galaxy extends beyond this field. Crowding and detector noise limit interpretation of the fine speckled background. The ESA/Hubble comparison shares ACS observations.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1028a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F475W, F606W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F475W | hst_10915_84_acs_wfc_f475w_j9ra84_drc.fits | 0 | 517 | 5,802 |
| F606W | hst_10915_84_acs_wfc_f606w_j9ra84_drc.fits | 1 | 153 | 1,532 |
| F814W | hst_10915_84_acs_wfc_f814w_j9ra84_drc.fits | 0 | 162 | 11,000 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
