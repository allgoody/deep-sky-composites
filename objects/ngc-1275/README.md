# NGC 1275 (Perseus A) - filaments and dust

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [ngc-1275-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/ngc-1275-hubble-layers.zip) (68 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Data: Hubble, programme 10546 (PI Andrew Fabian), from MAST/STScI. Processing: Mind Margins.

`hubble-3-filters.png` is a 4633 × 3590 RGB composite. Each pixel covers about 0.050 arcsec. North is 8.49° left of vertical. The field spans 3.86 × 2.99 arcmin around RA 49.95157°, Dec +41.51142°.

## Observations

The MAST TAP archive and ACS/WFC headers were checked on 18 December 2026. All six products are public single-visit Hubble Advanced Products (HAP) mosaics. Each pointing includes every filter. Visit 02 covers the southwest and visit 04 the southeast. Together they cover every output pixel.

| Filter | Principal signal | Assigned RGB, 0 to 1 | Level | Exposure per visit |
|---|---|---|---|---|
| F435W | Blue starlight and young stellar associations | 0.025, 0.105, 0.950 | 1.022 | 4917 s |
| F550M | Visible stellar continuum | 0.100, 0.810, 0.040 | 0.991 | 4857 s |
| F625W | Red continuum and nebular emission in the filaments | 0.875, 0.085, 0.010 | 1.041 | 4962 s |

| Observation date (UTC) | MAST drizzled product |
|---|---|
| 2006-07-29 | `hst_10546_02_acs_wfc_f435w_j9bb02_drc.fits` |
| 2006-07-29 | `hst_10546_02_acs_wfc_f550m_j9bb02_drc.fits` |
| 2006-07-29 | `hst_10546_02_acs_wfc_f625w_j9bb02_drc.fits` |
| 2006-08-04 | `hst_10546_04_acs_wfc_f435w_j9bb04_drc.fits` |
| 2006-08-04 | `hst_10546_04_acs_wfc_f550m_j9bb04_drc.fits` |
| 2006-08-05 | `hst_10546_04_acs_wfc_f625w_j9bb04_drc.fits` |

## Reproduce

Run from the workshop root.

```
python -I tools/fetch_ngc1275.py
python -I tools/combine_ngc1275.py --layers
```

The cache holds only the primary headers, science images and weights (1.142 GB) plus the reference JPEG. The script aligns the first F625W pointing to the geometry of the reference using 364 common features. It registers the remaining images to that pointing with relative median residuals of 0.05 to 0.11 pixel. All displayed intensities come from the ACS science arrays.

The two visits overlap over about 62% of the field at good depth. The blend uses exposure weights, rejects cosmic rays, corrects the amplifier offsets and favours the clean visit at diagonal trails. Where a trail extends past the overlap, its median cross-section is subtracted. The code softens detector bleeds and suppresses colour in saturated cores. An additional streak from an off-frame diffraction spike is reduced using neighbouring rows.

Photometric calibration uses PHOTFLAM. An excess of F625W above the local F550M continuum receives extra weight in diffuse areas to bring out the filaments. This display enhancement does not isolate a single emission line. Each 16-bit layer includes the stretch before addition. The JSON recipe records the colour mixture, local contrast and highlight compression. Recombining all three layers reproduces the master exactly.

## Comparison

The reference is [ESA/Hubble heic0817a](https://esahubble.org/images/heic0817a/) by NASA, ESA and Andy Fabian (University of Cambridge, UK). See `hubble/out/comparison.jpg` for the whole field and `hubble/out/crops.jpg` for matched native pixels.

The red threads, central dust lanes and curved blue associations match the reference. This version has stronger red and blue structures, a warmer nucleus and a darker background. At full size the faintest filaments and galaxy halo are mottled. Some saturated foreground stars retain coloured halos and interrupted diffraction spikes. Faint residuals of the detector trails may remain. Avoid tight views of the bright stars and the saturated central peak.

## Framing

Positions in pixels from the top left. Start with the full field fitted to 2160 pixels high. Follow the filaments from (2110, 440) to the dust lanes at (2650, 1450) and the nucleus at (2360, 1769). The blue arc around (1390, 2620) and the curling red southern filament at (3040, 2740) are other useful details. A sustained UHD push to 1.5 screen pixels per source pixel gives about 2.49× enlargement from the full-height view. This was checked on 4K stills.
