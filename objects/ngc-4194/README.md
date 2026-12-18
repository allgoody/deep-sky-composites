# Medusa merger (NGC 4194)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [ngc-4194-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/ngc-4194-hubble-layers.zip) (16 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A dark lane divides the luminous centre. A chain of blue knots extends toward the lower right. The 2073 x 2082 image covers the central field at 0.0396 arcseconds per pixel. North is 134.65 degrees clockwise from up.

## Observations

Data from Hubble WFC3/UVIS programme 14066 (PI Angela Adamo), visit 07, via MAST/STScI. Processing by Mind Margins.

| Filter | Pivot (nm) | Date (UTC) | Seconds | Display colour |
| --- | ---: | --- | ---: | --- |
| F336W | 335.46 | 2016-04-16 | 2100 | Blue |
| F438W | 432.57 | 2016-04-17 | 1000 | Cyan |
| F555W | 530.82 | 2016-04-17 | 600 | Amber |
| F665N | 665.59 | 2016-04-17 | 1467 | Red |

The red layer estimates redshifted H-alpha and [N II] after approximate continuum removal. It is intended for display only. Processing corrects a trail in F555W and rejects isolated cosmic-ray hits near the detector gap, including an intense F665N artifact to the right of the galaxy.

## Comparison

The [ESA/Hubble & NASA image, A. Adamo](https://esahubble.org/images/potw1939a/) guided registration and comparison. The fit matched 146 features with a median offset of 0.30 pixels. Our core looks pinker and some faint orange background galaxies appear dimmer. Fine grain and isolated flecks remain in the dark sky.

## Rebuild

Run from the workshop root.

```powershell
python -I tools/fetch_ngc4194.py
python -I tools/combine_ngc4194.py --layers
```

The master is `hubble-4-filters.png`. Four 16-bit display layers and their JSON recipe in `hubble/out/layers/` reconstruct the RGB image pixel for pixel.
