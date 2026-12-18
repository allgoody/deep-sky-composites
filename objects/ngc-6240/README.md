# NGC 6240

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble-webb):** release file [ngc-6240-hubble-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/ngc-6240-hubble-webb-layers.zip) (15 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The obscured centre of this merger is crossed by branching dust lanes. A loop of blue starlight curves away below the bright knots. The warm filaments rising from the nucleus are strongest in the H-alpha band.

`hubble-5-filters.png` is a 2400 × 1320 crop (120 × 66 arcseconds) at approximately 0.050 arcsec per pixel, with north 74.6° left of vertical. Positions are measured from the top left.

## Data

Data: Hubble, programmes [10592](https://www.stsci.edu/hst/phase2-public/10592.pro) (PI Aaron Evans) and [12552](https://www.stsci.edu/hst/phase2-public/12552.pro) (PI Lisa Kewley), from MAST/STScI. Processing: Mind Margins.

MAST TAP and the combined archive products were checked on 18 December 2026. Units are electrons per second. The ACS/WFC images were observed on 11 February 2006. WFC3/UVIS visit 03 was observed on 2 August 2012 and visit 04 on 3 August 2012.

| Instrument and visit | Filter | Pivot (nm) | Seconds | Display colour | Contribution |
|---|---|---:|---:|---|---|
| ACS/WFC 63 | F435W | 432.93 | 1260 | Blue | Blue starlight |
| WFC3/UVIS 04 | F467M | 468.26 | 1540 | Cyan | Blue continuum |
| WFC3/UVIS 03 | F621M | 621.90 | 310 | Yellow-green | Red continuum |
| WFC3/UVIS 04 | F680N | 687.75 | 1050 | Rose | Redshifted H-alpha and neighbouring lines |
| ACS/WFC 63 | F814W | 804.79 | 720 | Red-orange | Near-infrared starlight through dust |

Archive files use `hst_10592_63_acs_wfc_<filter>_j9cv63_drc.fits` and `hst_12552_<visit>_wfc3_uvis_<filter>_ibsx<visit>_drc.fits`. Use lowercase filter names.

I also checked Webb MIRI programme 1265 (PI Almudena Alonso-Herrero), `jw01265-o003_t001_miri_{f560w,f1130w}_i2d.fits` from 17 July 2023 and `jw01265-o001_t004_miri_f770w_i2d.fits` from 14 August 2023. F770W misses the nucleus, F560W has a small hole at the peak, and both central exposures show a strong diffraction streak across the galaxy. The master uses Hubble alone.

## Method and reference

The [ESA/Hubble image potw1520a](https://esahubble.org/images/potw1520a/) supplies field geometry, registration landmarks and the comparison panel. All colour and brightness come from the five individual exposures. Reference credit: NASA, ESA, the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration, and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

Registration uses compact sources, first against the reference and then against the blue ACS image. Each exposure is scaled by PHOTFLAM and adjusted for pixel area. Detector gaps fall at different angles in the two cameras, so compact outliers in a thin strip of one camera can be checked against the other. Rejected hits are interpolated within their own filter. The short bleed and diffraction line from a saturated star just outside the lower edge are estimated from the adjacent columns. A continuum estimate from F621M and F814W is removed from F680N. This separation is approximate and intended for display only. Faint regions receive stronger smoothing. The five stretched planes are summed with fixed colours, then local contrast, saturation and a highlight shoulder are applied.

## Rebuild

```powershell
python -I tools/fetch_ngc6240.py
python -I tools/combine_ngc6240.py --layers
```

The workshop stores all source images under `hubble-webb/src-images/`, the master and checks in `hubble-webb/out/`, and five 16-bit display planes, their reduced blur maps and the JSON recipe in `hubble-webb/out/layers/`. The comparison panel places our image on the left.

## Comparison and use

The dust forks, upper pink filaments and lower blue loop coincide with the reference. The darker sky and stronger local contrast give the dust more definition. The separate bright knots are easier to distinguish at our centre. The ESA/Hubble picture has smoother faint outer light and smaller bright stars. Our outer halo is mottled, a few stars retain coloured rims and small colour specks can appear at high enlargement. Two isolated residual cosmic-ray hits near (2241, 132) were confirmed in single filters and repaired from the neighbouring samples of those filters. The low signal in the outskirts limits close-ups. The 16-bit layers reproduce the master with zero differing RGB samples. The eight telescope products and reference JPEG total 1,965,853,396 bytes.

For a 4K scene, hold at up to 3600 pixels wide. Start at the central dust fork (1170, 750) and drift toward the arc near (1430, 1050), or follow the filaments above the core near (1140, 640). A short push to a 1920 × 1080 source crop fills 4K at twice native scale. At that size the diffuse light turns soft. The workshop includes whole-frame, inset and push-in still checks, with no motion test.
