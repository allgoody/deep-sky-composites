# Fighting Dragons · NGC 6188 and NGC 6193

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (11,354 × 11,822 px) [fighting-dragons-vista-3-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/fighting-dragons-vista-3-filters-full.png) · SHA-256 `408852c12b92be73bbe83c4cc0617e6873b878409a8daa4df390d905b10546f3`
- **Measured-only control** (11,354 × 11,822 px) [fighting-dragons-vista-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/fighting-dragons-vista-measured-only.png) · SHA-256 `b801431a64dc680204fb7d441a9619e9a422693170ba42a31c09a1f127993f70`
- [Smaller RGB16 copy](auxiliary/vista-3-filters-small.png) (3,840 × 3,998 px)
- [fighting-dragons-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/fighting-dragons-vista-layers.zip) (713 MB). Three VVV layers, saturation and coverage masks, source checksums and processing notes. The native image and measured-only control are linked separately.

Week 3 · DS-378 · ESO VISTA/VIRCAM

Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/67](https://doi.eso.org/10.18727/archive/67). Credit to ESO and the VVV consortium. Programme 179.B-2002, tile d029.

## Native image and companion

- vista-3-filters.png · 11,354 × 11,822 px · 16-bit RGB PNG
- vista-3-filters-small.png · 3,840 × 3,998 px · 16-bit RGB PNG
- measured-only.png · 11,354 × 11,822 px · 16-bit RGB PNG

The image spans about 65 × 67 arcminutes at the VISTA sampling of 0.34134 arcsec per pixel. The native H grid is turned through 180°. I registered J and Ks using the world coordinate solutions of the original tiles. Independent checks on bright stars near the centre and four corners found median residuals of 0.03–0.10 pixels. A separate match to 644 sources sets the framing of the [ESO/VVVX survey comparison](https://www.eso.org/public/images/eso2413c/). The comparison contributes no pixel values to this composite.

J, H and Ks supply blue, green and red. The stretch suppresses noise in diffuse emission and retains stellar contrast. The companion shows the same field. VVV detector saturation causes a dark centre inside the brightest stars. I marked 68,057 pixels in 1,391 compact patches at or near detector roll-over, including a two-pixel margin. These are clipped to white for display and identified in masks/saturation.png. The per-band layers retain their original responses under the individual stretches. Diffraction and some colour fringes remain visible. Saturated stars cannot be used for photometry.

All J and H samples are present. Four unsupported Ks samples lie within the flagged saturated cores and are therefore clipped to white in the display. The white masks identify these exclusions. The measured-only control excludes 68,057 pixels across all masks.

| Band | Science product | UTC date | ESO programme |
| --- | --- | --- | --- |
| J | [ADP.2017-01-18T11-58-30.728.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2017-01-18T11:58:30.728) | 2015-07-09 | 179.B-2002(K) |
| H | [ADP.2017-01-18T11-58-30.726.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2017-01-18T11:58:30.726) | 2015-07-09 | 179.B-2002(K) |
| Ks | [ADP.2014-12-15T12-39-08.170.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2014-12-15T12:39:08.170) | 2013-06-30 | 179.B-2002(F) |

SHA-256 of the native RGB image `408852c12b92be73bbe83c4cc0617e6873b878409a8daa4df390d905b10546f3`

## Reproduction

Restore the three original FITS products, verify their SHA-256 digests and run `tools/combine_week3_378.py --stage --render --export` from the workshop root. The input, registration and level manifests give the source links, pixel mapping and stretch settings. Use the FITS products for quantitative work.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 179.B-2002(K), 179.B-2002(F). Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/67. © ESO, CC BY 4.0. Processing: Mind Margins.
