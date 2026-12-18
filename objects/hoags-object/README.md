# Hoag's Object

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [hoags-object-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/hoags-object-hubble-layers.zip) (6 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A ring of blue stars surrounds a compact golden nucleus. Just above and to the right of that nucleus is a much smaller object with a reddish centre and a faint ring. The Hubble Heritage team describes it as a probable background ring galaxy.

## Observations

Data: Hubble, programme 9260 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.

The [STScI programme record](https://www.stsci.edu/hst-program-info/program/?program=9260), MAST observation records, FITS headers and the [Hubble Heritage image](https://esahubble.org/images/opo0221a/) were checked on 18 December 2026. Hubble’s Wide Field and Planetary Camera 2 (WFPC2) observed the field on 9 July 2001 UTC. These are public Hubble Advanced Products visit mosaics.

| Filter | Light recorded | Display colour | Visits | Nominal integration |
|---|---|---|---|---:|
| F450W | Optical B, especially bright in the young outer clusters | Blue | 01, 03–06 | 6,780 s |
| F606W | Broad visible starlight | Green | 02 | 2,000 s |
| F814W | Far-red and near-infrared starlight | Red | 03–06 | 4,000 s |

The two complete products used are `hst_9260_01_wfpc2_pc_f450w_u6iu01_drz.fits` and `hst_9260_02_wfpc2_pc_f606w_u6iu02_drz.fits`. For the other eight products, the archive names follow `hst_9260_VV_wfpc2_pc_BAND_u6iuVV_drz.fits` with VV equal to 03, 04, 05 or 06 and BAND equal to f450w or f814w. The additional download script keeps 2,221 science rows per product around the galaxy, with the original start row and an adjusted reference pixel in the headers. The brief F814W observation from visit 01 is excluded from the stack.

## Image and processing

`hubble-3-filters.png` is 1,521 × 1,489 pixels, covering approximately 76 × 74 arcseconds at 0.0498 arcseconds per display pixel. North is about 19.3° left of vertical. The galaxy falls on WF3. Its detector pixels span about 0.10 arcseconds, so the effective detail across the frame corresponds to roughly 760 × 740 pixels.

F606W sets the coordinate frame. A geometric fit to the release refines its pointing and scale. The median residual is 0.28 display pixels on 20 common features. Offsets measured against F606W align the other nine products to median residuals of 0.65–0.85 pixels. All brightness and colour come from the FITS science planes.

A low percentile of the medians of 50-pixel sky cells sets each background. A comparison across visits rejects high outliers before averaging with inverse noise-variance weights. A check across filters then removes remaining isolated cosmic rays. The small number of missing F606W samples use the same band’s local median. Interpolation across a short defective detector column below and left of the nucleus uses its two sides in the same band. A shared asinh stretch preserves the bright centre. The colour uses broader neighbourhoods than the brightness to reduce noise. No deconvolution or AI enhancement was used.

## Reproduction

Run from the workshop root.

```powershell
python -I tools/fetch_hoag.py
python -I tools/fetch_hoag_rows.py
python -I tools/combine_hoag.py --layers
```

Add `--reuse` to the last command to reuse the registered stack. Three 16-bit greyscale layers and `layers.json` in `hubble/out/layers/` reconstruct the master pixel for pixel.

## Comparison and limitations

The reference is [A Wheel within a Wheel, opo0221a](https://esahubble.org/images/opo0221a/), NASA/ESA and the Hubble Heritage Team (STScI/AURA). The workshop contains the matched field in `hubble/out/comparison.jpg` and native crops in `hubble/out/crops.jpg`.

The ring knots, golden centre and likely background ring line up with the release. Our sky is darker and the blue in the ring is stronger. Faint outer light and the halo around the nucleus retain mottling. Some stars are more prominent, including a compact source near (469, 1356) detected in all three filters. The narrow ring of the smaller object is soft and the faintest background sources are harder to see.

## Framing

Pixel positions start at the upper left. The nucleus is at (803, 736), the probable background ring at (873, 509), and the bright northern arc around (780, 380). Fit the full height to UHD for a sustained view. A brief 1.3× push from that view is the practical limit of the wide detector. The small background ring is best shown with a pointer on a separate presentation copy. The framing tests use still images.
