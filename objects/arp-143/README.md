# Arp 143 — NGC 2444 and NGC 2445

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-143-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/arp-143-hubble-layers.zip) (34 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

NGC 2444 is the smooth galaxy at left. The blue arcs and chains of young stars wrap around the dusty centre of NGC 2445 at right.

**Hubble ACS/WFC and WFC3/UVIS** · 3963 × 2642 pixels · 0.04998 arcsec per pixel · 3.30 × 2.20 arcmin. North lies 112.24° counterclockwise from up. The centre is at 116.72772°, +39.02326° (ICRS).

Data: Hubble, programme 16435 (PI Christopher Britt), from MAST/STScI. Processing: Mind Margins.

## Exposures and display colours

Programme and PI checked in MAST on 18 December 2026. Dates and total exposure times come from the drizzled products.

| Instrument and date | Filter | Seconds | Recorded light | Display |
| --- | --- | ---: | --- | --- |
| ACS/WFC, 20 Nov 2020 | F475W | 3600 | Blue starlight, especially young associations | Blue |
| ACS/WFC, 20 Nov 2020 | F606W | 2400 | Broad visible light | Green with a little blue |
| WFC3/UVIS, 1 Mar 2021 | F665N | 4800 | Redshifted Hα and nearby [N II] after approximate continuum removal | Rose red |
| ACS/WFC, 20 Nov 2020 | F814W | 2800 | Near-infrared light, including older stars | Warm amber |

- `hst_16435_01_acs_wfc_f475w_jehe01_drc.fits`
- `hst_16435_01_acs_wfc_f606w_jehe01_drc.fits`
- `hst_16435_02_wfc3_uvis_f665n_iehe02_drc.fits`
- `hst_16435_01_acs_wfc_f814w_jehe01_drc.fits`

## Rebuild

Run from the root of composites-lab.

```
python -I tools/fetch_arp143.py
python -I tools/combine_arp143.py --layers
```

The cache under `hubble/src-images/` contains the primary, SCI and WHT blocks of each product (1,098,498,240 bytes total, local suffix `-sci-wht.fits`) and a 3,599,547-byte comparison JPEG. The unused context extensions are omitted. The master is `hubble/out/hubble-4-filters.png`. Four 16-bit greyscale display layers and a JSON recipe in `hubble/out/layers/` reconstruct the master pixel for pixel.

The F475W field sets the geometry using common landmarks in the published image. FITS sky coordinates map the other exposures onto that grid. After a small WFC3 registration correction, the median residual offsets against F475W were less than 0.1 pixel on each axis for all three other filters. All colour and brightness come from Hubble data. The script estimates each sky level, scales by PHOTFLAM and checks isolated outliers against other bands, especially near the detector gap. It smooths faint noise more strongly than resolved bright structure. An estimate of 68% F606W plus 32% F814W removes starlight from F665N before stretching. The display suppresses noisy low-significance line excess. Individual asinh stretches, local contrast and a soft highlight roll-off preserve the centres.

## Comparison and limitations

[Hubble heic2201a](https://esahubble.org/images/heic2201a/) by NASA, ESA, STScI and J. Dalcanton (Flatiron Institute, University of Washington). See `hubble/out/comparison.jpg` for the same field and `hubble/out/crops.jpg` for matched native pixels.

The three broad filters cover the whole frame. F665N misses 2.1% of the frame at the edges. Its contribution fades to zero there, leaving the underlying three-filter image. The red line layer is an illustration of strong emission only. Broad filters also admit some line light, the two cameras have different point spread functions and the low signal cut removes weak emission. Avoid using this layer for flux measurements.

The dusty nucleus, bridge, chains of blue stars and pink emission knots coincide with the release. The sky is darker and less grainy. The brightest foreground stars have saturated cores and detector bleed. Local percentile filtering softens the bleed around those two stars. The line layer is suppressed around their damaged pixels and in exceptionally bright continuum where mismatched stellar profiles leave false colour. Colour in the spikes and altered structure around the saturated cores remain visible at full size. Avoid a tight push on either foreground star. The faintest field sources may be softened by noise reduction.

## Framing

Pixel positions measured from the top left. Start with the full field fitted to 2160 pixels high for UHD. Move from NGC 2444 (1250, 1210) through the bridge to the dusty nucleus (2550, 1180). The knots at (2380, 735) and (3120, 660) and the southern blue association at (2870, 1795) make useful stops. Limit a UHD push to 1.5 screen pixels per source pixel, about 1.83× from the full-height view. The check frames are stills.
