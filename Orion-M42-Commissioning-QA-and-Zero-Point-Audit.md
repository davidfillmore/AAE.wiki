# Orion Nebula (`M42` / `PID 1083`) — `RomanCAL 1.2.0` Commissioning QA & Zero-Point Audit

> **Pipeline:** `RomanCAL 1.2.0` (`MosaicModel` L3 + `MosaicSourceCatalogModel` L4; `roman_wfi_photom_0097.asdf`), drizzled to `0.0550″/px` (`5000 × 5000 float32` per skycell).  
> **Scripts:** [`00_fetch_gaia_and_calib.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/00_fetch_gaia_and_calib.py) → [`01c_recenter_and_rephot.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/01c_recenter_and_rephot.py) & [`06_honaker26_spectral_typing.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/06_honaker26_spectral_typing.py)

Five real commissioning characteristics of the December 7, 2026 `PID 1083` release were diagnosed and quantified before science extraction:

---

## 1. Piecewise Inter-Band WCS Offsets (`0.05″–0.35″`) → Gaia DR3 Local K-NN Warp
While `F062` is locked to Gaia DR3 to `11.0–16.5 mas`, `F106/F146/F158/F213` exhibit coherent per-SCA astrometric shifts (up to `5.3 px` in southern `F146`), causing naive `0.15″` L4 catalog cross-matching to drop `>90%` of stars.
- **Fix (`01_astrometry_and_catalog.py` & `01c_recenter_and_rephot.py`):** Select clean non-halo registration peaks (`peak_SNR ≥ 8`, `sharp ≥ 2.2`, `|round| < 0.45`, up to `1,200`/band), match `1:1` within `±3.2 px` of the `0.6 px` 2D offset-histogram mode, fit a 4-iteration `2.8·MAD` affine baseline, and chain local `K`-NN median warps (`Gaia → F062 → F106 → F158 → {F146, F213}`; `K = clip(floor(N_fit/10), 7, 15)` for `N_fit ≥ 30`, `1.5 px` outlier cut), followed by sub-pixel peak recentering (`min(r_base, max(2.0 px, 0.45 d_nn))`, `r_base = 5.0 px` / `8.5 px` in `F146`, peak `>4.5·MAD`, `5×5` centroid).
- **Verified Astrometric Accuracy:**
  - **`17.3–57.3 mas`** leave-one-out out-of-sample cross-validation MAD residuals across all 6 tiles × 5 bands (`17.3–24.2` in `F062`, `33.1–53.4` in `F106`, `38.3–56.4` in `F146`, `39.4–55.0` in `F158`, `32.1–57.3 mas` in `F213`; `N_fit = 33–232`/tile).
  - **`31.4 mas`** median separation across **`376` Gaia DR3 matches** (propagated to epoch `2026.7685`; `175` kinematic ONC members).
  - **`26.9–33.8 mas`** median separation against **JWST/NIRCam** Luhman (2024) (`74/79 = 93.7%` known ONC brown dwarfs and `170/242 = 70.2%` JWST candidates recovered), and **`27.0–30.7 mas`** median `F158–F213` centroid offsets across the 61 visually vetted faint dropouts (`36.6 mas` vs. JWST for the 6 JWST-matched Tier B dropouts). Full position/magnitude holdout and synthetic dropout injection tests are queued in the [Valency Review Tracker](Orion-M42-Manuscript-and-Valency-Review).

[![Footprint Coverage and Gaia DR3 Astrometry QA](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)

---

## 2. 6-Pair Azimuthal Diffraction-Spike Veto (`150×` Star-vs-Spike Separation)
Bright Trapezium OB stars cast intense 6-fold diffraction spikes across the inner `r < 0.15 pc` core that heavily contaminate raw L4 catalogs.
- **Fix (`01b_spike_and_artifact_veto.py`):** Requiring `≥ 8` finite core pixels (`r ≤ 2.2 px`) and `≥ 5` valid `30°` opposite-wedge pairs (`≥ 8` finite pixels each), the piecewise ridge metric sets `R_ridge = (max_k I_k − I_sky) / (I_core,90 − I_sky)` when `I_core,90 − I_sky > 0`, and **`R_ridge = 1.0` (automatic veto)** whenever `I_core,90 − I_sky ≤ 0` (preventing division by zero or sign reversal), while protecting Gaia DR3 stars (`RUWE < 2.0`, unsaturated `F158`). This separates genuine Gaia ONC stars (`median = 0.003`, 95th percentile `0.008`) from spider spikes (`median = 0.452` inside `r < 0.06 pc`) by **`150×`**, removing **`2,930` spike/filament false positives** (`6,227` raw detections → `3,261` spike-vetoed stars).
- **Narrow-Spike Caveat:** Because each `30°` opposite-wedge pair uses a pixel median, narrow spikes or linear filaments occupying `<50%` of a wedge can evade this veto—as evidenced by the `2/60` (`3.3%`) narrow-filament/grazing-spike contaminants (`#2961`, `#3407`) caught visually. Synthetic narrow-spike injection completeness tests are tracked in [Valency Review Tracker](Orion-M42-Manuscript-and-Valency-Review).

---

## 3. Radial Photometric Depth & `outlier_detection` Bright-Core Clipping
- **Radial Depth Gradient:** 3σ point-source sensitivity rises from **`20.6–21.1 AB`** in the blazing Trapezium core (`52 MJy/sr`) to **`24.7–25.7 AB`** in the quiet western outskirts (`083m06x41y56`).
- **Exact L3→L4 Flux Scale:** L3 pixels are `MJy/sr` (`1 MJy/sr·px = 71.080 nJy` at `0.0550″/px`), agreeing with official STScI L4 `psf_flux` to `0.01–0.08 mag` using diffraction-scaled encircled energy `EE(r = 0.165″)`: **`F062: 0.789`, `F106: 0.753`, `F146: 0.696`, `F158: 0.652`, `F213: 0.525`**.
- **Bright-Core Clipping:** Because `PID 1083` dithers carried small per-exposure WCS shifts (`0.05″–0.20″`), `RomanCAL 1.2.0`'s `outlier_detection` step (`scale: 1.2 0.7`, `snr: 5.0 4.0`) clipped peak pixels on bright stars — creating explicit `NaN` core holes (`173` in `F158`, `201` in `F213`) and core weight depression (`w_core / w_ann → 0.0–0.4`) on stars brighter than `F213 ≈ 18.5`. Core-hole stars were flagged and excluded from color analyses.

[![Photometric Depth, Core-Hole QA, and Spike Veto](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)

---

## 4. Commissioning `PID 1083` AB Zero-Point Audit vs. HAWK-I, VISTA & JWST
Cross-checking our aperture photometry, official STScI L4 `psf_flux`, and direct `r = 12–16 px` (`0.66″–0.88″`) L3 pixel sums against AB-converted reference magnitudes using log-$`\lambda`$ relations (`F158_pred = 0.8424 H + 0.1576 J`, `F213_pred = 0.9579 Ks + 0.0421 H`, and linear blueward extrapolation `F106_pred = J − 0.618 (H − J)`) reveals a systematic apparent offset in `PID 1083` (`roman_wfi_photom_0097.asdf`):

| Reference Survey | Sample | `ΔZP(F106)` | `ΔZP(F158)` | `ΔZP(F213)` | `Δ(F106 − F158)` | `Δ(F158 − F213)` |
|---|---|---:|---:|---:|---:|---:|
| **VLT/HAWK-I** (Drass+2016) | All (`N = 200`) | `+0.580` | `+0.674` | `+0.447` | `-0.137` | `+0.108` |
| **VLT/HAWK-I** (Faint Unclipped `18.5–20.5`) | Faint (`N = 81`) | `+0.543` | `+0.644` | `+0.428` | `-0.136` | `+0.061` |
| **VISION VISTA** (Meingast+2016) | All (`N = 132`) | `+0.616` | `+0.795` | `+0.459` | `-0.165` | `+0.228` |
| **JWST/NIRCam** (Luhman 2024 T2, `<100 mas`) | Faint (`N = 131`) | — | `+0.683 ± 0.234` (`F158−F162M_AB`) | — | — | — |
| **JWST/NIRCam** (Clean `w_core/w_ann > 0.7`, `19.5–21.0`) | Clean (`N = 23`) | — | `+0.626 ± 0.094` (`F158−F162M_AB`) | — | — | — |

**Practical Impact & Passband-Term Caveat:**
- Differential NIR colors largely cancel the `+0.45–0.67 mag` overall offset, leaving **`Δ(F158 − F213) ≈ +0.108 mag`** (`+0.061 mag` at faint unclipped mags) and **`Δ(F106 − F158) ≈ −0.137 mag`** vs. VLT/HAWK-I. Because simple log-$`\lambda`$ relations (especially blueward `F106` extrapolation) do not isolate spectral-type or extinction-dependent passband color terms, these empirical shifts serve as approximate commissioning anchors pending spectrophotometric passband synthesis ([Valency Review Tracker](Orion-M42-Manuscript-and-Valency-Review)).
- In our [107-Entry Substellar Catalog](Orion-M42-Substellar-Candidate-Catalog), we report **both** native `RomanCAL 1.2.0` `F213` AB magnitudes and HAWK-I zero-point-anchored `F213_zp = F213 − 0.45` mag.

## 5. `F146` $`Q_{\rm H_2O}`$ Commissioning Caveat
Visual vetting of Tier A (`Q_H2O`) cutouts showed that commissioning `F146` L3 dither-smearing along the southern overlap strip (`~0.31 mag` scatter) exceeds the subtle `~0.04–0.15 mag` 1.4 µm water-absorption dip across the ultra-wide `F146` (`0.93–2.00 µm`) passband. Consequently, our primary substellar selection uses clean `F062`-dropout + `F106/F158/F213` colors calibrated directly against Honaker et al. (2026), with single-exposure L2 `F146` PSF fitting or `G150` grism spectroscopy recommended for direct steam-band confirmation.
