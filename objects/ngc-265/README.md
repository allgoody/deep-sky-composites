# D137 · NGC 265 (Hubble)

[Full image · 1548 × 1548](hubble-3-filters.png) · [Cluster detail · 1040 × 940](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.140.0/ngc-265-hubble-layers.zip)

The 1548 × 1548 master covers 1.29′ × 1.29′ at 0.05″ per pixel. The 1040 × 940 detail is an exact crop beginning at (302, 305), with (0, 0) at upper left. North is 26° right of vertical.

The reference centre metadata falls near the ACS chip join, about 55 arcseconds from NGC 265. This grid uses the catalogue position of the cluster. Only the comparison is aligned using the measured star field, with 4,360 inliers in the F555W matching test (median nearest matched peak distance about 0.52 pixel). The ESA comparison shares ACS observations. Bright stars show diffraction and saturation.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/heic0603b/) comes from European Space Agency & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_10126_01_acs_wfc_f435w_j90601_drc.fits | 0 | 3,321 | 0 |
| F555W | hst_10126_01_acs_wfc_f555w_j90601_drc.fits | 17 | 77 | 0 |
| F814W | hst_10126_01_acs_wfc_f814w_j90601_drc.fits | 12 | 53 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
