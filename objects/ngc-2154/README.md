# D053 · NGC 2154 (Hubble)

[Full image · 1430 × 1730](hubble-3-filters.png) · [Central stars · 860 × 810](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.126.0/ngc-2154-hubble-layers.zip)

The 1430 × 1730 master covers 1.19′ × 1.44′ at 0.05″ per pixel. The 860 × 810 detail is an exact crop beginning at (245, 547), with (0, 0) at upper left. North is 0° left of vertical.

A selected central region of the cluster, seen in ACS optical and WFC3 ultraviolet light. A discordance mask identifies likely single-band artifacts, including streaks, with some risk of also suppressing genuine high-colour-contrast features. The Hubble survey mosaic is predominantly monochrome in the corresponding area and may share measurements. A near-vertical streak in F814W alone was guided by F555W in a narrow flagged strip. A second diagonal track appears in both optical measurements. Its per-band excess was estimated from local median profiles against adjacent rows and subtracted only for the display. Row masks identify the affected positions. Faint residuals are possible. The measured layers and control remain separate.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=89.4062083+-67.2637778&fov=0.06112499999999999&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_12257_42_wfc3_uvis_f336w_ibhy42_drc.fits | 0 | 3,490 | 4,708 |
| F555W | hst_9891_78_acs_wfc_f555w_j8ne78_drc.fits | 0 | 3,471 | 33,358 |
| F814W | hst_9891_78_acs_wfc_f814w_j8ne78_drc.fits | 0 | 2,634 | 30,092 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
