# The Dorado Group

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to every image, preview and layer of this object.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (8,200 × 8,200 px) [dorado-group-euclid-vis-nisp-4-bands-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/dorado-group-euclid-vis-nisp-4-bands-full.png) · SHA-256 `7505ea6a244d10d4222bd5f0a55da4f7362b23494de0bf21430a1a90016c33a5`
- **Measured-only control** (8,200 × 8,200 px) [dorado-group-euclid-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/dorado-group-euclid-measured-only.png) · SHA-256 `ad52521b83f2acffac93b1aae41918a4da70274f6baee4ad5049863fcea72b3e`
- [Smaller RGB16 copy](auxiliary/euclid-vis-nisp-4-bands-3840.png) (3,840 × 3,840 px)
- **Filter layers (euclid):** [dorado-group-euclid-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/dorado-group-euclid-layers.zip) (365 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The native master and measured-only control are linked above.

Two luminous galaxies dominate the centre and right of the field. Faint arcs curve around their outskirts and a thin stream extends toward the lower right. A third broad galaxy appears near the lower left. The sharp spiked sources in front of this diffuse light are foreground stars.

## Source data

The Euclid Early Release Observations for this field include four calibrated low-surface-brightness DR3 stacks and two associated masks. The [IRSA archive](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/Dorado/ERO-Dorado/) supplies the six compressed files totalling 3,527,244,543 bytes. Each band combines four exposures from observation 65892 on 28 November 2023. The provenance ledger gives the source URLs, size and version checks, and SHA-256 digests of the compressed and expanded files.

[ESA's image](https://www.esa.int/media/euclid-s-new-image-of-the-dorado-group-of-galaxies-en-378161) uses visible light and the Y and H near-infrared bands. This four-band interpretation also uses J. Star positions in the reference image determined the framing and orientation. All light in the composite comes from the calibrated images.

## Registration and display

The field spans approximately 41 × 41 arcminutes at 0.3 arcsec per pixel. The 36,000-square visible image was reduced in 3 × 3 blocks onto the native 12,000-square infrared grid. All four planes share a mask-weighted bilinear mapping. The output centre corresponds to (5999.5, 5999.5) in the original zero-based NISP array. Celestial north lies 85.26 degrees right of the top of the output. Phase correlation in sixteen 512-square windows gave the following median offsets from VIS in output pixels (x right, y down) — Y (+0.007, +0.019), J (+0.029, -0.008), H (+0.017, -0.018). No additional shift was applied.

In the RGB16 master, red combines 84% H and 16% J, green combines 64% Y and 36% J and blue combines 86% VIS and 14% Y. These percentages apply after sky subtraction, band scaling, noise suppression and local contrast adjustment. A common asinh stretch with a soft shoulder compresses bright cores. The four grayscale layers are display stretches. Use the FITS files for photometry.

## Coverage and detector effects

The measured-only image retains uncorrected detector features, with missing four-band coverage black at 800 locations. In the main image, small gaps take an average of nearby valid samples in the same band. A local median reduces isolated infrared outliers lacking a corresponding peak in the other bands. Selected vertical infrared streaks are reduced using their coherent excess above adjacent columns. A wider, faint vertical feature in all three NISP images is absent in VIS. It is reduced using a smooth profile derived from neighbouring columns. For the tilted trails crossing the lower left galaxy, the method follows each track and limits the subtraction to a robust estimate of its narrow excess above local starlight. Fine remnants may still be visible there. A separate correction reduces sustained, narrow visible-light charge bleed toward the adjacent measured profile. These estimates affect 152,091 distinct positions (0.226% of the field).

| Band | Directly adjusted | No valid signal |
| --- | ---: | ---: |
| VIS | 17,084 | 130 |
| Y | 64,965 | 675 |
| J | 68,935 | 675 |
| H | 65,308 | 675 |

White pixels in each mask identify directly adjusted samples. Counts can overlap between bands. Local smoothing can also affect adjacent display pixels. The observations contain real diffraction spikes. Saturated cores, narrow residual detector lines and coloured reflections can remain near bright stars. Faint outer light is sensitive to sky subtraction.

## Reproduction

Restore the six files from the provenance ledger and decompress each beside its original in `euclid/src-images`. With the workshop Python environment, run `tools/combine_ero_week2.py 199 --stage --preview --export`. The comparison panel uses the ESA reference at `euclid/src-images/official.jpg`. The smaller 3840 × 3840 companion is an area reduction of the 8200 × 8200 master.

Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 ([10.57780/esa-qmocze3](https://doi.org/10.57780/esa-qmocze3)). Processing by Mind Margins. See [Euclid Early Release credits](https://www.cosmos.esa.int/web/euclid/ero-credits). This work used the NASA/IPAC Infrared Science Archive, funded by NASA and operated by the California Institute of Technology.

Reference credit — ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Reference image available under CC BY-SA 3.0 IGO or ESA Standard Licence.
