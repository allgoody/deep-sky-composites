# D246 · NGC 2537 (Hubble + Webb)

[Full image · 900 × 895](webb-hubble-5-filters.png) · [Infrared knots · 520 × 535](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.158.0/ngc-2537-webb-layers.zip)

The 900 × 895 master covers 1.66′ × 1.65′ at 0.11092″ per pixel. The 520 × 535 detail is an exact crop beginning at (170, 122), with (0, 0) at upper left. North is 0° left of vertical.

Hubble F606W traces the stars, while four Webb MIRI filters supply the mid-infrared structure. Optical measurements guide the display near MIRI edges. The faint loop near the upper edge may be an optical reflection. The revised MIRI products have been independently retrieved twice and verified by SHA-256.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble and NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=123.311+45.9898056&fov=0.041944444444444444&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F606W, F606W + F560W and F1000W + F1500W + F2100W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F606W | hst_15446_0r_acs_wfc_f606w_jdrz0r_drc.fits | 1 | 778 | 3,583 |
| F560W | jw07040-o027_t027_miri_f560w_i2d.fits | 171,357 | 19 | 1,989 |
| F1000W | jw07040-o027_t027_miri_f1000w_i2d.fits | 171,553 | 10 | 115 |
| F1500W | jw07040-o027_t027_miri_f1500w_i2d.fits | 171,670 | 34 | 75 |
| F2100W | jw07040-o027_t027_miri_f2100w_i2d.fits | 171,612 | 9 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
