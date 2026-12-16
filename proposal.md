# Does the ultraviolet magnesium glow outlast the flash of a stellar flare?

A flare on AD Leonis can brighten both the near-ultraviolet continuum and emission from singly ionized magnesium (Mg II). If the continuum fades first, the mix of ultraviolet radiation reaching a nearby planet changes throughout the event. We propose to measure that change directly in a single star. The primary result is the time evolution of the magnesium excess relative to the continuum; a planetary atmosphere model is not required.

![Illustrative observing sequence and predicted signals; simulated data.](thumbnail.png)

## Why AD Leo, and why LASP?

AD Leo (Gliese 388) is an active M dwarf with an unusually well documented flare spectrum. Observations of its 1985 giant flare show why an optical brightness measurement alone cannot recover the near-UV energy distribution. A LASP near-UV spectrum can give us simultaneous light curves near 280 nm and on either side. Simultaneity matters: switching filters during a fast flare can turn a time lag into an apparent color change. We sum the Mg II doublet rather than requiring its two lines to be resolved.

## Requested observations

Request eight independent 90-minute usable windows on AD Leo (12 hours on target), spread across at least four days rather than triggered on an optical alert. This gives a known selection function and a chance of recording the rise. Budget another 60 minutes on source for calibration-star visits across the campaign; slews, acquisition and occultation gaps are extra. Update AD Leo's catalog coordinates for proper motion at the observing epoch. Record actual live intervals.

Ask for time-resolved spectra that can be binned to 30 seconds in bright intervals and 120 seconds in quieter ones. Begin with a 278.5–281.5 nm feature window; use 273–276 and 284–287 nm to estimate the local continuum beneath it. Inspect the archived spectrum convolved to the measured instrument resolution for blends and fix the final band edges before looking at flare outcomes. Amateur observers can contribute simultaneous UTC-stamped optical light curves, filter names, comparison stars, and uncertainties.

## Can the instrument do it?

Fold a quiescent archival UV spectrum and a set of scaled flare spectra through the measured effective area, background, extraction aperture, and line-spread function. Test both faint-quiescent sensitivity and the detector's bright-source limit during a flare. Review local and total peak rates with the instrument team before approval; shorten bins for time analysis only, since rebinning cannot protect a photon-counting detector. If plausible flares exceed the approved bright-source envelope, do not execute on AD Leo.

Require recovery of an injected two-minute offset between continuum and line decay in at least 80% of realizations at the chosen flare-strength threshold. Include pointing drifts, dead time, interruptions and measured background. If 120-second binning is the finest useful cadence, report integrated flare fluences and drop the lag claim.

## Reduction and decision

Derive time-dependent backgrounds on both sides of the trace, track the wavelength solution and centroid, correct for detector live time, and use a spectrophotometric standard to check for wavelength-dependent drift. Flag discontinuities in acquisition or detector rate. Determine the quiescent level from adjacent stable data. Define events using the continuum alone: three consecutive bins above the local baseline by three standard deviations, with thresholds checked on quiet control intervals.

For each event fit the continuum-subtracted Mg II and continuum excesses jointly, with separate decay times and a common exposure window. The signed quantity of interest is $\Delta\tau=\tau_{\rm Mg}-\tau_{\rm cont}$. Propagate continuum subtraction into the line uncertainties. Report a longer line decay only for an event with a 95% interval wholly above zero, observed return toward baseline, and a result stable to alternate background regions. Report all qualifying events and their intervals; a handful of events cannot establish a universal flare law.

If no events pass selection, publish recovery efficiency versus flare fluence and the useful exposure. With zero detections, an approximate 95% upper rate for a specified detectable flare class is $3/T_{\rm eff}$, where effective exposure includes its detection efficiency. Release the band definitions, time-tagged light curves, masks, and injection scripts so a second group can reproduce both detections and limits.

## Sky position

The map marks AD Leonis at ICRS right ascension 154.901170° and declination +19.870003° (catalog position at epoch J2000.0). Propagate the proper motion to the observing epoch for acquisition. [SIMBAD catalog position](https://simbad.cds.unistra.fr/simbad/sim-id?Ident=AD+Leo)

## Scientific starting points

- [Hawley & Pettersen, the 1985 AD Leo flare](https://ui.adsabs.harvard.edu/abs/1991ApJ...378..725H/abstract)
- [Modern interpretation of the near-UV flare continuum and blends](https://doi.org/10.3389/fspas.2022.1034458)
