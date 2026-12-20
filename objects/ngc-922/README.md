# NGC 922 — a broken ring of star formation

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-922-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/ngc-922-hubble-layers.zip) (78 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble resolves the uneven arc into red-pink emission knots and blue stellar associations. A faint plume extends upward from the bright centre.

**Image** — `hubble-5-filters.png`, 3291 × 3291 pixels. The field spans about 130 arcseconds, sampled at 0.0396 arcseconds per pixel. North points about 52.6° left of vertical. The WFPC2 data have coarser native sampling than the WFC3 grid.

## Observations

Data from the Hubble Advanced Products single-visit mosaics at MAST. Dates are UTC, from the FITS headers.

| Camera | Filter | Signal | Display role | Date | Exposure |
|---|---|---|---|---|---:|
| WFPC2 | F439W | Blue starlight | Blue | 2007-06-25 | 3600 s |
| WFPC2 | F547M | Visible continuum | Green | 2007-06-26 | 3600 s |
| WFC3/UVIS | F621M | Red continuum | Neutral luminance and continuum estimate | 2010-02-08 | 1613 s |
| WFC3/UVIS | F665N | Redshifted Hα region plus continuum | Rose red for emission excess | 2010-02-08 | 6662 s |
| WFPC2 | F814W | Far-red and near-infrared starlight | Red | 2007-06-26 | 3600 s |

### Archive files

- `hst_11112_01_wfpc2_pc_f439w_ua0y01_drz.fits`
- `hst_11112_02_wfpc2_pc_f547m_ua0y02_drz.fits`
- `hst_11836_01_wfc3_uvis_f621m_ib8p01_drc.fits`
- `hst_11836_01_wfc3_uvis_f665n_ib8p01_drc.fits`
- `hst_11112_02_wfpc2_pc_f814w_ua0y02_drz.fits`

## Processing

Run `python -I tools/combine_ngc922.py --layers` from the workshop root. Add `--reuse` to reuse the registered data arrays. The five 16-bit grayscale layers show each cleaned filter with its own display stretch before continuum subtraction.

The script aligns mosaics using FITS coordinates and compact sources matched to [ESA/Hubble heic1218a](https://esahubble.org/images/heic1218a/). The comparison image provides geometry only. All brightness and colour come from the five exposures. The median registration residual ranges from 0.12 to 0.77 output pixels. Local same-band interpolation repairs flagged samples and extreme detector hits near the WFC3 gap.

After sky subtraction the relative gains for the five table rows are 37, 12.7, 1, 5 and 6.3. The luminance combines 83% F621M with 17% scaled F665N capped at 1.4 times the continuum. Smoothed WFPC2 channel ratios give the continuum its colour. The positive excess of scaled F665N over 1.04 times F621M plus a 0.003 noise threshold is weighted by local signal and added in rose red. A shared inverse hyperbolic sine stretch compresses the dynamic range. The image is for display, unsuitable for quantitative line measurements.

## Comparison and viewing

The nucleus, plume, eastern knots and lower arc match the structures in the Hubble release. Our sky is darker and our lower ring has stronger blue and pink contrast. Full-size checks covered the centre-left ring, lower star-forming complex and detached right-hand group.

The two WFC3 bands cover the frame. The three WFPC2 bands overlap across about 92% of it. Colour from WFPC2 fades at the edges of its coverage, and the separate grayscale layers retain the footprint. Low-signal colour mottling and a few bright specks remain. The strip across the upper part of the central star-forming region has less exposure and some softened small sources.

Pixel positions measured from the top left. Start on the whole ring and move from the nucleus near (1320, 1820) toward the southern complex at (1825, 2660) or the detached group near (2610, 1520). For 4K, keep a held view below 1.5 screen pixels per image pixel and avoid sustained close-ups of the chip boundary.

Data: NASA/ESA Hubble Space Telescope, [programme 11112](https://www.stsci.edu/hst-program-info/program/?program=11112) (PI Gerhardt Meurer) and [programme 11836](https://www.stsci.edu/hst-program-info/program/?program=11836) (PI Andrea H. Prestwich), from MAST/STScI. Processing: Mind Margins.
