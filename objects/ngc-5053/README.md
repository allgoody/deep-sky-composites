# NGC 5053

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5053-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/ngc-5053-hubble-layers.zip) (70 MB). 5 grayscale layers, 10 masks, measured-only control, source checksums and processing notes.

DS-366 · Hubble ACS/WFC and WFC3/UVIS · 2660 × 2660 px · 0.05 arcsec per pixel · 16-bit RGB PNG

The square field spans 133 arcseconds across the cluster. It combines GO 10775 visit 02 (PI Ata Sarajedini, ACS F606W and F814W) with GO 13297 visits 32 and 33 (PI Giampaolo Piotto, WFC3 F275W, F336W and F438W). The images span several years. Residual shifts are measured from stellar positions.

F814W supplies red and F606W dominates green. The three shorter wavelengths contribute to blue, with their contribution weighted by the strength of the optical detection. This reduces the influence of single-exposure cosmic rays and can also suppress genuine UV-only sources. The asinh display adds a violet floor to the darkest tones. The brightest stars retain saturation trails.

Both ACS bands cover the full field. The short F336W and F438W exposures have gaps. Their colour contribution tapers to a mix of F275W and F606W over 12 pixels at the gap boundaries. Two missing F275W positions use nearby values of the same band. Outlier masks identify positions receiving local median corrections.

[Hubble UV Globular Cluster Survey](https://archive.stsci.edu/prepds/hugs/) comparison by Piotto et al. via MAST/STScI. The HUGS three-band UVIS colour image is matched to the sky area of this five-filter reconstruction. Restore F438W and its provenance.json under hubble/src-images/supplement.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_366_392_409.py 366 --stage --force --prepare --level --render --export
