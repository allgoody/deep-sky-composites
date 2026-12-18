# AM 0644-741 - Lindsay-Shapley Ring

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [am-0644-741-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/am-0644-741-hubble-layers.zip) (70 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A bright blue ring wraps around a golden nucleus crossed by dark dust lanes. This wide view keeps the barred spiral at upper left and the diffuse galaxy at lower right in the field.

**Hubble ACS/WFC**, 3940 × 3862 pixels at 0.050 arcsec per pixel, about 3.28 × 3.22 arcmin. North lies 70.54° left of vertical.

Data: Hubble, programme 9983 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

## Observations

Programme, PI and public access checked on 18 December 2026 in MAST with a coordinate search around the ring. The target name is `AM0644-741-D15`. Dates, exposure times and pivot wavelengths come from the FITS headers.

| Filter | Pivot wavelength | Exposure | Recorded light | Display |
| --- | ---: | ---: | --- | --- |
| F435W | 433 nm | 4 × 1400 s | Blue starlight including young stellar associations | Blue |
| F555W | 536 nm | 2200 s | Visible starlight | Green with some blue |
| F625W | 631 nm | 4 × 550 s | Red starlight and emission within the broad passband | Amber |
| F814W | 805 nm | 4 × 400 s | Near-infrared starlight | Red |

The ACS archive products have names of the form `hst_9983_VV_acs_wfc_FILTER_j8myVV_drc.fits`. Visits 01 and 02 (16 January 2004) and 03 and 04 (17 January 2004) each have `f435w`, `f625w` and `f814w` products. Visit 05 on 16 January supplied `hst_9983_05_acs_wfc_f555w_j8my05_drc.fits`.

## Rebuild

Run from the root of composites-lab.

```
python -I tools/fetch_am0644.py
python -I tools/combine_am0644.py --layers
```

The cache holds 13 primary headers and science extensions with local suffix `-sci.fits`, the F555W weight map and the comparison JPEG, about 1.64 GB in all. The master is `hubble/out/hubble-4-filters.png`. Four 16-bit greyscale PNGs and a JSON recipe in `hubble/out/layers/` reconstruct the master pixel for pixel.

Common landmarks in the published picture set the orientation and framing of F555W. FITS coordinates and measurements of matching subfields register the remaining images to that band. Each visit supplies its own sky estimate. The four offset visits in each of the blue, red and near-infrared filters cover the camera gap and allow rejection of cosmic rays. The script compares the measured light across bands for residual defects and uses the same filter's neighbours to repair bad pixels and soften saturated charge trails. The brightest foreground stars have reduced colour in their diffraction spikes and cores. The display uses the FITS flux conversion factors, a separate asinh stretch per band, luminance contrast and a soft shoulder on highlights.

## Comparison and limitations

Compared with [the full Hubble Heritage field, opo0415b](https://esahubble.org/images/opo0415b/), credited to NASA, ESA and the Hubble Heritage Team (AURA/STScI). See `hubble/out/comparison.jpg` and `hubble/out/crops.jpg` for the overall field and native detail. The master omits the last 27 rows of the reference to exclude an unobserved bottom corner.

The ring, cluster chains and central dust lanes match the release. The sky is darker and the blue arc stands out more distinctly. The horizontal diffraction spikes are interrupted where the brightest stars bled along the detector. Residual grain, occasional small coloured specks and softer texture in the low-coverage strip can be seen at full scale.

## Framing

Pixel positions are measured from the top left. The nucleus is at (2196, 1020), the brightest association in the upper arc is at (3048, 679) and the southern chain passes through (2470, 1530). At 3840 × 2160 the whole field can be fitted to the frame height. A full-width crop centred around (1970, 1105) keeps the entire ring visible. Limit a sustained close-up to 1.5 screen pixels per master pixel, approximately 1.54× from that full-width crop. Avoid a tight hold on the saturated stars. This limit is based on UHD stills.
