# D269 · NGC 1953 (Hubble)

[Full image · 3030 × 2740](hubble-3-filters.png) · [Cluster stars · 1440 × 1140](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.162.0/ngc-1953-hubble-layers.zip)

The 3030 × 2740 master covers 2.00′ × 1.81′ at 0.03962″ per pixel. The 1440 × 1140 detail is an exact crop beginning at (810, 785), with (0, 0) at upper left. North is 0° left of vertical.

F475W covers a separate parallel field. Of the three contributing bands, all three are available except at 29 pixels where two are available. The display combines ultraviolet and infrared stellar colour with F656N in red. The streak in F656N is attenuated by comparison with F814W and F336W. This can soften genuine emission. Diffraction remains visible.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=81.365875+-68.8383056&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W, F336W + F814W and F656N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_14710_05_wfc3_uvis_f336w_id6i05_drc.fits | 0 | 636 | 0 |
| F656N | hst_14710_05_wfc3_uvis_f656n_id6i05_drc.fits | 20 | 11,927 | 125,520 |
| F814W | hst_14710_05_wfc3_uvis_f814w_id6i05_drc.fits | 9 | 1,721 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
