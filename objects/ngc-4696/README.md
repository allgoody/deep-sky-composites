# D167 · NGC 4696 (Hubble)

[Full image · 1984 × 1584](hubble-4-filters.png) · [Emission filaments · 920 × 840](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.145.0/ngc-4696-hubble-layers.zip)

The 1984 × 1584 master covers 1.31′ × 1.05′ at 0.03962″ per pixel. The 920 × 840 detail is an exact crop beginning at (615, 438), with (0, 0) at upper left. North is 0° left of vertical.

To show the filaments against the bright bulge, the final colour image adds a red-weighted view of the F665N residual after subtracting a local linear fit to F814W. The fit uses a slope of 0.07898357 and an intercept of 0.00001855. This is an illustrative continuum subtraction. Differences in stellar colour and detector response can leave residuals. The recorded layers and control remain unchanged.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/heic1621a/) comes from NASA, ESA/Hubble, A. Fabian. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F467M, F814W and F665N + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F467M | hst_13821_02_wfc3_uvis_f467m_icle02_drc.fits | 0 | 0 | 1,821 |
| F665N | hst_13821_03_wfc3_uvis_f665n_icle03_drc.fits | 0 | 0 | 0 |
| F814W | hst_13821_02_wfc3_uvis_f814w_icle02_drc.fits | 0 | 1 | 26 |
| F160W | hst_11219_62_wfc3_ir_f160w_i9zl62_drz.fits | 0 | 0 | 14 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
