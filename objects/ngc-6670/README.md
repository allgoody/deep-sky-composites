# NGC 6670

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6670-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/ngc-6670-hubble-layers.zip) (9 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two nearly edge-on galaxies meet along a broken lane of dust. The 1600 × 1000 master covers 80 × 50 arcseconds at the ACS/WFC grid scale of 0.05 arcsec per pixel. North is 149.63° clockwise from up.

## Observations

The FITS headers were checked on 24 December 2026. Four combined MAST products total 878,529,600 bytes.

| UTC date | Product | Instrument and programme | Time | Display colour |
|---|---|---|---:|---|
| 2005-10-31 | `hst_10592_70_acs_wfc_f435w_j9cv70_drc.fits` | ACS/WFC 10592, PI Aaron Evans | 1425 s | Blue and part of green |
| 2005-10-31 | `hst_10592_70_acs_wfc_f814w_j9cv70_drc.fits` | ACS/WFC 10592, PI Aaron Evans | 830 s | Red and part of green |
| 2016-01-11 | `hst_14095_15_wfc3_ir_f110w_icvz15_drz.fits` | WFC3/IR 14095, PI Gabriel Brammer | 298.46 s | Amber |
| 2016-01-11 | `hst_14095_15_wfc3_ir_f132n_icvz15_drz.fits` | WFC3/IR 14095, PI Gabriel Brammer | 1002.17 s | Red |

The F132N layer includes the underlying continuum. Do not interpret it as a map of a single emission line.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc6670_laptop.py --layers
```

The WCS transforms align the four frames. Both cameras cover the full crop. The script weights the samples by exposure coverage, rejects single-filter spikes in the low-weight ACS strip and replaces poor samples with local estimates from the same band. A sloping sky estimate removes a background gradient in F110W. The optical pair shares an inverse hyperbolic sine stretch. The two coarser infrared bands contribute warm colour at lower weight. The script exports a 16-bit RGB PNG, four 16-bit greyscale layers and a preview under `hubble/out/`. The `--reuse` flag reads cached registered planes.

## Review and limitations

The [Hubble release](https://esahubble.org/images/heic0810ah/) shows a wider field with two ACS bands and a derived green channel. The blue knots, the curved lane and the two bright centres line up with that view. In this closer four-band version the infrared signal brightens dust-obscured areas. The final pass reduced the amber contribution and darkened the faint background. There is still grain in the dim outer regions, especially in the narrow band. The two observing runs are over ten years apart.

From the top left, follow the disc near (616, 604) across the lane at (874, 554) to the bright region near (1180, 410). For a 4K frame use an inset at up to 1.5× or a brief push to 2×. Filling the height takes 2.16× and softens fine detail. Motion remains untested.

Data: Hubble, programmes 10592 (PI Aaron Evans) and 14095 (PI Gabriel Brammer), from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).
