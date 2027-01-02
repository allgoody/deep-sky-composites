# D179 · NGC 17 (Hubble)

[Full image · 2960 × 2780](hubble-4-filters.png) · [Inner spiral · 1390 × 1120](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.147.0/ngc-17-hubble-layers.zip)

The 2960 × 2780 master covers 1.95′ × 1.84′ at 0.03962″ per pixel. The 1390 × 1120 detail is an exact crop beginning at (811, 451), with (0, 0) at upper left. North is 111° left of vertical.

The ultraviolet and optical bands highlight the compact nucleus and the stream extending below it. The F814W field also bridges a narrow gap in the other images. Background grain and a change of colour may remain across that join.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/heic0810an/) comes from NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F555W, F555W and F814W + F665N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_14066_01_wfc3_uvis_f336w_icx101_drc.fits | 0 | 2 | 516 |
| F555W | hst_14066_01_wfc3_uvis_f555w_icx101_drc.fits | 0 | 6 | 24 |
| F665N | hst_14066_01_wfc3_uvis_f665n_icx101_drc.fits | 0 | 54 | 642,106 |
| F814W | hst_10592_01_acs_wfc_f814w_j9cv01_drc.fits | 5 | 476 | 12,806 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
