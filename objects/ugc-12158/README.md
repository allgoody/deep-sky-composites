# UGC 12158 - barred spiral and supernova SN 2004ef

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [ugc-12158-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/ugc-12158-hubble-layers.zip) (32 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The spiral arms curl away from a bright central bar. Just below and left of the nucleus, a blue point shines against one of the inner arms.

## Where to find SN 2004ef

That blue point is **SN 2004ef**, a star that exploded in UGC 12158, about 400 million light-years away. [ESA/Hubble](https://esahubble.org/images/potw1035a/) credits two British amateur astronomers with spotting it in September 2004. Hubble took these follow-up images on 15 September 2004.

The guide shows the full field on the left and a native-size crop on the right. The blue circle marks the supernova and the gold circle marks the nucleus. The [full-resolution composite](hubble-4-filters.png) has no annotations.

[![UGC 12158 and a close-up locating supernova SN 2004ef below and left of the nucleus](SN-2004ef-guide.jpg)](SN-2004ef-guide.jpg)

## Image details

**Hubble ACS/WFC**, 2790 x 2400 pixels at 0.050 arcsec per pixel, about 2.33 x 2.00 arcmin. North lies 60 degrees clockwise from the top.

Data: Hubble, programme 10182 (PI Alex V. Filippenko), from MAST/STScI. Processing: Mind Margins.

## Observations

The MAST catalogue lists the public visit A9 under the target name `SN2004EF`. The programme, PI, filter names, dates, exposure times and pixel scale were checked in MAST and the ACS headers on 18 December 2026. All four images were taken on 15 September 2004.

| Filter | Pivot wavelength | Exposure | Recorded light | Display |
| --- | ---: | ---: | --- | --- |
| F475W | 475 nm | 1160 s | Blue starlight, including the clusters in the arms | Blue |
| F606W | 592 nm | 700 s | Broad visible starlight | Green |
| F658N | 658 nm | 1200 s | Narrow red band around the local hydrogen-alpha line | Orange-red |
| F814W | 805 nm | 700 s | Near-infrared starlight | Red |

The Hubble release text calls the narrow filter F658W. The archive and FITS headers identify F658N. Its [nominal width is 7.8 nm](https://hst-docs.stsci.edu/acsihb/chapter-5-imaging/5-1-imaging-overview). At [the host redshift of 0.0310](https://oaktrust.library.tamu.edu/server/api/core/bitstreams/f8dfd80f-022d-47c6-bd57-ab26fcbe95ec/content#page=3), UGC 12158's H-alpha line falls near 677 nm, outside the main passband. The layer shows narrow red light and should not be used to map the galaxy's H-alpha emission.

Archive products

- `hst_10182_a9_acs_wfc_f475w_j90za9_drc.fits`
- `hst_10182_a9_acs_wfc_f606w_j90za9_drc.fits`
- `hst_10182_a9_acs_wfc_f658n_j90za9_drc.fits`
- `hst_10182_a9_acs_wfc_f814w_j90za9_drc.fits`

## Rebuild

Run from the root of composites-lab.

```
python -I tools/fetch_ugc12158.py
python -I tools/combine_ugc12158.py --layers
```

The cache holds the primary header, SCI and WHT extensions of each combined ACS/WFC product, with file suffix `_drc-sci-wht.fits`, and the reference JPEG. Total size is about 1.09 GB. The result is `hubble/out/hubble-4-filters.png`. Four 16-bit greyscale PNGs and a JSON recipe in `hubble/out/layers/` reconstruct the master pixel for pixel.

Common landmarks in the published image determine the framing and orientation. The light in the output comes only from the four observations. The script measures the sky in faint areas of each band and scales the signals by the FITS flux conversion factors. The weights flag a strip of reduced depth on the left. Comparing compact peaks across filters helps reject cosmic rays there. Nearby pixels of the same filter repair isolated defects and reduce the charge trails of bright foreground stars. Each band has its own asinh stretch. Local brightness contrast and a soft shoulder on highlights finish the display.

## Comparison and limitations

Compared with [Barred spiral bares all, potw1035a](https://esahubble.org/images/potw1035a/), credited to ESA/Hubble & NASA. See `hubble/out/comparison.jpg` and `hubble/out/crops.jpg` for the overall field and matched native crops.

The bar, spiral arms, chains of blue clusters and supernova coincide with the reference. The sky is darker and the blue knots are more prominent here. At full size the faint arms are mottled and a few small coloured specks remain. The reduced-depth strip is slightly softer than the neighbouring sky. Three small patches of overlapping cosmic-ray trails in that strip were repaired from same-filter neighbours after checking that the peaks had inconsistent positions across bands. The two saturated foreground stars retain coloured diffraction spikes with small breaks where the excess detector charge was suppressed.

## Framing

Pixel positions are measured from the top left. The nucleus lies at (1832, 1249) and the supernova at (1743, 1469). The cluster chains near (2150, 1770) make a good next stop. Fit the full image to the height of a 3840 x 2160 frame or use the full width with a crop above and below. A sustained close-up at 1.5 screen pixels per master pixel corresponds to 1.67x from the height fit and 1.09x from the width fit. Avoid tight views of the two saturated foreground stars on the left. These recommendations are based on UHD stills.
