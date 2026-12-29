# DS-320 · NGC 4303 · Messier 61

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4303-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/ngc-4303-webb-layers.zip) (228 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

**3150 × 4248 px** at 0.03063″ per pixel. The 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Rendering and coverage

Webb GO 2107 observed Messier 61 on 31 January 2023. The frame matches the PHANGS release near the nucleus and spiral arms. The working grid preserves short-wave NIRCam sampling. Long-wave NIRCam and MIRI observations have coarser resolution and are registered to this grid. Several 1,000 px phase correlation checks inform the subpixel NIRCam offsets and the roughly four-pixel vertical adjustment for MIRI. The recipe records the offsets in display pixel units.

The seven release filters are joined by F200W to show additional fine stellar structure. Blue emphasizes the shorter wavelengths. Warm colours trace MIRI dust signal. Individual inverse hyperbolic sine stretches, local contrast and highlight compression separate dust lanes in the bright nucleus. The faint outskirts may retain detector noise.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 1,111 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F200W | `jw02107-o031_t013_nircam_clear-f200w_i2d.fits` | 2023-01-31 | 1202.520 |
| F300M | `jw02107-o031_t013_nircam_clear-f300m_i2d.fits` | 2023-01-31 | 386.524 |
| F335M | `jw02107-o031_t013_nircam_clear-f335m_i2d.fits` | 2023-01-31 | 386.524 |
| F360M | `jw02107-o031_t013_nircam_clear-f360m_i2d.fits` | 2023-01-31 | 429.472 |
| F770W | `jw02107-o013_t013_miri_f770w_i2d.fits` | 2023-01-31 | 355.200 |
| F1000W | `jw02107-o013_t013_miri_f1000w_i2d.fits` | 2023-01-31 | 488.400 |
| F1130W | `jw02107-o013_t013_miri_f1130w_i2d.fits` | 2023-01-31 | 1243.216 |
| F2100W | `jw02107-o013_t013_miri_f2100w_i2d.fits` | 2023-01-31 | 1287.616 |

Data from the NASA/ESA/CSA James Webb Space Telescope, retrieved from MAST at STScI. Reference credit to NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. The [published reference](https://esawebb.org/images/weic2403p/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `webb/src-images/`, preserving the supplement subdirectory where present. Save the [comparison image](https://cdn.esawebb.org/archives/images/large/weic2403p.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_288_311_320.py 320 --prep --render --export
```
