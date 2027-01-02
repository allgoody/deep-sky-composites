# D317 · NGC 7090 (Hubble)

[Full image · 3442 × 2320](hubble-4-filters.png) · [Star formation · 1510 × 1113](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.170.0/ngc-7090-hubble-layers.zip)

The 3442 × 2320 master covers 2.87′ × 1.93′ at 0.05″ per pixel. The 1510 × 1113 detail is an exact crop beginning at (966, 603), with (0, 0) at upper left. North is 124° left of vertical.

This field shows the central region within the available detector footprint. Colours depend on the assigned bands and can differ from the reference. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries. F658N contributes to red to highlight emission regions.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1237a/) comes from ESA/Hubble & NASA Acknowledgement: R. Tugral. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F606W, F625W + F814W and F658N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F606W | hst_12546_93_acs_wfc_f606w_jbt193_drc.fits | 1 | 540 | 5,908 |
| F625W | hst_10416_04_acs_wfc_f625w_j95x04_drc.fits | 7,772 | 24 | 238 |
| F658N | hst_10416_04_acs_wfc_f658n_j95x04_drc.fits | 7,858 | 6 | 31,424 |
| F814W | hst_12546_93_acs_wfc_f814w_jbt193_drc.fits | 0 | 606 | 7,480 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
