# Arp 87 — NGC 3808 and NGC 3808B

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-87-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/arp-87-hubble-layers.zip) (9 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A faint stream joins the face-on spiral at right to its nearly edge-on companion at left. The very thin galaxy farther left is also in the Hubble field.

**Master** `hubble-4-filters.png` is 2302 × 1176 pixels. It covers approximately 2.31 × 1.18 arcminutes at 0.060 arcseconds per display pixel. North is about 65 degrees left of vertical. Both galaxies lie on the WFPC2 wide chips, which sample about 0.10 arcseconds per physical pixel. The finer archive grid (0.0455 arcseconds per pixel) comes from drizzling.

## Data

Data: Hubble, WFPC2, programme 11092 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

Checked the MAST public observation records, visit products and FITS observation dates on 2026-12-18. Each row gives the start date in UTC and the combined exposure time. The four complete drizzled products total 966 MB.

| Filter | Observed | Seconds | Light recorded | Display colour and RGB weights |
|---|---|---:|---|---|
| F450W | 2007-02-25 | 9600 | Broad B, blue continuum and young stars | Blue (0.014, 0.045, 0.930) |
| F555W | 2007-02-21 | 4400 | Broad V, visible starlight | Green (0.049, 0.890, 0.058) |
| F656N | 2007-02-20 | 4400 | Narrow window near 656 nm, including continuum | Orange-red (0.065, 0.024, 0.004) |
| F814W | 2007-02-23 | 4400 | Broad I, near-infrared starlight | Red (0.872, 0.041, 0.008) |

The [NASA filter description](https://science.nasa.gov/asset/hubble/interacting-galaxy-pair-arp-87/) identifies F656N by its nominal H-alpha and [N II] passband. No continuum subtraction or correction for the galaxies' redshift was applied. Do not interpret that layer as an emission-line map.

### MAST products

- `hst_11092_01_wfpc2_pc_f450w_u9ww01_drz.fits`
- `hst_11092_02_wfpc2_pc_f555w_u9ww02_drz.fits`
- `hst_11092_03_wfpc2_pc_f656n_u9ww03_drz.fits`
- `hst_11092_04_wfpc2_pc_f814w_u9ww04_drz.fits`

## Reproduction

Run from the workshop root.

```powershell
python -I tools/fetch_arp87.py
python -I tools/combine_arp87.py --layers
```

Add `--reuse` to skip registration with the same inputs. The build aligns each visit using the FITS sky coordinates and matching compact features in the reference. Only the observations supply image values. Rejected samples are repaired from the same filter. A cross-filter check suppresses residual cosmic rays. The wide bands share a brightness stretch, with muted colour at low signal. The much fainter F656N gets a separate stretch and heavier smoothing. The four 16-bit display layers and `recipe.json` in `hubble/out/layers/` reconstruct the master pixel for pixel.

## Comparison and limitations

Compared with [ESA/Hubble heic0717a](https://esahubble.org/images/heic0717a/), credited to NASA, ESA and the Hubble Heritage Team (STScI/AURA). The companion's loops, connecting stream, spiral dust lanes and blue knots coincide in matched crops. The sky is darker and the spiral nucleus warmer in this version. Median registration residuals for accepted features were 0.50–0.55 pixels in the broad bands and 0.70 pixels in F656N.

The upper-right sky margin has incomplete or shallow coverage. A mask excludes 1.13% of the image with a soft transition over 44 pixels. Neither galaxy nor the bridge crosses this mask. Faint outer light and some background sources are subdued. The stream retains mottling at full size. The bright star near the top has a saturated-looking core and coloured spikes. The narrowband layer looks soft alone. The comparison and native crops are in `hubble/out/comparison.jpg` and `hubble/out/crops.jpg`.

## Framing

Coordinates measured from the top left. Start with the full width in UHD, giving about 2.8 screen pixels per detector pixel. Follow the edge-on companion (670, 285) across the stream (1110, 455) to the spiral nucleus (1675, 660). Keep a push to 1.3× briefly, about 3.6 screen pixels per detector pixel. Beyond this the grain and softness become distracting. The checks used Lanczos-resized UHD stills.
