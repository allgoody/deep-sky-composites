# DS-308 · IRAS 23436+5257

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iras-23436-5257-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/iras-23436-5257-hubble-layers.zip) (94 MB). 2 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes the [1,280 × 1,440 px IRAS 23436-5257 detail](auxiliary/hubble-2-filters-detail.png).

**3843 × 3195 px** at 0.05″ per pixel. The 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Rendering and coverage

The two ACS/WFC filters in GO 10592 were observed on 2 November 2005. The comparison uses the same bands. A residual translation of (+47.36, −25.2) pixels aligns the reference for comparison. Where the shifted reference has no data its edges are black. The 1,280 × 1,440 px detail is a direct crop starting at x = 920, y = 930. A later F673N observation covered only about 76 percent of the field and does not enter the render.

The two individual 400 s F814W drizzled exposures let us identify a diagonal trail in j9cv87jq. The same region of j9cv87js is clear. Stellar phase checks in five fields give offsets below 0.05 pixel against the combined exposure. The display replaces the trail with measurements from j9cv87js with a background correction of −0.0018 electrons per second. The weight tapers over eight pixels. The alternate mask shows the fractional contribution of that exposure in the replacement. Where it lacks clean coverage, the central trail strip is excluded instead.

A positive outlier check using a 5 × 5 median and the other passband targets probable detector hits in the single-exposure chip-gap strips and along the replaced trail. F814W candidates exceed the median by more than 35 percent plus 0.042 electrons per second and by at least 0.074. F435W candidates exceed their median by 0.028 with no strong local F814W counterpart. Exclusions include adjacent affected samples and may remove compact sources or miss faint residuals. Filter masks record the retained support. The rendering adjusts the small sky step in F435W from measured background levels on either side, compresses highlights, smooths faint noise and lifts diffuse emission.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 18,363 positions with incomplete filter support. Those are black in the control. 319 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F435W | `hst_10592_87_acs_wfc_f435w_j9cv87_drc.fits` | 2005-11-02 | 1380.000 |
| F814W | `hst_10592_87_acs_wfc_f814w_j9cv87_drc.fits` | 2005-11-02 | 800.000 |
| F814W-jq | `supplement/hst_10592_87_acs_wfc_f814w_j9cv87jq_drc.fits` | 2005-11-02 | 400.000 |
| F814W-js | `supplement/hst_10592_87_acs_wfc_f814w_j9cv87js_drc.fits` | 2005-11-02 | 400.000 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Hubble & NASA. Acknowledgement to Judy Schmidt. The [published reference](https://esahubble.org/images/potw1311a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1311a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_294_299_308.py 308 --prep --render --export
```
