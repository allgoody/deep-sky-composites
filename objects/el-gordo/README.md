# El Gordo (ACT-CL J0102-4915)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [el-gordo-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/el-gordo-webb-layers.zip) (74 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A galaxy cluster seen through eight near-infrared filters. The narrow diagonal streak below the centre and the red hook on the right are images of two more distant galaxies distorted by gravitational lensing.

## Image

`webb-8-filters.png` is 4176 × 4176 pixels at 0.03114 arcsec per pixel, about 2.17 arcminutes across. The centre is near RA 15.73064°, Dec −49.26039° (ICRS). North is about 5.2° right of vertical. East is to the left and slightly up. The top left pixel is (0, 0).

## Observations

JWST NIRCam, programme [1176](https://www.stsci.edu/jwst/science-execution/program-information?id=1176) (PEARLS, PI Rogier A. Windhorst), observation 241, target 012, EL-GORDO. The eight public level-3 mosaics have DATE-OBS 2022-07-29. The archive data are in MJy/sr.

| Filter | Observed signal | Display colour | MAST product |
|---|---|---|---|
| F090W | Short-wave light from foreground stars and galaxies | Deep blue | `jw01176-o241_t012_nircam_clear-f090w_i2d.fits` |
| F115W | Short-wave galaxy continuum | Blue | `jw01176-o241_t012_nircam_clear-f115w_i2d.fits` |
| F150W | Galaxy continuum and compact sources | Sky blue | `jw01176-o241_t012_nircam_clear-f150w_i2d.fits` |
| F200W | Starlight and structure in the arcs | Cyan | `jw01176-o241_t012_nircam_clear-f200w_i2d.fits` |
| F277W | Redshifted galaxy light | Yellow green | `jw01176-o241_t012_nircam_clear-f277w_i2d.fits` |
| F356W | Long-wave continuum of galaxies | Amber | `jw01176-o241_t012_nircam_clear-f356w_i2d.fits` |
| F410M | Medium band sampling the red end of the spectrum | Orange | `jw01176-o241_t012_nircam_clear-f410m_i2d.fits` |
| F444W | Longest-wave light from red sources and arcs | Red | `jw01176-o241_t012_nircam_clear-f444w_i2d.fits` |

All filters also contain other sources. Rest-frame wavelengths depend on the redshift of each galaxy. Colour represents the measured bands in wavelength order.

## Reproduction

Run in the workshop root with Python, NumPy, OpenCV, Astropy, Pillow and Requests installed.

```sh
python -I tools/fetch_elgordo.py
python -I tools/combine_elgordo.py --register --prepare --clean --layers
```

The fetch script retains full primary headers and SCI and WHT extensions (1,824,952,320 bytes), omitting ERR, CON and ancillary extensions of the 6.39 GB set. It also downloads the ESA/Webb reference. The second script uses the reference for source positions, framing and visual comparisons only. No press-image values enter the colour layers.

The cluster lies within one module of these two-module mosaics. All eight weight maps were checked. Dithers cover the short-wave detector seams at reduced depth. Only small invalid regions are repaired using neighbours from the same filter. Saturated cores take a value from the bright rim. Empty sky between the galaxies allows direct removal of slow background variations and row noise on each native grid. A single fitted rotation, reflection, shift and scale per band registers the result. Isolated sharp spikes unsupported by a second band are filtered. Weak signal is smoothed more than bright structure. Each stretched layer is stored as a 16-bit greyscale PNG. The recipe gives the colours, levels and final stretch. The script checks exact reconstruction.

## Comparison and limits

Reference [ESA/Webb elgordo1](https://esawebb.org/images/elgordo1/) by NASA, ESA, CSA, J. Diego and collaborators. The workshop saves a matched field in `webb/out/comparison.jpg` and native crops in `webb/out/crops.jpg`.

Both lens arcs and the chain of cluster galaxies at upper right agree with the release. The Fishhook is more orange here and the Thin One has a cooler central ridge. The sky is darker and less grainy, with fewer of the very faint sources visible. The smooth sky correction can suppress diffuse intracluster light. The short-wave detector glow was reduced by subtracting a local background measured only in regions where F277W shows little signal. Fine mottling remains at low coverage and there can be small residual colour specks. Saturated foreground stars retain coloured diffraction spikes. The weakest registration is F090W, with 35 matched inliers and a median deviation of about one output pixel across the reference matches. This display image is unsuitable for photometry.

## Framing

The Thin One crosses approximately (1480, 2200) to (1960, 2610). The Fishhook is near (4050, 1270), close to the right edge. The bright diffraction-spiked star is around (2410, 1365). A 3840 × 2160 crop from (336, 610) holds both arcs. A tighter 2560 × 1440 crop centred on the Thin One can be displayed at 1.5× for UHD. Avoid tighter sustained views. These framing tests used stills only.

## Credit

Data: JWST, programme 1176 (PI Rogier A. Windhorst), from MAST/STScI. Processing: Mind Margins.
