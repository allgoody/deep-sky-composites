# Arp 302 (UGC 9618)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [arp-302-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/arp-302-hubble-layers.zip) (13 MB). Each grayscale layer shows one stretched filter on the master image grid.

The face-on spiral sits above its edge-on companion, with a bright foreground star between them. The 1940 × 1940 master covers 97 × 97 arcseconds at the ACS/WFC grid scale of 0.05 arcsec per pixel. North is 148.54° counterclockwise from up.

## Observations

The FITS headers were checked on 24 December 2026. All three combined products were obtained from MAST and total 1,287,653,760 bytes.

| UTC date | Product | Instrument and programme | Time | Display colour |
|---|---|---|---:|---|
| 2006-01-07 | `hst_10592_54_acs_wfc_f435w_j9cv54_drc.fits` | ACS/WFC 10592, PI Aaron Evans | 1260 s | Blue starlight, displayed in blue with part of green |
| 2016-05-07 | `hst_14095_09_wfc3_uvis_f673n_icvz09_drc.fits` | WFC3/UVIS 14095, PI Gabriel Brammer | 1800 s | Narrow band at 676.6 nm, displayed in yellow |
| 2006-01-07 | `hst_10592_54_acs_wfc_f814w_j9cv54_drc.fits` | ACS/WFC 10592, PI Aaron Evans | 720 s | Near infrared starlight, displayed in red with part of green |

The narrow band includes continuum as well as possible emission features. It has not been continuum-subtracted and cannot be interpreted as a pure emission-line map.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_arp302_laptop.py --layers
```

The WCS transforms register the three images at the coarser native ACS sampling. The WFC3 footprint misses a corner of the broader ACS field. The master uses only the overlap covering both galaxies. Exposure weights and local medians identify weak samples and single-filter spikes, particularly where only one ACS exposure covered a given pixel. Corrections use neighbours in the same band. A smooth sky estimate removes an F814W background gradient. The two broad bands share a brightness stretch. F673N contributes a smaller amount of the total signal after independent smoothing. The script exports the 16-bit RGB PNG, three 16-bit greyscale layers and a preview under `hubble/out/`. The `--reuse` flag reads cached registered planes.

## Review and limitations

The [Hubble release](https://esahubble.org/images/heic0810af/) shows a wider field with two ACS bands and a derived green channel. Its spiral arms, dust lane and small edge-on galaxy to the right of the upper spiral match this three-band view. The first test used only ACS. The second added the narrower WFC3 field. The third centred the foreground star and reduced a blue halo due to the two cameras’ different point-spread patterns.

F673N is visibly grainier by itself, and the foreground star has diffraction spikes at different angles in the two cameras. The observations span ten years. Compact sources may differ in brightness or position. The disc at (1160, 695), star at (974, 966) and dust lane around (790, 1480) are measured from the top left. In 4K, show the full height or hold at up to 1.5×. A brief push to 2× shows the knots along the arms, though the smallest features soften. Motion remains untested.

Data: Hubble, programmes 10592 (PI Aaron Evans) and 14095 (PI Gabriel Brammer), from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).
