# 47 Tucanae • DS-159

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [47-tucanae-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/47-tucanae-hubble-layers.zip) (45 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes the unrepaired 2010 view and masks for short-exposure and local repairs across 3.03% of the field.

This north-up view of the NGC 104 cluster field combines two NASA/ESA Hubble ACS/WFC filters. The 2992 × 4000 pixel crop uses the native 0.05 arcsec scale. Star positions guided a shift from the nominal coordinates and a slight trim relative to the reference field. The [comparison image opo1325b](https://esahubble.org/images/opo1325b/) is credited to NASA, ESA, H. Richer and J. Heyl (University of British Columbia), and J. Anderson and J. Kalirai (STScI). No reference pixels were composited.

The primary data are drizzled F606W and F814W mosaics from 1 October 2010, programme 11677 visit 12. Long integrations produce extensive saturation and charge bleeding. Shorter exposures from programme 9656 visit 11, 13 September 2002, provide 22 seconds of F606W and 30 seconds of F814W over about 88% of the field. The separate short directory holds the supplemental source ledger. The two display layers represent the repaired bands with an asinh stretch. F606W contributes blue, F814W red, and both supply green.

## Registration and limitations

After WCS alignment I fit an affine correction from 175 and 177 independent image tiles respectively. I removed the remaining median offsets using stellar centroids. A check of 2837 F606W and 4060 F814W peaks gave median separations of 0.11 pixel in each band and 90th percentiles of 0.35 and 0.24 pixel. Some stars have larger displacements between epochs. The comparison uses the 2010 image outside marked areas to avoid layering two complete epochs.

The affected mask marks 362057 pixels (3.03%) selected by vertical saturation structure, margins or missing weight. Where both registered short images support a consistent signal I used that light. Elsewhere I estimated the obscured background from nearby 2010 samples. The short and local masks flag those contributions, with overlap where they blend. Each affected pixel may also retain some of its original measurement at the transition. These repairs cannot recover every star or the flux of saturated cores. Residual bleed, colour shifts and small transitions remain around bright stars. The unrepaired JPEG shows the 2010 stretch before correction. Use the original FITS for photometry or astrometry.

From this object's directory, rebuild using the workshop Python and both restored input sets.

    python -I hubble/out/combine_47tuc.py --prep --register --raw --fixed --export
