# D306 · IC 700 (Webb)

[Full image · 631 × 373](webb-3-filters.png) · [Infrared knot · 288 × 263](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.168.0/ic-700-webb-layers.zip)

The 631 × 373 master covers 1.17′ × 0.69′ at 0.11092″ per pixel. The 288 × 263 detail is an exact crop beginning at (264, 13), with (0, 0) at upper left. North is 49.2° left of vertical.

The mid-infrared image traces warm dust and aromatic emission. Compact points retain the Webb diffraction pattern. The optical comparison traces the stellar disk. The bright knot is near one end of the galaxy. The outer extension reaches the left edge of the available infrared field.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=172.309+20.5811111&fov=0.041944444444444444&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F770W, F1130W and F1800W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F770W | jw07041-o050_t014_miri_f770w_i2d.fits | 151 | 8 | 38 |
| F1130W | jw07041-o050_t014_miri_f1130w_i2d.fits | 0 | 4 | 321 |
| F1800W | jw07041-o050_t014_miri_f1800w_i2d.fits | 65 | 1 | 65 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
