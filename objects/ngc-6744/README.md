# NGC 6744

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to every image, preview and layer of this object.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (8,200 × 8,200 px) [ngc-6744-euclid-vis-nisp-4-bands-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/ngc-6744-euclid-vis-nisp-4-bands-full.png) · SHA-256 `429d39524367811db89022c16c13b019256c234f47dc4757da755fbe1517197b`
- **Measured-only control** (8,200 × 8,200 px) [ngc-6744-euclid-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/ngc-6744-euclid-measured-only.png) · SHA-256 `cf08691060b3b6848566d7d56ad6040887968aeefb1730b150a5f03e4dc1e9a4`
- [Smaller RGB16 copy](auxiliary/euclid-vis-nisp-4-bands-3840.png) (3,840 × 3,840 px)
- **Filter layers (euclid):** [ngc-6744-euclid-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/ngc-6744-euclid-layers.zip) (364 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The native master and measured-only control are linked above.

A compact yellow nucleus anchors a broad spiral disc. Curving lanes of dust thread through the inner arms, with blue knots scattered along the outer arcs. The much smaller edge-on galaxy above the disc sits among the foreground stars.

## Source data

The Euclid Early Release Observations for this field include four calibrated low-surface-brightness DR3 stacks and two associated masks. The [IRSA archive](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/NGC6744/ERO-NGC6744/) supplies the six compressed files totalling 3,510,133,187 bytes. Each band combines four exposures from observation 65771 on 2 October 2023. The provenance ledger gives the source URLs, size and version checks, and SHA-256 digests of the compressed and expanded files.

[ESA's image](https://www.esa.int/media/euclid-s-new-image-of-spiral-galaxy-ngc-6744-en-378167) uses visible light and the Y and H near-infrared bands. This four-band interpretation also uses J. Star positions in the reference image determined the framing and orientation. All light in the composite comes from the calibrated images.

## Registration and display

The field spans approximately 41 × 41 arcminutes at 0.3 arcsec per pixel. The 36,000-square visible image was reduced in 3 × 3 blocks onto the native 12,000-square infrared grid. All four planes share a mask-weighted bilinear mapping. The output centre corresponds to (5946.0252, 5806.6412) in the original zero-based NISP array. Celestial north lies 15.5 degrees left of the top of the output. Phase correlation in sixteen 512-square windows gave the following median offsets from VIS in output pixels (x right, y down) — Y (+0.056, +0.104), J (+0.025, +0.128), H (+0.049, +0.135). No additional shift was applied.

In the RGB16 master, red combines 84% H and 16% J, green combines 64% Y and 36% J and blue combines 86% VIS and 14% Y. These percentages apply after sky subtraction, band scaling, noise suppression and local contrast adjustment. A common asinh stretch with a soft shoulder compresses bright cores. The four grayscale layers are display stretches. Use the FITS files for photometry.

## Coverage and detector effects

The measured-only image retains uncorrected detector features, with missing four-band coverage black at 232 locations. In the main image, small gaps take an average of nearby valid samples in the same band. A local median reduces isolated infrared outliers lacking a corresponding peak in the other bands. Selected vertical infrared streaks are reduced using their coherent excess above adjacent columns. A narrow horizontal streak along the left edge uses the same method along rows. A separate correction reduces sustained, narrow visible-light charge bleed toward the adjacent measured profile. These estimates affect 151,402 distinct positions (0.225% of the field).

| Band | Directly adjusted | No valid signal |
| --- | ---: | ---: |
| VIS | 26,642 | 60 |
| Y | 45,037 | 174 |
| J | 50,266 | 174 |
| H | 48,937 | 174 |

White pixels in each mask identify directly adjusted samples. Counts can overlap between bands. Local smoothing can also affect adjacent display pixels. The observations contain real diffraction spikes. Saturated cores, narrow residual detector lines and coloured reflections can remain near bright stars. Faint outer light is sensitive to sky subtraction.

## Reproduction

Restore the six files from the provenance ledger and decompress each beside its original in `euclid/src-images`. With the workshop Python environment, run `tools/combine_ero_week2.py 142 --stage --preview --export`. The comparison panel uses the ESA reference at `euclid/src-images/official.jpg`. The smaller 3840 × 3840 companion is an area reduction of the 8200 × 8200 master.

Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 ([10.57780/esa-qmocze3](https://doi.org/10.57780/esa-qmocze3)). Processing by Mind Margins. See [Euclid Early Release credits](https://www.cosmos.esa.int/web/euclid/ero-credits). This work used the NASA/IPAC Infrared Science Archive, funded by NASA and operated by the California Institute of Technology.

Reference credit — ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Reference image available under CC BY-SA 3.0 IGO or ESA Standard Licence.
