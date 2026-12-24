# Sunburst Arc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [sunburst-arc-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/sunburst-arc-hubble-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid.

The brightest lensed arc crosses the upper centre of this Hubble composite. A second arc curves down to the right, with additional images along the right and lower left. The two brightest foreground stars have conspicuous diffraction spikes. The field covers 104.0 × 96.8 arcseconds, with north 4.96° left of vertical. The 2600 × 2420 grid samples 0.04 arcseconds per pixel.

## Archive inputs

Programme, principal investigator, observing date, filter and exposure time were checked against MAST product headers on 24 December 2026. Four inputs total 864,679,680 bytes.

| MAST product | Investigator | Date | Seconds | Display colour |
|---|---|---|---:|---|
| hst_15949_z4_wfc3_uvis_f275w_ie2uz4_drc.fits | Gladders | 2020-12-30 | 5984 | near ultraviolet, blue |
| hst_15377_01_wfc3_uvis_f606w_idpv01_drc.fits | Bayliss | 2018-09-27 | 1484 | visible, blue-green |
| hst_15101_01_acs_wfc_f814w_jdl901_drc.fits | Dahle | 2018-02-22 | 5280 | red and near infrared, amber |
| hst_15377_01_wfc3_ir_f160w_idpv01_drz.fits | Bayliss | 2018-09-27 | 1358.81 | near infrared, red-orange |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_sunburst_laptop.py --layers

Output files in hubble/out include the 16-bit RGB master hubble-4-filters.png, preview.jpg and four stretched 16-bit grayscale layers in layers/.

The four archive images were mapped to a common grid using the FITS WCS and fitted residual transformations from point sources. F814W anchors the alignment. The accepted matches numbered 59 in F275W, 649 in F606W and 755 in F160W. The optical and infrared data have coarser native sampling than the UVIS frame. Weight maps control resampling. The two longest filters cover the final crop completely. Missing pixels account for about 7.3% of F275W and 1.3% of F606W. Unobserved regions remain black in those layers. The F606W layer also excludes an internal reflection at the upper left.

Six colour trials and two checks of the foreground star trail addressed the internal reflection, saturated star trails, mask edges and colour noise. Isolated narrow positive peaks lacking support in other filters are reduced. The script smooths faint areas more than the arcs, subtracts a field background, stretches each band with an inverse hyperbolic sine curve and combines the layers in wavelength order. Detector charge trails are interpolated from adjacent same-channel samples. The composite fades toward the two fully sampled bands with neutral colour at the F606W chip gap and reflection. The layers retain their own footprints. A pixel-level audit counted 457,215 missing F275W samples and 83,240 missing F606W samples. Every one was zero in the corresponding exported PNG. F814W and F160W have zero missing pixels in this crop. At the display stage the F606W gap mask is smoothed with a 5-pixel Gaussian. Its union with the reflection mask is feathered with a 16-pixel Gaussian. The feather controls a transition to monochrome luminance made from 78% stretched F814W and 22% stretched F160W, before contrast adjustment. This changes only the display mix. No signal is borrowed to fill missing filter data.

The [ESA/Hubble image heic1920a](https://esahubble.org/images/heic1920a/) shows a wider field with similar orientation. Its 2019 publication predates the 2020 F275W exposure here. The workshop crop concentrates on the arcs and avoids the infrared detector boundary. Expect softer infrared detail, a few blue specks and residual traces of saturation around the bright foreground stars. Colour is less reliable in the F606W gap across the left star, at the reflection and along the UV footprint. Avoid these locations for close zooms. In 4K footage, start with the whole frame and favour the upper arc for a short push-in up to 1.5× native pixel scale. Motion has not been tested.

Science data from HST WFC3 and ACS through MAST/STScI. Workshop processing by Mind Margins.

Reference credit: ESA/Hubble, NASA, Rivera-Thorsen et al.
