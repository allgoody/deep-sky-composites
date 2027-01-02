# D340 · NGC 3432 (Hubble)

[Full image · 2912 × 2936](hubble-4-filters.png) · [Star formation · 1397 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.174.0/ngc-3432-hubble-layers.zip)

The 2912 × 2936 master covers 2.43′ × 2.45′ at 0.05″ per pixel. The 1397 × 1250 detail is an exact crop beginning at (757, 843), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Colours depend on the assigned bands and can differ from the reference. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries. F606W and F814W guide the region where the H-alpha and F625W visits lack coverage. The red channel includes H-alpha. Isolated F625W excursions in the overlap region are suppressed when both deep exposures show a substantially fainter signal.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=163.1297083+36.6187778&fov=0.06222222222222223&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F606W, F606W + F814W + F625W and F814W + F658N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F606W | hst_15922_02_acs_wfc_f606w_je0y02_drc.fits | 55,343 | 1,081 | 15,077 |
| F625W | hst_9892_21_acs_wfc_f625w_j8og21_drc.fits | 202,059 | 16,589 | 148,209 |
| F658N | hst_9892_21_acs_wfc_f658n_j8og21_drc.fits | 209,969 | 1,363 | 39,449 |
| F814W | hst_15922_02_acs_wfc_f814w_je0y02_drc.fits | 55,554 | 1,507 | 12,186 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
