# D065 · NGC 3741 (Hubble)

[Full image · 2300 × 1890](hubble-5-filters.png) · [Stellar detail · 1270 × 943](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.128.0/ngc-3741-hubble-layers.zip)

The 2300 × 1890 master covers 1.52′ × 1.25′ at 0.03962″ per pixel. The 1270 × 943 detail is an exact crop beginning at (735, 646), with (0, 0) at upper left. North is 0° left of vertical.

The display combines optical ACS filters, ultraviolet and optical WFC3 data, and a narrow Hα-sensitive measurement. No continuum subtraction is applied. Bright point sources may differ between epochs. The blue and red broadband observations help trace the resolved stellar population. Two faint rings near bright stars are prominent in F555W alone. Their nature is uncertain. A masked low-frequency adjustment reduces excess F555W where the neighboring broad optical filters do not show matching signal. This can also attenuate genuine single-band diffuse features. The F555W sampling includes a small residual stellar alignment adjustment. Single-filter masks also flag supported positions where a high excursion relative to the broadband guide was replaced with the guide signal in the display only. Real high-contrast emission in an individual channel may be reduced.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=174.02575+45.2836389&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F218W + F475W, F555W and F657N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F218W | hst_16316_43_wfc3_uvis_f218w_iec043_drc.fits | 0 | 314 | 25,751 |
| F475W | hst_10915_0t_acs_wfc_f475w_j9ra0t_drc.fits | 62,812 | 153 | 2,805 |
| F555W | hst_16316_77_wfc3_uvis_f555w_iec077_drc.fits | 0 | 149 | 815 |
| F657N | hst_16316_76_wfc3_uvis_f657n_iec076_drc.fits | 0 | 210 | 2,716 |
| F814W | hst_10915_0t_acs_wfc_f814w_j9ra0t_drc.fits | 62,698 | 158 | 2,708 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
