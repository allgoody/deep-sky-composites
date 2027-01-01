# D058 · NGC 4351 (Hubble)

[Full image · 3290 × 2330](hubble-4-filters.png) · [Central detail · 1480 × 1200](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.127.0/ngc-4351-hubble-layers.zip)

The 3290 × 2330 master covers 2.17′ × 1.54′ at 0.03962″ per pixel. The 1480 × 1200 detail is an exact crop beginning at (1310, 525), with (0, 0) at upper left. North is 0° left of vertical.

The ultraviolet bands trace bright clumps around the nucleus and disk. Supplementary F555W supplies visible light between those bands and F814W. The F275W sampling is shifted by under a pixel along each axis for stellar registration. The Pan-STARRS1 comparison contains masked patches in the brighter disk. Some stellar cores and detector marks remain imperfect. The ultraviolet sampling is noisy against the sky. The display smooths the signed low-signal background before applying the non-negative floor and reduces colour contrast there. Subtle detector streaks may remain. A linear depression visible in F336W is masked in the display and guided by the optical filters. The ultraviolet contribution is tapered near an oblique low-signal seam, with separate masks recording both regions. The control and individual channels preserve the native measurements.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=186.00625+12.2047778&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_18103_17_wfc3_uvis_f275w_ifoq17_drc.fits | 0 | 662 | 236 |
| F336W | hst_18103_17_wfc3_uvis_f336w_ifoq17_drc.fits | 0 | 518 | 25,508 |
| F555W | hst_18103_17_wfc3_uvis_f555w_ifoq17_drc.fits | 0 | 151 | 0 |
| F814W | hst_18103_17_wfc3_uvis_f814w_ifoq17_drc.fits | 0 | 297 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
