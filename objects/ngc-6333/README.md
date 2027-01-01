# D089 · NGC 6333 (Hubble)

[Full image · 2670 × 2070](hubble-3-filters.png) · [Cluster detail · 1190 × 1080](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.132.0/ngc-6333-hubble-layers.zip)

The 2670 × 2070 master covers 2.23′ × 1.73′ at 0.05″ per pixel. The 1190 × 1080 detail is an exact crop beginning at (741, 540), with (0, 0) at upper left. North is 110° left of vertical.

The three ACS observations have a common detector gap. Older WFPC2 F555W and F814W (suffix pc) supply overlapping measurements after offsets below a pixel. Colour in the ACS gap is a display approximation using the older green and near-infrared exposures, including an extrapolated blue estimate. The WFPC2 flags identify each substitution and the no-measurement mask identifies five positions without data, left black. Residual shifts between epochs, grain changes, diffraction, detector marks, bleed and saturation are visible at the brightest stars. The comparison may share ACS observations.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/heic1205a/) comes from NASA & ESA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_10573_13_acs_wfc_f435w_j9d613_drc.fits | 142,031 | 288 | 0 |
| F555W | hst_10573_13_acs_wfc_f555w_j9d613_drc.fits | 131,513 | 1,132 | 0 |
| F814W | hst_10573_13_acs_wfc_f814w_j9d613_drc.fits | 131,492 | 726 | 0 |
| F555Wpc | hst_5366_03_wfpc2_pc_f555w_u28q03_drz.fits | 661,777 | 32 | 0 |
| F814Wpc | hst_5366_03_wfpc2_pc_f814w_u28q03_drz.fits | 660,898 | 34 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
