# D216 · NGC 1194 (Hubble + Webb)

[Full image · 438 × 344](webb-hubble-5-filters.png) · [Nuclear detail · 244 × 220](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.153.0/ngc-1194-webb-layers.zip)

The 438 × 344 master covers 0.81′ × 0.64′ at 0.11092″ per pixel. The 244 × 220 detail is an exact crop beginning at (106, 85), with (0, 0) at upper left. North is 0° left of vertical.

Hubble infrared exposures trace the host galaxy around the intense mid-infrared nucleus seen by Webb. A small registration adjustment places the Hubble nucleus at the centroid of the Webb peaks. The display still shows substantial diffraction. Saturation leaves a few MIRI samples unmeasured, so the Hubble bands guide the display where coverage ends.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble and NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=45.954625+-1.10375&fov=0.041944444444444444&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F110W, F160W and F560W + F770W + F1500W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F110W | hst_12185_01_wfc3_ir_f110w_ibig01_drz.fits | 0 | 0 | 0 |
| F160W | hst_12185_01_wfc3_ir_f160w_ibig01_drz.fits | 0 | 0 | 0 |
| F560W | jw07140-o050_t076_miri_f560w-brightsky_i2d.fits | 2 | 0 | 0 |
| F770W | jw07140-o050_t076_miri_f770w-brightsky_i2d.fits | 8 | 0 | 9 |
| F1500W | jw07140-o050_t076_miri_f1500w-brightsky_i2d.fits | 18 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
