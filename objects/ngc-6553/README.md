# D150 · NGC 6553 (Hubble)

[Full image · 1610 × 1290](hubble-5-filters.png) · [Stellar detail · 1060 × 995](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.142.0/ngc-6553-hubble-layers.zip)

The 1610 × 1290 master covers 1.34′ × 1.07′ at 0.05″ per pixel. The 1060 × 995 detail is an exact crop beginning at (490, 79), with (0, 0) at upper left. North is 0° left of vertical.

The five filters have seven measured layers. Secondary WFC3 F555W and F814W visits, cropped around the ACS detector join and identified by the suffix b, guide the optical display there. The F555W signal guides missing F435W. The near-infrared pair provides additional support and limits horizontal bleeding in bright stars. Explicit masks mark these interventions. Relative colour and sharpness vary across these joins, and saturation, small halos and detector bleed remain possible. The control includes only the original five projections and is black outside their common footprint.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=272.3228333+-25.9078611&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W + F555W + F110W, F555W + F814W + F110W and F814W + F110W + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_10573_19_acs_wfc_f435w_j9d619_drc.fits | 69,277 | 99 | 0 |
| F555W | hst_10573_19_acs_wfc_f555w_j9d619_drc.fits | 64,350 | 735 | 0 |
| F814W | hst_10573_19_acs_wfc_f814w_j9d619_drc.fits | 64,336 | 484 | 0 |
| F110W | hst_16282_01_wfc3_ir_f110w_iecg01_drz.fits | 60,438 | 9 | 0 |
| F160W | hst_16282_01_wfc3_ir_f160w_iecg01_drz.fits | 60,721 | 10 | 0 |
| F555Wb | F555Wb.fits | 1,431,855 | 495 | 0 |
| F814Wb | F814Wb.fits | 1,431,899 | 681 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
