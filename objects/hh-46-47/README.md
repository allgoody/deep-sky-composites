# Herbig–Haro 46/47

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `webb-6-filters.png` here is reduced to 7,680 × 4,451 px. The full-size image (13,890 × 8,050 px) is the release file [hh-46-47-webb-6-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/hh-46-47-webb-6-filters-full.png).
- **Filter layers (webb):** [hh-46-47-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/hh-46-47-webb-layers.zip) (687 MB). Each grayscale layer shows one stretched filter on the master image grid.

The two lobes of the outflow run diagonally across a faint blue cloud. This NIRCam view covers about 7.23 × 4.19 arcminutes. North points 118.48° clockwise from up. The full 13,890 × 8,050 frame uses 0.03125 arcseconds per pixel, matching the short-wave mosaics to within a tenth of a percent. The longer wavelengths have coarser native sampling.

## Observations

JWST programme 4441, PI Klaus M. Pontoppidan. NIRCam observed the HH46 field on 24 May 2023. The six combined images from MAST total 19,093,867,200 bytes. The target, effective exposure times, programme and filters below were checked in the FITS headers on 24 December 2026. See [NASA’s description of the six bands](https://science.nasa.gov/asset/webb/herbig-haro-4647-nircam-image/) for the release palette.

| Product | Effective seconds | Display contribution |
|---|---:|---|
| `jw04441-o096_t008_nircam_clear-f115w_i2d.fits` | 3006.30 | Blue, short-wave starlight and scattered light |
| `jw04441-o096_t008_nircam_clear-f187n_i2d.fits` | 5153.64 | Cyan, narrow band near 1.87 µm |
| `jw04441-o096_t008_nircam_clear-f200w_i2d.fits` | 3435.76 | Blue-green, 2 µm continuum and emission |
| `jw04441-o096_t008_nircam_clear-f335m_i2d.fits` | 3006.30 | Yellow, medium band at 3.35 µm |
| `jw04441-o096_t008_nircam_clear-f444w_i2d.fits` | 3435.76 | Orange, long-wave continuum and emission |
| `jw04441-o096_t008_nircam_f444w-f470n_i2d.fits` | 5153.64 | Red, narrow band at 4.70 µm highlighting the outflow |

These are display colours assigned to infrared bands. The narrow filters have not been continuum-subtracted.

## Reproduction

From the private workshop, use the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_hh46_laptop.py --prepare --layers
```

The script maps the mosaics to a tangent plane derived from the official pointing and orientation. It tests the coordinate transform across each image and uses valid science pixels with positive weight. A thin perimeter was trimmed. The few missing samples, mostly in saturated stellar cores, use nearby valid pixels from their own band. These values cannot recover the original flux.

The script estimates short-scale readout offsets from robust medians along detector rows, smooths low-signal areas and applies a separate inverse hyperbolic sine stretch to each band. It uses a conservative threshold for F187N because the faint background shows detector steps. The sum receives a small local contrast adjustment and highlight compression. The grey layers retain headroom before the final mix. The master and separate 16-bit layers are under `webb/out/`. The `--preview` option builds a reduced draft with approximate colours.

## Review and limitations

[ESA/Webb weic2319a](https://esawebb.org/images/weic2319a/) uses the same six bands. The first six-band draft showed a green cast. A second draft shifted the faint emission toward blue and brought out the red bow shocks. The final image uses an intermediate balance. The bright centre, lower-left cavity, upper-right arcs and star spikes align with the release. The detector background remains less uniform near the field edges, particularly in the shortest two filters. Weak diffuse signal in F187N is suppressed. Bright diffraction spikes are intrinsic to the observations.

For 4K, start with the whole frame. Move along the bow shock from (3550, 5980) toward the central source around (7020, 4048), and on to the upper-right knot near (9090, 2920). Positions are measured from the top left. A 3840 × 2160 crop at native scale is a useful close-up. Avoid holding a further enlargement of the larger-scale infrared data. Motion is untested.

Data: JWST, programme 4441 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, CSA, J. DePasquale (STScI).
