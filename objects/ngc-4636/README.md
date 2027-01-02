# D336 · NGC 4636 (Hubble)

[Full image · 2270 × 2120](hubble-3-filters.png) · [Inner galaxy · 1089 × 1017](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.173.0/ngc-4636-hubble-layers.zip)

The 2270 × 2120 master covers 1.50′ × 1.40′ at 0.03962″ per pixel. The 1089 × 1017 detail is an exact crop beginning at (590, 551), with (0, 0) at upper left. North is 0° left of vertical.

The F110W infrared exposure bridges the central detector gap shared by the two ultraviolet bands. The UV layers are smoothed to reduce background noise. Details and colours near the nucleus are limited by the infrared sampling.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=190.707625+2.6877778&fov=0.050833333333333335&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F225W + F336W + F110W, F336W + F110W and F110W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F225W | hst_11583_02_wfc3_uvis_f225w_ib6g02_drc.fits | 71,267 | 126 | 20,036 |
| F336W | hst_11583_02_wfc3_uvis_f336w_ib6g02_drc.fits | 71,384 | 133 | 1,790 |
| F110W | hst_17446_20_wfc3_ir_f110w_if7r20_drz.fits | 0 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
