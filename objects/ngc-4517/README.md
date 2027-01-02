# D395 · NGC 4517 (Hubble)

[Full image · 1294 × 1136](hubble-3-filters.png) · [Dust lane · 621 × 545](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.183.0/ngc-4517-hubble-layers.zip)

The 1294 × 1136 master covers 1.08′ × 0.95′ at 0.05″ per pixel. The 621 × 545 detail is an exact crop beginning at (336, 295), with (0, 0) at upper left. North is 0° left of vertical.

A foreground star with severe saturation lies outside this crop. The F225W seam is tapered to F606W scaled using estimated UV-to-optical ratios in the surrounding region. This display adjustment also softens genuine UV features in the affected band. The original measurements remain in the band layer.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=188.1899583+0.1150278&fov=0.06222222222222223&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F225W + F606W + F606W, F606W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F225W | hst_17717_01_wfc3_uvis_f225w_ifh801_drc.fits | 5 | 12,055 | 9,980 |
| F606W | hst_9765_28_acs_wfc_f606w_j8r328_drc.fits | 0 | 6 | 80 |
| F814W | hst_9765_28_acs_wfc_f814w_j8r328_drc.fits | 0 | 0 | 9 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
