# D076 · NGC 6717 (Hubble)

[Full image · 2840 × 2000](hubble-4-filters.png) · [Cluster detail · 1250 × 1130](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.130.0/ngc-6717-hubble-layers.zip)

The 2840 × 2000 master covers 1.88′ × 1.32′ at 0.03962″ per pixel. The 1250 × 1130 detail is an exact crop beginning at (810, 422), with (0, 0) at upper left. North is 36.7° right of vertical.

An extended negative pedestal in the ACS F606W observation is excluded with a 14-pixel margin. ACS-only diagonal streaks and isolated peaks are suppressed using aligned measurements from the ultraviolet and blue filters in the display. Differences in epoch, saturation, diffraction, detector marks and crowding affect colour. The ESA/Hubble view may share exposures.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2136a/) comes from ESA/Hubble and NASA, A. Sarajedini. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W, F438W and F606W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_41_wfc3_uvis_f275w_icau41_drc.fits | 3 | 3,123 | 28,091 |
| F336W | hst_13297_40_wfc3_uvis_f336w_icau40_drc.fits | 6 | 1,611 | 21,586 |
| F438W | hst_13297_41_wfc3_uvis_f438w_icau41_drc.fits | 80,893 | 9,144 | 62,733 |
| F606W | hst_10775_40_acs_wfc_f606w_j9l940_drc.fits | 584,640 | 12 | 2,321 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
