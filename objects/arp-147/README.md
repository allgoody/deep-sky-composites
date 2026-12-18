# Arp 147 - Perfect Ten

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-147-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/arp-147-hubble-layers.zip) (4 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The narrow galaxy on the left has its own faint oval envelope. Across the gap, blue star-forming knots trace the larger ring, interrupted by a dusty reddish region on its southern edge.

## Hubble WFPC2

`hubble-3-filters.png` is 1,457 × 1,201 pixels, about 73 × 60 arcseconds. The view is centred near RA 03h 11m 19.05s, Dec +01° 18′ 50.73″ (J2000). North lies about 5.6° left of vertical. The display scale is 0.050 arcseconds per pixel. Both galaxies lie on the WF3 detector with 0.1 arcsecond samples, equivalent to about 730 × 600 independent positions over this field. The archive's `pc` label is shared by the combined four-chip product.

Data: Hubble, programme 11902 (PI Mario Livio), from MAST/STScI. Processing: Mind Margins.

The public MAST observation table and FITS headers were checked on 2026-12-18. These are the three longer HAP-SVM visit products, one per filter, totalling 17,600 seconds. The additional 2,200-second visits in F606W and F814W were omitted. The relative RGB weights below apply to the stretched display layers.

| Filter | Light recorded | Start date (UTC) | Seconds | RGB weights |
|---|---|---|---:|---|
| F450W | Blue light, 456 nm | 2008-10-27 | 8,800 | 0.020, 0.265, 0.890 |
| F606W | Broad visible light, 600 nm | 2008-10-27 | 4,400 | 0.205, 0.705, 0.100 |
| F814W | Near-infrared light, 800 nm | 2008-10-28 | 4,400 | 0.775, 0.030, 0.010 |

- `hst_11902_71_wfpc2_pc_f450w_ub8k71_drz.fits`
- `hst_11902_72_wfpc2_pc_f606w_ub8k72_drz.fits`
- `hst_11902_73_wfpc2_pc_f814w_ub8k73_drz.fits`

## Processing

Run from the workshop root.

```powershell
python -I tools/fetch_arp147.py
python -I tools/combine_arp147.py --layers
```

The sky coordinates in the headers define the projection. Compact sources common to F606W and the reference refine the geometry, and the other visits align to F606W. All brightness and colour come from the Hubble data. The weight and context maps locate missing samples, which are interpolated from immediate neighbours within the same filter. An isolated bright peak without a counterpart in either other band is checked for cosmic rays. The display uses a shared asinh stretch with smoother colour at low signal and a soft shoulder in the bright cores. The three 16-bit greyscale layers and `layers.json` in `hubble/out/layers/` reconstruct the delivered PNG exactly. They are intended for display.

## Comparison

[ESA/Hubble heic0820a](https://esahubble.org/images/heic0820a/) by NASA, ESA and M. Livio (STScI). See `hubble/out/comparison.jpg` and `hubble/out/crops.jpg` for the whole field and matched native crops.

Both rings, the blue knots and the rusty southern patch coincide with the reference. The sky is darker and the blue knots stand out more strongly. The left galaxy is warmer. At full size the faint halos show some mottling and a few very faint sources are softened. Detector joins lie along the top and right margins. Outlier rejection near their intersection removed isolated spikes. The bright foreground star near (330, 820) has a saturated core in the red and visual bands. The fill uses the 95th percentile of each affected filter’s rim. Coloured diffraction spikes remain. The median registration residual to F606W is 0.34 display pixels in F450W and 0.44 in F814W.

## Framing

Coordinates measured from the top left. Start on the bright core of the left galaxy (585, 655), then move across to the dusty red patch (855, 601) and follow the blue ring to its upper arc (963, 341). In a UHD frame, allow about 1,980 pixels of width for a held view and about 2,650 pixels for a brief close-up. The limits come from 3840 × 2160 stills.
