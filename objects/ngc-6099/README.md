# D088 · NGC 6099 (Hubble)

[Full image · 2340 × 2040](hubble-5-filters.png) · [Nuclear detail · 1260 × 1040](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.132.0/ngc-6099-hubble-layers.zip)

The 2340 × 2040 master covers 1.55′ × 1.35′ at 0.03962″ per pixel. The 1260 × 1040 detail is an exact crop beginning at (344, 774), with (0, 0) at upper left. North is 0° left of vertical.

NGC 6099 is the lower-left galaxy. Its neighbour NGC 6098 lies upper right. The four GO 18189 filters have a gap that also affects the neighbouring galaxy. A WFC3 F475W cutout from GO 17177 provides alternate-angle support. It guides the display at low support, scaled to the local colour balance using nearby overlap. The guide masks flag this transition. Faint residual streaks, isolated detector marks and changes in grain can reveal the join, and guide colours should not be interpreted photometrically. The comparison shows the corresponding sky area from Pan-STARRS1.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=243.8981667+19.4533889&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F555W, F555W + F621M and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_18189_03_wfc3_uvis_f336w_ifrn03_drc.fits | 67,094 | 192 | 733 |
| F555W | hst_18189_02_wfc3_uvis_f555w_ifrn02_drc.fits | 64,916 | 104 | 443 |
| F621M | hst_18189_02_wfc3_uvis_f621m_ifrn02_drc.fits | 64,952 | 109 | 822 |
| F814W | hst_18189_03_wfc3_uvis_f814w_ifrn03_drc.fits | 65,539 | 84 | 578 |
| F475W | F475W.fits | 68,621 | 1,471 | 20,795 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
