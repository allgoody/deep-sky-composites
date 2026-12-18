# M83 — Southern Pinwheel, nucleus and inner spiral arm

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [m83-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/m83-hubble-layers.zip) (86 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The core of Messier 83 sits on the right. Follow the dust lane around the top of the frame to the blue clusters and bright red bubbles of the inner spiral arm on the left. This view covers one Hubble pointing.

**Hubble WFC3/UVIS** · 3909 × 3930 pixels · 0.040 arcsec per pixel · 2.61 × 2.62 arcmin. North lies 8.33° left of vertical. The field centre is at 204.26891°, −29.86115° (ICRS).

Data: Hubble, programme 11360 (PI Robert O’Connell), from MAST/STScI. Processing: Mind Margins.

## Observations

Programme, PI and public product identifiers checked in MAST on 18 December 2026. The calibrated visit products give the UTC dates, total integration times and sensitivities. The [WFC3 Instrument Handbook](https://www.stsci.edu/files/live/sites/www/files/home/hst/documentation/_documents/wfc3/wfc3_ihb_cycle30.pdf) describes the filters in Table 6.2.

| Filter | Date | Seconds | Recorded light | Display colour |
| --- | --- | ---: | --- | --- |
| F336W | 26 Aug 2009 | 1890 | Near-ultraviolet light from hot young stars | Blue |
| F502N | 26 Aug 2009 | 2484 | [O III] emission above the local continuum | Cyan |
| F555W | 26 Aug 2009 | 1203 | Broad visible starlight | Green |
| F657N | 25 Aug 2009 | 1484 | H-alpha and [N II] emission above the local continuum | Orange-red |
| F814W | 26 Aug 2009 | 1213 | Near-infrared starlight | Red |

- `hst_11360_61_wfc3_uvis_f336w_ib6w61_drc.fits`
- `hst_11360_62_wfc3_uvis_f502n_ib6w62_drc.fits`
- `hst_11360_62_wfc3_uvis_f555w_ib6w62_drc.fits`
- `hst_11360_62_wfc3_uvis_f657n_ib6w62_drc.fits`
- `hst_11360_62_wfc3_uvis_f814w_ib6w62_drc.fits`

## Rebuild

Run from the root of `composites-lab`.

```
python -I tools/fetch_m83.py
python -I tools/combine_m83.py --layers
```

The cache contains the primary, SCI and WHT blocks from each archive product (1,023,399,360 bytes altogether) in `hubble/src-images/`, plus the 9,841,237-byte reference JPEG. The filenames use the suffix `-sci-wht.fits`. The output is `hubble/out/hubble-5-filters.png`. Five 16-bit greyscale layers and a JSON recipe in `hubble/out/layers/` reconstruct the master pixel for pixel.

The script matches the F555W field to 1,187 features in the Hubble reference for positioning. It projects the remaining bands using the FITS sky coordinates and checks the offsets against stellar features across the field. Only Hubble exposures supply light and colour.

M83 fills the field. A low percentile of the smoothed signal in each filter sets its own display floor. PHOTFLAM converts the exposures to comparable relative units. A cross-filter check rejects isolated sharp hits, especially in the low-weight detector strips. A local median replaces a few dark interpolation artifacts inside saturated stars. Weak diffuse signal receives stronger noise reduction than well-resolved detail. The F502N continuum estimate uses F555W. The F657N estimate uses 55% F555W and 45% F814W. A softer line response over bright continuum avoids sharp false colours in the core. The two line layers suppress weak residuals and are suitable for display only. Each layer has an asinh stretch and a fixed colour. The combined brightness controls local contrast, saturation and highlight roll-off. Local contrast receives a second, wider adjustment where the smoothed brightness rises in the central region.

## Comparison

[ESA/Hubble opo0929b](https://esahubble.org/images/opo0929b/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA). The full comparison is in `hubble/out/comparison.jpg` and the matched native crops in `hubble/out/crops.jpg`.

All five filters cover the final rectangle. The core, dust lanes, curved blue associations and red knots line up with the reference. The diffuse centre is warmer and the outer arm bluer. At native resolution the faint field has some grain and the narrow bands have softer detail than the starlight. A bright foreground star near (1422, 345) has saturated pixels and coloured spikes. A few residual single-filter specks may remain in the reduced-depth strips near mid-height. The exposures leave no uncovered detector seam.

## Framing

Pixel positions start at the upper left. The core is at (3210, 2230). Trace the arc past the bright emission at (1740, 940) toward the blue star-forming region at (310, 1980). For UHD, begin with the full field fitted to the frame height. A 1.5× enlargement from native sampling, about 2.7× from the full-height view, is the recommended limit. This was checked on still frames.
