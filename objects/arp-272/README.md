# Arp 272 (NGC 6050 and IC 1179)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-272-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/arp-272-hubble-layers.zip) (3 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A bright arm curves around the golden nucleus on the left. Its blue knots lead toward the other spiral and the much fainter arc of clusters at lower right.

## Hubble WFPC2

`hubble-3-filters.png` measures 1,052 × 1,052 pixels. The field is 63.1 arcseconds across, centred near RA 241.34576°, Dec +17.75644° (J2000). North lies about 31.7° left of vertical. The display scale is 0.060 arcseconds per pixel. The wide-field detectors sampled the sky at about 0.10 arcseconds per pixel, giving about 630 independent samples across the field. The archive's `pc` label describes the combined file for all four chips.

Data: Hubble, programme 11095 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

The MAST observation table and FITS headers were checked on 2026-12-18. Each public HAP-SVM file combines one visit. The three broad filters match the Hubble Heritage selection. The table gives the UTC start date, total integration time, approximate pivot wavelength and RGB weights for each display layer.

| Filter | Light recorded | Date | Seconds | RGB weights |
|---|---|---|---:|---|
| F450W | Blue starlight, 456 nm | 2007-02-13 | 8,800 | 0.03, 0.12, 0.87 |
| F555W | Visible starlight, 544 nm | 2007-02-14 | 4,400 | 0.13, 0.77, 0.12 |
| F814W | Near-infrared starlight, 800 nm | 2007-02-12 | 4,400 | 0.84, 0.11, 0.01 |

- `hst_11095_01_wfpc2_pc_f450w_u9x501_drz.fits`
- `hst_11095_02_wfpc2_pc_f555w_u9x502_drz.fits`
- `hst_11095_04_wfpc2_pc_f814w_u9x504_drz.fits`

## Processing

Run from the workshop root.

```powershell
python -I tools/fetch_arp272.py
python -I tools/combine_arp272.py --layers
```

The archive WCS sets the initial framing. Matched compact sources in F555W and the reference refine the geometry. The blue and infrared visits align to F555W. All brightness and colour come from the telescope observations. Weight and context maps locate isolated rejected pixels, which are interpolated within each band. A comparison across bands identifies residual cosmic rays. The common asinh stretch has a smooth black point and a soft shoulder for the bright nuclei. The script smooths the colour more than the brightness in faint regions. Three 16-bit greyscale display layers and `layers.json` in `hubble/out/layers/` reconstruct the master exactly.

## Comparison

Compared with [ESA/Hubble heic0810ap](https://esahubble.org/images/heic0810ap/), credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and K. Noll (STScI). See the matched fields in `hubble/out/comparison.jpg` and native crops in `hubble/out/crops.jpg`.

The brighter dust lanes, curved arms, compact upper spiral and chains of blue knots agree with the reference. Our left nucleus is warmer, the sky darker and the knots stand out more clearly. Light in the lower-right corner extends from a galaxy just outside this field, confirmed in the wider exposures. Blue and infrared positions have median residuals of 0.20 and 0.33 display pixels against F555W. All three filters cover the field. The overlap of WF3 and WF4 near the right edge shows no visible seam.

The outer disc retains some mottling. The brightest stars show soft coloured fringes and the sky loses a few very faint sources. Some knots merge together on enlargement. Two small F555W detector hits near (168, 772) and (793, 831) were interpolated from surrounding pixels after inspecting the other two filters.

## Framing

Coordinates in pixels from the top left. The two main centres lie near (413, 533) and (738, 538). Follow the arm from (285, 534) to the arc near (452, 423), then on to the bright knots near (872, 672). The compact spiral at (517, 298) is another useful stop. In a 3840 × 2160 frame, hold the image at about 1,800 pixels across. A brief push to 2,350 pixels across (1.3× from that opening view) is the practical limit from the still checks. Avoid holding the close view.
