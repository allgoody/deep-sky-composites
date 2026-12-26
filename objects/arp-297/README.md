# Arp 297 – NGC 5754 and NGC 5752

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [arp-297-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.34.0/arp-297-hubble-layers.zip) (17 MB). Each grayscale layer shows one stretched filter on the master image grid.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0810bt/) published on 24 April 2008 features the large spiral NGC 5754 and its smaller companion NGC 5752 at lower left. Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and W. Keel (University of Alabama, Tuscaloosa).

## Data and processing

Hubble WFPC2 programme 7467 visit 01, 14 March 1999. Each archived drizzled band integrates 2600 s. The selected blue exposure is F450W as recorded in the FITS headers. F814W supplies the red end and a mixture supplies green. The official JPEG is for comparison only. The SHA-256 ledger is hubble/src-images/week1-sha256.json.

The 2371 × 2371 field retains the 0.045498 arcsec sampling of the archive grid, with north 106.5 degrees right of vertical. The Wide Field detectors resolve less detail than the Planetary Camera at this spacing. The science and weight maps were reprojected together and the blue image adjusted by a subpixel shift from field correlations. Initial weight support above 2% of the median was 99.78% in F450W and 99.92% in F814W.

Sky offsets and noise suppression vary with detector. Weak samples, chip joins and high single-filter outliers are repaired from same-filter neighbours. Additional smoothing around the noisier Planetary Camera boundaries reduces visible transitions. Faint residual differences in noise and sharpness can remain just above and right of NGC 5752. The nonlinear stretch and local contrast enhancement emphasise the spiral arms. These display images are unsuitable for photometry.

Run the workshop Python with `-I tools/combine_arp297_laptop.py --layers` from composites-lab to generate the 16-bit RGB master, two 16-bit stretched layers and preview.


