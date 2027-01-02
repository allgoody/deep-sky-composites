# D268 · NGC 2110 (Hubble)

[Full image · 1460 × 1360](hubble-4-filters.png) · [Nucleus · 850 × 870](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.162.0/ngc-2110-hubble-layers.zip)

The 1460 × 1360 master covers 0.96′ × 0.90′ at 0.03962″ per pixel. The 850 × 870 detail is an exact crop beginning at (305, 245), with (0, 0) at upper left. North is 0° left of vertical.

The display focuses on the dusty inner disk. F814W supplies the structural base for all three display channels. F487N, F645N and F673N provide colour after stronger smoothing of narrowband noise. Where a narrowband spike lacks F814W support it is attenuated for display. This can soften genuine emission features. Residual speckles may remain.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=88.0474167+-7.4562222&fov=0.050833333333333335&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F487N + F814W, F645N + F814W and F673N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F487N | hst_15350_11_wfc3_uvis_f487n_idlx11_drc.fits | 0 | 784 | 21,583 |
| F645N | hst_15350_11_wfc3_uvis_f645n_idlx11_drc.fits | 0 | 160 | 29,170 |
| F673N | hst_15350_11_wfc3_uvis_f673n_idlx11_drc.fits | 0 | 443 | 14,901 |
| F814W | hst_15444_4p_acs_wfc_f814w_jdrw4p_drc.fits | 0 | 13 | 235 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
