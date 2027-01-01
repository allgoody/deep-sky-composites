# DS-286 · NGC 6397

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to every image, preview and layer of this object.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (8,200 × 8,200 px) [ngc-6397-euclid-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-6397-euclid-4-filters-full.png) · SHA-256 `a259eb2fe7912894bdf50f6a9439e4d02de048b349301fdb5a7593efba796dd7`
- **Measured-only control** (8,200 × 8,200 px) [ngc-6397-euclid-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-6397-euclid-measured-only.png) · SHA-256 `db674a289b8648cbf29740f90ef1be06818fc50eda7a929c6402760864d77da9`
- **Central detail** (15,000 × 15,000 px) [ngc-6397-euclid-4-filters-detail.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-6397-euclid-4-filters-detail.png) · SHA-256 `b2aa9a20d20be9b56d76a5e07742a0b9050f3f375e2e0bec0b514972c09f5ed3`
- **Detail support** (15,000 × 15,000 px) [ngc-6397-euclid-detail-support.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-6397-euclid-detail-support.png) · SHA-256 `fbdeb7798c07f9b026f9366566ed48b37e9bf9957aabc10fd4453fe8033ec67e`
- [Smaller RGB16 copy](auxiliary/euclid-4-filters-small.png) (3,840 × 3,840 px)
- [ngc-6397-euclid-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-6397-euclid-layers.zip) (407 MB). 4 grayscale layers, 5 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

A dense knot of stars fills the centre of this Milky Way globular cluster. In the wider field, the brighter members stand out against a fine background of much fainter sources.

## Review files

| Output in `euclid/out/` | Dimensions | Field |
| --- | ---: | --- |
| `euclid-4-filters.png` | 8200 × 8200 px | 41′ × 41′, 0.30″ per pixel |
| `euclid-4-filters-small.png` | 3840 × 3840 px | Same area, reduced for viewing |
| `euclid-4-filters-detail.png` | 15000 × 15000 px | Inner 25′ × 25′, 0.10″ per pixel |
| `measured-only.png` | 8200 × 8200 px | All four bands required |
| `detail-support.png` | 15000 × 15000 px | White where native detail has full support |

## Science and framing

[ESA's Euclid ERO-03 programme](https://euclid.esac.esa.int/dr/ero/) observed this field on 22 September 2023. See [Massari et al. on Euclid's Milky Way globular clusters](https://pubs.euclid-ec.org/public/coordinated_release/PUBmassarietal.pdf). The [IRSA archive](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/NGC6397/ERO-NGC6397/) supplies six uncompressed LSB DR3 FITS files totalling 12,672,086,400 bytes. These include the visible stack and mask and the Y, J, H near-infrared stacks with their common mask. `processing.json` identifies input files, checksums and frame geometry.

The master preserves the release field at native NISP scale. Its centre falls at (5991.96, 5799.12) in the original zero-based NISP array. North lies 2.2° left of vertical. Registration used several hundred field stars in [the published image](https://www.esa.int/media/euclid-s-view-of-globular-cluster-ngc-6397-en-378056). The reference supplies framing and a comparison only. The visible stack was integrated in 3 × 3 blocks onto the NISP grid. Bilinear remapping divides the weighted image by mapped coverage, with at least half the kernel weight required. A contributing sample must be finite and nonzero with positive archive mask.

## Checks and limitations

Phase correlation in 36 windows measures the median offset relative to VIS. Effective widths are median Gaussian-equivalent estimates from the second moments of 548 bright isolated sources, after mapping to the master grid. These widths are measured before a 0.6 px Gaussian softening of VIS to reduce colour fringes at the NISP sampling. The last column counts positions without support.

| Band | Source px | Width in master px | Offset x, y (px) | Missing |
| --- | ---: | ---: | ---: | ---: |
| VIS | 36,000 × 36,000 | 1.63 | +0.000, +0.000 | 82,328 |
| Y | 12,000 × 12,000 | 2.04 | +0.046, +0.081 | 1,068 |
| J | 12,000 × 12,000 | 2.12 | -0.010, +0.122 | 1,068 |
| H | 12,000 × 12,000 | 2.26 | +0.082, +0.135 | 1,068 |

83,277 master positions lack one or more bands, including 119 missing all four. The VIS mask includes 81,698 extra exclusions identified as likely detector charge trails by their narrow, sustained column excess relative to adjacent columns and weak Y-band support. The excluded positions appear white in `masks/rejected-VIS.png`. Nearby measured samples from the same band fill small holes for display. In the measured-only control every incomplete position is black. White in the four per-band masks indicates support. Masks and display layers are 16-bit grayscale images at 8200 × 8200 px. `image-dimensions.csv` lists dimensions and hashes of every rendered file.

Blue combines 88% VIS and 12% Y, green 54% Y and 46% J, and red 84% H and 16% J after sky subtraction, band scaling and low-signal smoothing. An asinh stretch compresses the broad brightness range. Away from flagged charge trails, the detail uses native VIS luminance for 78% of brightness and the four-band master for 22% plus colour. Its field corresponds to the central 5000 × 5000 master pixels with edges at 1600 and 6600. Colour is bilinearly interpolated from the master. The extra sampling resolves visible-light structure only. In this view the trail exclusions extend to nearby pixels along the same columns. Across these strips, the four-band master supplies the replacement structure. A local brightness adjustment estimated from adjacent usable measurements blends the transition into the native view. The support map marks these areas black. 2,755,034 detail locations lack direct support from native VIS or a contributing four-band sample, or fall in the transition around an exclusion.

Saturated cores, diffraction spikes, detector streaks and colour fringes can remain. Display colours and intensities are illustrative and unsuitable for photometry.

## Reproduction and credits

Restore the exact six FITS files with the SHA-256 manifest to `euclid/src-images/`, along with [ESA's comparison JPEG](https://media.esa.int/legacy/web/images/esa_multimedia/images/2023/11/euclid_s_view_of_globular_cluster_ngc_6397/25170802-1-eng-GB/Euclid_s_view_of_globular_cluster_NGC_6397.jpg) as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_286.py --stage --export --detail
```

Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 ([10.57780/esa-qmocze3](https://doi.org/10.57780/esa-qmocze3)). Processing by Mind Margins. [Euclid Early Release credits](https://www.cosmos.esa.int/web/euclid/ero-credits). This work used the NASA/IPAC Infrared Science Archive, funded by NASA and operated by the California Institute of Technology.

Reference credit — ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Reference available under CC BY-SA 3.0 IGO or ESA Standard Licence.
