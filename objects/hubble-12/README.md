# Hubble 12

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hubble-12-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/hubble-12-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

Two lobes of this compact planetary nebula meet at a bright blue-white waist. The 656 × 596 frame covers 29.86 × 27.13 arcsec. North lies 29.78° left of vertical. The diagonal spikes are optical diffraction.

## Observations

These six Hubble WFPC2 Planetary Camera products come from [programme 11093](https://www.stsci.edu/hst-program-info/investigators/?program=11093), PI Keith S. Noll. The public MAST files total 1,479,726,720 bytes. The archive sizes, filters and science arrays were checked. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Date | Seconds | Colour contribution |
|---|---|---:|---|
| `hst_11093_01_wfpc2_pc_f439w_u9wx01_drz.fits` | 2007-02-24 | 200 | Blue |
| `hst_11093_01_wfpc2_pc_f502n_u9wx01_drz.fits` | 2007-02-24 | 1600 | Blue and cyan |
| `hst_11093_01_wfpc2_pc_f555w_u9wx01_drz.fits` | 2007-02-24 | 120 | Green |
| `hst_11093_01_wfpc2_pc_f656n_u9wx01_drz.fits` | 2007-02-23 | 1600 | Cyan |
| `hst_11093_01_wfpc2_pc_f658n_u9wx01_drz.fits` | 2007-02-24 | 1600 | Red |
| `hst_11093_01_wfpc2_pc_f675w_u9wx01_drz.fits` | 2007-02-24 | 120 | Orange |

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_hubble12_laptop.py --layers
```

The script projects weighted science images onto a common 0.045523 arcsec grid. Two field stars constrain subpixel corrections and shifts of about two pixels per axis in F555W and F675W. The display uses signal-dependent smoothing, arcsinh stretches, local contrast and highlight compression. The F502N and F658N measurements separate cyan light near the waist from the warm lobes.

The output directory `hubble/out/` contains the RGB16 master, JPEG preview, six stretched 16-bit grayscale layers and six matching masks. White mask pixels mark usable samples. Black marks samples interpolated from same-band neighbours before stretching, including the saturated core and affected margins in F502N and F656N. This affects at most 0.41% of any layer. The blue F439W frame retains direct central coverage. The composite cannot recover the true peak brightness.

## Review

The [published Hubble view](https://esahubble.org/images/heic1316a/) uses the same filters and supplied the framing and colour reference. The star pattern, spikes, lobe rims and arcs align. Slight mottling persists in faint light. At 4K an inset works best. The 1.5× and 2× stills become soft. A gentle move from the upper lobe at (298, 239) through the waist at (328, 298) toward the lower lobe at (372, 362) keeps the arcs in view. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA. Acknowledgement to Josh Barrington.
