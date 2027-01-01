# D118 · NGC 6293 (Hubble)

[Full image · 2634 × 1750](hubble-3-filters.png) · [Cluster detail · 1160 × 1110](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.137.0/ngc-6293-hubble-layers.zip)

The 2634 × 1750 master covers 1.74′ × 1.16′ at 0.03962″ per pixel. The 1160 × 1110 detail is an exact crop beginning at (735, 293), with (0, 0) at upper left. North is 37.5° left of vertical.

The display fits one detector segment between gaps. At narrow vertical red or green excursions, F390W provides a measured display guide. The bleed masks show these positions. Saturation, residual bleed and diffraction affect the brightest stars and cluster colours. The comparison uses a lower resolution survey with saturated cores.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=257.543375+-26.58175&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F390W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F390W | hst_12516_04_wfc3_uvis_f390w_ibqp04_drc.fits | 0 | 40 | 0 |
| F555W | hst_12516_04_wfc3_uvis_f555w_ibqp04_drc.fits | 0 | 211 | 0 |
| F814W | hst_12516_04_wfc3_uvis_f814w_ibqp04_drc.fits | 0 | 320 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
