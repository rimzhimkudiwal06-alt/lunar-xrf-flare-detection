# Chandrayaan-2 CLASS Lunar XRF Flare Detection (Week 1)

Energy calibration, spectral quality control, and statistical line detection for Mg-Kα (1.254 keV), Al-Kα (1.487 keV), and Si-Kα (1.740 keV) lunar X-ray fluorescence spectra from Chandrayaan-2 CLASS.

## Files
- `Week1_Notebook.ipynb`: End-to-end calibration (1024-ch vs 2048-ch gain fix), telemetry dropout filtering, orbit shift repair (`np.roll`), linear sideband continuum subtraction, and state classification (`night`, `quiet_day`, `weak_flare`, `strong_flare`).
- `week1_flare_catalog.csv`: 250-spectrum classification catalog with data quality flags, significance scores (`mg_score`, `al_score`, `si_score`), and detected line counts.
