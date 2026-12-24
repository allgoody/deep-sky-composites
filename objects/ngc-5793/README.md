# NGC 5793

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5793-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/ngc-5793-hubble-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid.

A dust lane divides the nearly edge-on disc and crosses the luminous centre of this Seyfert galaxy. The 3231 × 1352 view covers about 128 × 53.6 arcseconds at the native drizzled sampling of 0.03962 arcseconds per pixel. North is 61.1° clockwise from up.

## Observations

The MAST product headers were checked on 24 December 2026. Hubble WFC3/UVIS observed the field on 9 August 2009 for programme 11832, visit 01, PI Eric Perlman. The two combined products total 821,560,320 bytes.

| Product | Exposure | Pivot wavelength | Display |
|---|---:|---:|---|
| `hst_11832_01_wfc3_uvis_f475w_ib8t01_drc.fits` | 1600 s | 477.3 nm | Blue and part of green |
| `hst_11832_01_wfc3_uvis_f775w_ib8t01_drc.fits` | 720 s | 765.0 nm | Red and part of green |

The two broad filters sample blue and far-red starlight. Their relative brightness determines hue. There is no independent green measurement.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc5793_laptop.py --layers
```

The script maps the science and exposure-weight planes onto the same grid using the FITS sky coordinates. In two strips with single-exposure coverage, high positive residuals without matching signal in the other filter were interpolated from surrounding pixels in their own band. A local median also suppresses isolated hits elsewhere. Faint regions receive stronger smoothing. The two signals are balanced and combined before the brightness stretch, with a soft roll-off for highlights. The output folder `hubble/out/` contains a 16-bit RGB PNG, a preview and two separate stretched 16-bit layers. The optional `--reuse` flag uses the cached projected planes.

## Review and limitations

The [ESA/Hubble comparison](https://esahubble.org/images/potw1411a/) shows the same dust branches and bright star to the upper right. This version trims the top and bottom, avoiding mottled background contamination at the lower F775W edge. The first run revealed cosmic-ray streaks in two vertical strips. The second corrected these and trimmed the edges. The third softened the yellow core and increased local contrast in the dust lane.

Some grain survives near the faint outskirts. The centre appears warmer than in the release. The detector strips have less reliable fine detail. The nucleus near (1610, 680), the lower dust lane near (1530, 780) and the upper-right star near (2870, 405) are measured from the top left. For 4K, fit to width or hold at up to 1.5×. Use 2× only briefly, as the fine dust becomes soft. Stills were checked, motion is untested.

Data: Hubble, programme 11832 (PI Eric Perlman), from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, and E. Perlman (Florida Institute of Technology). Acknowledgement: Judy Schmidt.
