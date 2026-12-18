# Arp 148 (Mayall's Object)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-148-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/arp-148-hubble-layers.zip) (3 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A ring of blue knots wraps around a rusty nucleus at right. The luminous body of the companion runs in from the left, broken by dark dust lanes near the centre of the frame.

## Hubble WFPC2

`hubble-4-filters.png` is 1,027 × 1,027 pixels, 51.2 arcseconds square, with north almost straight up and east left. The field is centred near RA 165.97295°, Dec +40.85001° (J2000). Its 0.0499 arcsecond sample spacing matches the Heritage view. The whole field falls on WF3, whose 0.1 arcsecond detector pixels give roughly 515 × 515 independent samples. The `pc` in the archive names refers to the combined four-chip product.

Data: Hubble, programme 11091 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

Checked the MAST observation table and FITS headers on 2026-12-18. Each public HAP-SVM file is the combined drizzle product from one visit. The table gives the start date in UTC, total integration time, approximate pivot wavelength and relative RGB weights before the common display level.

| Filter | Light recorded | Date | Seconds | RGB weights |
|---|---|---|---:|---|
| F450W | Blue starlight, 456 nm | 2007-04-28 | 9,600 | 0.020, 0.130, 0.900 |
| F555W | Visible starlight, 544 nm | 2007-04-27 | 4,400 | 0.055, 0.415, 0.065 |
| F606W | Broad visible continuum and emission lines, 600 nm | 2007-04-28 | 4,400 | 0.185, 0.370, 0.030 |
| F814W | Near-infrared starlight, 800 nm | 2007-04-29 | 4,400 | 0.740, 0.085, 0.005 |

- `hst_11091_01_wfpc2_pc_f450w_u9wv01_drz.fits`
- `hst_11091_02_wfpc2_pc_f555w_u9wv02_drz.fits`
- `hst_11091_03_wfpc2_pc_f606w_u9wv03_drz.fits`
- `hst_11091_04_wfpc2_pc_f814w_u9wv04_drz.fits`

## Processing

Run from the workshop root.

```powershell
python -I tools/fetch_arp148.py
python -I tools/combine_arp148.py --layers
```

The WCS provides the initial orientation and scale. Matches of compact features between F606W and the reference refine that geometry. Each other visit is aligned to F606W. The telescope data supply all brightness and colour. The weight and context maps check coverage. A comparison between filters identifies isolated cosmic-ray hits. A shared asinh stretch preserves relative brightness across the pair, with smoothing in low-signal areas and a soft shoulder on bright knots. The four 16-bit display layers and `layers.json` in `hubble/out/layers/` reconstruct the PNG exactly. These layers are for visualisation.

## Reference and limitations

Compared at full resolution with [ESA/Hubble heic0810ae](https://esahubble.org/images/heic0810ae/), credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)–ESA/Hubble Collaboration, A. Evans, K. Noll and J. Westphal. [NASA's release notes](https://science.nasa.gov/asset/hubble/hubble-interacting-galaxy-arp-148/) list ACS/WFC and WFPC2 observations from 1995, 2005 and 2007, including F336W ultraviolet light. This version uses only the 2007 WFPC2 programme, including F555W in place of F336W.

The blue knots, dust lanes, offset nucleus and long companion match the reference geometry. The companion appears warmer, and the ring is bluer than the release. Our sky is darker, with a little mottling in the faint outer halo and some loss of the very faintest sources. The small clusters soften when enlarged. Coverage is complete in all four filters with no detector seam crossing the frame. Median positional residuals against F606W are 0.39 to 0.64 display pixels.

## Framing

Coordinates measured in pixels from the upper left. Follow the companion from (245, 500) through the dusty centre at (430, 510) to the ring nucleus at (686, 578), then up to the northern arc near (640, 355). In a 3840 × 2160 frame, display the image about 1,420 pixels wide with a title alongside. A brief push to 1,850 pixels wide is the practical limit from the still checks. Avoid holding a close crop.
