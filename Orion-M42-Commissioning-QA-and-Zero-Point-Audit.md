# Orion Nebula (`M42` / `PID 1083`) — `RomanCAL 1.2.0` Commissioning QA & Zero-Point Audit

> **Pipeline:** `RomanCAL 1.2.0` (`MosaicModel` L3 + `MosaicSourceCatalogModel` L4; `roman_wfi_photom_0097.asdf`), drizzled to `0.0550″/px` (`5000 × 5000 float32` per skycell).  
> **Scripts:** [`00_fetch_gaia_and_calib.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/00_fetch_gaia_and_calib.py) → [`01c_recenter_and_rephot.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/01c_recenter_and_rephot.py) & [`06_honaker26_spectral_typing.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/06_honaker26_spectral_typing.py)

Five real commissioning characteristics of the December 7, 2026 `PID 1083` release were diagnosed and quantified before science extraction:

---

## 1. Piecewise Inter-Band WCS Offsets (`0.05″–0.35″`) → Gaia DR3 Local K-NN Warp
While `F062` is locked to Gaia DR3 to `< 12 mas`, `F106/F146/F158/F213` exhibit coherent per-SCA astrometric shifts (up to `5.3 px` in southern `F146`), causing naive `0.15″` L4 catalog cross-matching to drop `>90%` of stars.
- **Fix:** Chained local K-NN warping (`01_astrometry_and_catalog.py`) + sub-pixel peak snapping (`±8.5 px` in `F146`, `±5.0 px` in other bands; `01c_recenter_and_rephot.py`).
- **Verified Astrometric Accuracy:**
  - `16–57 mas` (`< 1 px`) internal band-to-band residuals.
  - **`31.4 mas`** median separation across **`376` Gaia DR3 matches** (propagated to epoch `2026.7685`; `175` kinematic ONC members).
  - **`26.9–33.8 mas`** median separation against **JWST/NIRCam** Luhman (2024) (`74/79 = 93.7%` known ONC brown dwarfs and `170/242 = 70.2%` JWST candidates recovered).

[![Footprint Coverage and Gaia DR3 Astrometry QA](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)

---

## 2. 6-Pair Azimuthal Diffraction-Spike Veto (`150×` Star-vs-Spike Separation)
Bright Trapezium OB stars cast intense 6-fold diffraction spikes across the inner `r < 0.15 pc` core that heavily contaminate raw L4 catalogs.
- **Fix (`01b_spike_and_artifact_veto.py`):** A 6-pair opposite-wedge azimuthal ridge metric separates genuine Gaia ONC stars (`median = 0.003`, 95th percentile `0.008`) from spider spikes (`median = 0.452` inside `r < 0.06 pc`) by **`150×`**, removing **`2,930` spike/filament false positives** (`6,227` raw detections → `3,261` clean stars).

---

## 3. Radial Photometric Depth & `outlier_detection` Bright-Core Clipping
- **Radial Depth Gradient:** 3σ point-source sensitivity rises from **`20.6–21.1 AB`** in the blazing Trapezium core (`52 MJy/sr`) to **`24.7–25.7 AB`** in the quiet western outskirts (`083m06x41y56`).
- **Exact L3→L4 Flux Scale:** L3 pixels are `MJy/sr` (`1 MJy/sr·px = 71.080 nJy` at `0.0550″/px`), agreeing with official STScI L4 `psf_flux` to `0.01–0.08 mag` using diffraction-scaled encircled energy `EE(r = 0.165″)`: **`F062: 0.789`, `F106: 0.753`, `F146: 0.696`, `F158: 0.652`, `F213: 0.525`**.
- **Bright-Core Clipping:** Because `PID 1083` dithers carried small per-exposure WCS shifts (`0.05″–0.20″`), `RomanCAL 1.2.0`'s `outlier_detection` step (`scale: 1.2 0.7`, `snr: 5.0 4.0`) clipped peak pixels on bright stars — creating explicit `NaN` core holes (`173` in `F158`, `201` in `F213`) and core weight depression (`w_core / w_ann → 0.0–0.4`) on stars brighter than `F213 ≈ 18.5`. Core-hole stars were flagged and excluded from color analyses.

[![Photometric Depth, Core-Hole QA, and Spike Veto](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)

---

## 4. Commissioning `PID 1083` AB Zero-Point Audit vs. HAWK-I, VISTA & JWST
Cross-checking our aperture photometry, official STScI L4 `psf_flux`, and direct `r = 12–16 px` (`0.66″–0.88″`) L3 pixel sums against log-$`\lambda`$-interpolated AB magnitudes from independent telescopes reveals a systematic commissioning offset in `PID 1083` (`roman_wfi_photom_0097.asdf`):

| Reference Survey | Sample | `ΔZP(F106)` | `ΔZP(F158)` | `ΔZP(F213)` | `Δ(F106 − F158)` | `Δ(F158 − F213)` |
|---|---|---:|---:|---:|---:|---:|
| **VLT/HAWK-I** (Drass+2016) | All (`N = 200`) | `+0.580` | `+0.674` | `+0.447` | `-0.137` | `+0.108` |
| **VLT/HAWK-I** (Faint Unclipped `18.5–20.5`) | Faint (`N = 81`) | `+0.543` | `+0.644` | `+0.428` | `-0.136` | `+0.061` |
| **VISION VISTA** (Meingast+2016) | All (`N = 132`) | `+0.616` | `+0.795` | `+0.459` | `-0.165` | `+0.228` |
| **JWST/NIRCam** (Luhman 2024 T2, `<100 mas`) | Faint (`N = 131`) | — | `+0.683 ± 0.234` (`F158−F162M_AB`) | — | — | — |
| **JWST/NIRCam** (Clean `w_core/w_ann > 0.7`, `19.5–21.0`) | Clean (`N = 23`) | — | `+0.626 ± 0.094` (`F158−F162M_AB`) | — | — | — |

**Practical Impact:**
- Differential NIR colors largely cancel the `+0.45–0.67 mag` overall offset, leaving only a modest **`Δ(F158 − F213) ≈ +0.11 mag`** (`+0.06 mag` at faint unclipped mags) vs. VLT/HAWK-I.
- In our [107-Candidate Substellar Catalog](Orion-M42-Substellar-Candidate-Catalog), we report **both** native `RomanCAL 1.2.0` `F213` AB magnitudes and HAWK-I zero-point-anchored `F213_zp = F213 − 0.45` mag.

## 5. `F146` $`Q_{\rm H_2O}`$ Commissioning Caveat
Visual vetting of Tier A (`Q_H2O`) cutouts showed that commissioning `F146` L3 dither-smearing along the southern overlap strip (`~0.31 mag` scatter) exceeds the subtle `~0.04–0.15 mag` 1.4 µm water-absorption dip across the ultra-wide `F146` (`0.93–2.00 µm`) passband. Consequently, our primary substellar selection uses clean `F062`-dropout + `F106/F158/F213` colors calibrated directly against Honaker et al. (2026), with single-exposure L2 `F146` PSF fitting or `G150` grism spectroscopy recommended for direct steam-band confirmation.
