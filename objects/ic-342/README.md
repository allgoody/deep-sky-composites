# IC 342 — the Hidden Galaxy

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to every image, preview and layer of this object.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (8,200 × 8,200 px) [ic-342-euclid-vis-nisp-4-bands-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/ic-342-euclid-vis-nisp-4-bands-full.png) · SHA-256 `2c9f963a90d672be5b16e60c124920b8faa8a3940e0d160d4656b7c1431d5dd4`
- **Measured-only control** (8,200 × 8,200 px) [ic-342-euclid-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/ic-342-euclid-measured-only.png) · SHA-256 `d9be3154a915495eae491c5c97e5999c2f325d065a7ccfc13bd3c182511f579b`
- [Smaller RGB16 copy](auxiliary/euclid-vis-nisp-4-bands-3840.png) (3,840 × 3,840 px)
- **Filter layers (euclid):** [ic-342-euclid-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/ic-342-euclid-layers.zip) (406 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The native master and measured-only control are linked above.

The spiral arms cross a field crowded with Milky Way stars. Golden light surrounds the nucleus, with cooler knots along the arms. The two large spiked sources on opposite sides of the galaxy are foreground stars.

## Observations

ESA’s Euclid Early Release Observations supplied four calibrated stacks and two associated masks from [the IRSA IC 342 archive](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/IC342/ERO-IC342/). The extended-emission LSB DR3 products combine four exposures per band from observation 65769 on 2 October 2023. See the [field notes](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/IC342/README.txt). The compressed files total 3,476,580,264 bytes. The local provenance records contain individual source URLs, sizes, version headers and SHA-256 values for both compressed and expanded FITS files.

The [ESA comparison image](https://www.esa.int/ESA_Multimedia/Images/2023/11/Euclid_s_view_of_spiral_galaxy_IC_342) uses VIS, Y and H. This reduction includes J as a fourth band. A fit to the stars in the comparison determined the field centre, angle and framing only. All displayed intensities come from the ERO observations.

## Sampling and colour

The final 8200 × 8200 RGB16 covers approximately 41 × 41 arcminutes at 0.3 arcsec per pixel. The 36,000-square visible stack was area averaged in 3 × 3 blocks onto the native 12,000-square NISP grid. Bilinear remapping accounts for valid weights and orients all four planes identically. Seven 512 × 512 sample fields showed median phase-correlation shifts under 0.07 output pixels per axis in each infrared band relative to VIS. No further shift was applied.

Signal-dependent smoothing acts most strongly on faint sky. A logarithmic local contrast adjustment helps the arms stand out from diffuse starlight. Before the final brightness stretch, 86% VIS and 14% Y supply blue, 64% Y and 36% J supply green, and 84% H and 16% J supply red after individual sky subtraction and scaling. A common asinh curve and a soft shoulder compress highlights. The four grayscale layers are independently stretched display images. Use the original FITS products for photometry.

## Detector effects and controls

The mask files mark directly adjusted output samples in white. A small hole with no measured contribution receives a local mean from the same band. A median background estimate reduces isolated infrared outliers where another band shows no corresponding compact peak. Selected vertical persistence streaks in the infrared exposures use coherent column offsets measured against adjacent sky. The VIS correction reduces only sustained vertical charge bleed close to overexposed stars, blending toward the measured profile five samples to either side. The measured-only control retains the original defects and leaves samples without full coverage black. Contrast adjustments and local smoothing may also affect pixels close to a flagged location.

Across the four masks, 142,948 distinct output locations were adjusted (0.213% of 67,240,000). The counts overlap between bands. The measured-only control has 191 locations without full support.

| Band | Directly adjusted | No valid input |
| --- | ---: | ---: |
| VIS | 44,871 | 33 |
| Y | 41,239 | 160 |
| J | 48,558 | 160 |
| H | 42,923 | 160 |

Corrections are estimates. Saturated cores, fine residual lines, small colour fringes and blue optical reflections remain near some bright stars. Diffraction spikes are present in the observations. No additional spikes or glows were drawn.

Run `tools/combine_ic342.py --stage --preview --export` after restoring the source files to their recorded paths and decompressing each file alongside its original. The JPEG comparison requires the reference as `src-images/official.jpg`. The 3840-square release companion is an area reduction of the 8200-square master.

Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 ([10.57780/esa-qmocze3](https://doi.org/10.57780/esa-qmocze3)). Processing by Mind Margins. See [Euclid Early Release credits](https://www.cosmos.esa.int/web/euclid/ero-credits). This work used the NASA/IPAC Infrared Science Archive, funded by NASA and operated by the California Institute of Technology.

Reference credit — ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Reference image available under CC BY-SA 3.0 IGO or ESA Standard Licence.
