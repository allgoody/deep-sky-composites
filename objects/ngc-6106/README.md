# D072 · NGC 6106 (Webb)

[Full image · 425 × 441](webb-3-filters.png) · [Nuclear dust · 230 × 219](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.129.0/ngc-6106-webb-layers.zip)

The 425 × 441 master covers 0.79′ × 0.82′ at 0.11092″ per pixel. The 230 × 219 detail is an exact crop beginning at (110, 73), with (0, 0) at upper left. North is 17.4° right of vertical.

The MIRI BRIGHTSKY observations target 2024ahv in NGC 6106, near its nucleus. The field covers only the core and inner structure. Longer wavelengths have lower angular resolution. The raw F2550W field shows a strong background gradient. To flatten the display, the recipe fits a robust cubic sky surface in F1800W and F2550W. The fit includes a smoothed F1280W structure term that is excluded when subtracting the spatial background. This adjustment can suppress broad emission and leave residual edge colour. The individual layers and control remain independent of it. A compact green source toward the upper left of centre has coincident peaks in both shorter bands. No source classification is inferred.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=244.6965417+7.4108889&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F1280W, F1800W and F2550W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F1280W | jw09105-o003_t001_miri_f1280w-brightsky_i2d.fits | 0 | 0 | 0 |
| F1800W | jw09105-o003_t001_miri_f1800w-brightsky_i2d.fits | 0 | 0 | 0 |
| F2550W | jw09105-o003_t001_miri_f2550w-brightsky_i2d.fits | 0 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
