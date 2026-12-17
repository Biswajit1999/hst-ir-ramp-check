# Verified documentation anchors

The interpretation in this release is anchored to official STScI documentation rather than an unverified literature placeholder.

- [WFC3 Data Handbook: WFC3 file structure](https://hst-docs.stsci.edu/wfc3dhb/chapter-2-wfc3-data-structure/2-2-wfc3-file-structure) — defines the WFC3/IR IMA extension organization and calibrated units.
- [WFC3 Data Handbook: IR data calibration steps](https://hst-docs.stsci.edu/wfc3dhb/chapter-3-wfc3-data-calibration/3-3-ir-data-calibration-steps) — documents `UNITCORR`, `NLINCORR`, and the calibrated ramp-processing sequence.
- [WFC3 Data Handbook: IR scanned data](https://hst-docs.stsci.edu/wfc3dhb/chapter-10-wfc3-spatial-scan-data/10-2-ir-scanned-data) — reinforces the interpretation of calibrated IMA data products.
- [MAST HST archive](https://mast.stsci.edu/portal/Mashup/Clients/Mast/Portal.html) — authoritative source for the products recorded in `data/manifest.csv`.

Access dates and immutable data receipts are stored with the repository release. These sources support the data-model interpretation; they do not imply endorsement of this analysis by STScI.

## Detector response versus count-rate response — 2026-12-17

[STScI WFC3 Data Handbook §7.6](https://hst-docs.stsci.edu/wfc3dhb/chapter-7-wfc3-ir-sources-of-error/7-6-detector-nonlinearity-issues) explains accumulated-signal nonlinearity and the treatment of the zeroth read. [§7.7](https://hst-docs.stsci.edu/wfc3dhb/chapter-7-wfc3-ir-sources-of-error/7-7-count-rate-non-linearity) separately discusses reciprocity failure, citing WFC3 ISR 2019-01. These effects are not interchangeable: reconstructed calibrated IMA charge versus elapsed time within a ramp cannot by itself establish the cross-fluence count-rate response. A future experiment should stratify exposure-level residuals by read pattern, signal rate and saturation margin, while reporting shared read-noise covariance as a limitation of weighted fits. Independent constant-illumination observations across count rates would be required for an actual reciprocity calibration. No new measurements here.

Primary-source records screened 2026-12-17; AI-assisted literature annotation. Not an exhaustive review.
