# Arp 299

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [arp-299-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/arp-299-hubble-layers.zip) (64 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values. An additional mask marks estimated colour in the RGB composite.

Two bright stellar concentrations bracket a dark lane in the merging system. A faint blue complex extends toward the lower left. The wider field shows pale tidal material and small background galaxies.

## Observations

Four calibrated HST drizzle products from MAST total 1,435,325,760 bytes. The local filenames and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

- ACS/WFC, programme 10592 visit 38, PI Aaron Evans, 19 March 2006. F435W 1425 s and F814W 830 s.
- WFC3/UVIS, programme 14066 visit 03, PI Angela Adamo, 12 June 2016. F555W 720 s and F665N 1799 s.

## Rendering

Run `tools/combine_arp299_laptop.py --layers` with the workshop environment. The script reprojects weighted science arrays to 3823 × 3823 at 0.05006 arcsec per pixel. North is 172.28° clockwise from vertical. WCS registration and small residual affine corrections to F435W and F555W bring common features into agreement to approximately 0.1 pixel RMS on the fitted patches. Narrowband morphology differs from the continuum and was checked for subpixel alignment on the central knots.

F435W and F814W supply blue and red. Green blends these with F555W, tapering at its footprint edge. F665N adds a red accent where it is bright relative to the broad bands. The display stretch uses sky subtraction, spike rejection, gentle shadow smoothing, an inverse hyperbolic sine curve and highlight rolloff.

### Estimated colour in one strip

A narrow, low-weight stripe across F435W left a spurious blue streak below the centre. The RGB rendering uses measured F555W brightness plus the local F435W minus F555W difference interpolated from either side. The estimate fades at the edges, avoids bright sources and applies only where F555W is present. The separate F435W layer retains its own signal with outlier rejection and smoothing. The grayscale `masks/colour-estimate.png` gives the blend fraction from black (none) to white (full). Nonzero values cover 1.16% of the field.

The 16-bit RGB master, preview, four 16-bit display layers and masks are in `hubble/out/`. White pixels in the four filter masks mark retained coverage before display blending. Both ACS bands cover more than 99.9%, F555W 68.7% and F665N 69.4%. The outer field uses ACS colours alone.

## Review

The [ESA/Hubble comparison](https://esahubble.org/images/heic0810as/) predates the WFC3 observations. `closeup-comparison.jpg` shows our central crop on the left and the published field on the right. Small colour differences, isolated specks near detector joins and a smoother faint halo remain. At 4K the wide frame shows both the central pair and the blue extension. A slow move from (1170, 2240) to (1920, 1620) at 1.5× retains the dark lane. At 2× noise becomes visible in the outskirts. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).
