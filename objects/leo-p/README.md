# Leo P

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [leo-p-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/leo-p-webb-layers.zip) (16 MB). Each grayscale layer shows one stretched filter on the master image grid.

Stars of Leo P spread across the lower right against distant background galaxies. The 1980 × 1994 field spans about 61.0 × 61.4 arcseconds. The sampling is 0.0308 arcsec per pixel. North is 30.54° clockwise from up.

## Observations

Three public JWST NIRCam mosaics from MAST total 1,175,083,200 bytes. Product sizes, programme, filters, science and weight geometries were verified. The SHA-256 ledger is `webb/src-images/week1-sha256.json`. Effective seconds are header values for the combined products. Depth varies across the field.

| Product | Start date | Seconds | Colour |
|---|---|---:|---|
| `jw01617-o001_t001_nircam_clear-f090w_i2d.fits` | 2023-04-08 | 66138.506 | Blue |
| `jw01617-o001_t001_nircam_clear-f150w_i2d.fits` | 2023-04-12 | 39683.105 | Green |
| `jw01617-o001_t001_nircam_clear-f277w_i2d.fits` | 2023-04-08 | 105821.611 | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_leop_laptop.py --layers
```

The script projects weighted science arrays onto a common grid using the FITS coordinates. The two shorter wavelengths use cubic interpolation and the coarser F277W array uses linear interpolation. The frame is trimmed to the shared field. Three diffraction spikes from bright sources outside the crop cross Leo P. The script subtracts transverse profiles estimated in overlapping segments of each band. Sparse gaps and extreme negative samples are interpolated from same-band neighbours, affecting less than 0.02% in each band. Signal-dependent smoothing, arcsinh stretches and infrared colour ratios separate the blue stars from the warm galaxies.

The 16-bit RGB PNG, three 16-bit display layers and JPEG preview are in `webb/out/`.

## Review

The [ESA/Webb reference](https://esawebb.org/images/LeoP/) uses the same three filters. The star distribution and upper galaxies agree. The brightest galaxies look softer and faint diffraction traces, grain and occasional coloured specks remain. The public image provided framing and comparison only. At 4K the wide view preserves the context. The 1.5× and 2× stills become increasingly soft. For a gentle move follow the large spiral at (600, 650) toward the blue association near (1190, 1630), measured from the top left. Motion remains untested.

Data from the NASA/ESA/CSA James Webb Space Telescope via MAST/STScI. Programme 1617, PI Kristen McQuinn. Processing by Mind Margins.

Reference credit — NASA, ESA, CSA, K. McQuinn (STScI), J. DePasquale (STScI).
