# Carina / NGC 3324 (`PID 1059`) — `RomanCAL 1.2.0` Commissioning QA & `Background2D` Dark-Pillar Audit

Comparing **Carina `PID 1059`** (observed 23 Oct 2026, reference file `roman_wfi_photom_0098.asdf`) directly against our earlier **Orion `PID 1083`** audit (observed 8 Oct 2026, `roman_wfi_photom_0097.asdf`) reveals both **smaller zero-point offsets in the infrared** and a **critical H II-region PDR pipeline pitfall** that every `RomanCAL 1.2.0` L4 catalog user must guard against.

---

## 1. Astrometry, PSF Sharpness & `photom_0098` Zero Points

| Metric | Orion `PID 1083` (Oct 8, `photom_0097`) | Carina `PID 1059` (Oct 23, `photom_0098`) |
|---|---|---|
| Raw L4 Astrometry vs. Gaia DR3 | `0.05″–0.35″` piecewise per-SCA jumps; parts of the mosaics combine images [misaligned by up to `1.7″`](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) | **`12–28 mas`** across all 4 tiles & 8 bands (zero SCA jumps!) |
| Post-Shift Residual vs. Gaia DR3 | `31.4 mas` (local RBF warp required) | **`7.9–18.6 mas`** (`<0.35 px`) via a single scalar tile shift |
| Direct L3 PSF Core FWHM | `0.20″–0.24″` (bright-core `NaN` holes) | **`0.193″` (`F062`) → `0.239″` (`F213`)** (`0` medium-star `NaN` holes) |
| Median 5σ Point-Source Depth | `24.6–25.7 AB` | **`25.31–26.60 AB`** (`~4.5 mag` deeper than VLT/HAWK-I) |
| Faint AB Zero-Point Offset vs. Ref | `+0.26` to `+0.42 mag` (revised December 15) | **`+0.12` to `+0.26 mag`** (`F158−F213` flat to **`-0.008 mag`**!) |

Benchmarked against `7,135` Preibisch et al. (2014) VLT/HAWK-I stars and `916` color-controlled Gaia DR3 stars (binned on Roman magnitude to avoid Eddington bias on shallower ground catalogs), all four anchor bands (`F062, F129, F158, F213`) exhibit a mild `+0.10–+0.15 mag` bump across `16.5–19.0 AB` tracing `RomanCAL`'s inverse-variance weight / PSF core transition, before settling onto a clean, flat faint plateau (`19–21.5 AB`):

- `F062 − Gaia G_AB` (`19–21.5`, $`N = 916`$): **`+0.255 ± 0.114 mag`**
- `F129 − HAWK-I` (`19–21.5`, $`N = 4,539`$): **`+0.205 ± 0.235 mag`**
- `F158 − HAWK-I` (`19–21.5`, $`N = 4,026`$): **`+0.128 ± 0.222 mag`**
- `F213 − HAWK-I` (`19–21.5`, $`N = 3,807`$): **`+0.125 ± 0.224 mag`**
- Differential NIR color zero points (`N = 3,726`): `d(F129 − F158) = +0.058 mag`, **`d(F158 − F213) = -0.008 mag`**.

[![8-Band Completeness, photom_0098 ZP Audit & PSF Sharpness](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig02_carina_photometry_and_zp_audit.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig02_carina_photometry_and_zp_audit.svg)

*The grey band labeled "Orion PID 1083" shows our first estimate for Orion (`0.45–0.67 mag`), since revised to `0.26–0.42 mag`.*

---

## 2. Critical `RomanCAL 1.2.0` PDR Pipeline Discovery: `Background2D` Dark-Pillar `F184` Over-Subtraction

During our Phase 3 YSO census, naive L4 catalog selection in the `F158 − F184 vs. F184 − F213` plane flagged **200 apparent "Tier-2 embedded Class I protostars"** concentrated almost exclusively inside the opaque `A_V = 18–28 mag` North Rim silhouette dust pillar (`L4` median `ex_H18K = +0.482 mag`).

Direct pixel-level inspection on the L3 coadds uncovered the exact instrumental cause:
1. **`F184` (`1.68–2.00 µm`) contains Hydrogen Paschen-alpha (`Paα 1.875 µm`)**, producing blazing nebular emission right along the Gum 31 ionization front (`2.1–3.0 MJy/sr`) that drops abruptly to near-zero inside the adjacent opaque dust pillar.
2. `RomanCAL 1.2.0`'s coarse 2D mesh (`Background2D`) overshoots across the razor-sharp bright-PDR / dark-pillar cliff, **over-subtracting background `F184` flux inside the dark pillar** and depressing faint L4 `F184` catalog magnitudes (`22–24 AB`) by **`0.3–0.8 mag`**.
3. Depressing `F184` simultaneously decreases `F158 − F184` and inflates `F184 − F213`, pushing ordinary `A_V = 20–30 mag` background red giants squarely into the embedded Class I region.

### The Fix: Direct Local-Annulus L3 Photometry (`r_ap = 3.5 px`, `r_bg = 8–12 px`)

Re-measuring all `14,781` broad pre-candidates + `1,500` control stars directly on the L3 coadds using a tight `0.44″–0.66″` local sky annulus (calibrated via empirical `r = 3.5 px` aperture corrections):
- **Collapsed the 200 naive L4 dark-pillar Tier-2 detections from `ex_H18K = +0.482` straight to `-0.003 mag`**, eliminating **`92.5%` (`185 / 200`)** false positives (shown as gray `×` marks snapping cleanly back onto the disk-free locus in Panel B below!).
- **Tightened `Q_H18K` photometric scatter by nearly `2×`** (`0.098 → 0.052 mag` MAD) and `Q_JHK` scatter from `0.094 → 0.076 mag`.
- **Recommendation for Roman H II-Region Science:** Always verify faint `F184` (and `F062` Hα) L4 catalog colors inside high-contrast PDR dust pillars using tight local-annulus L3 photometry before claiming embedded Class I protostars!

[![Local-Annulus L3-Verified YSO Color-Color Planes Showing Background2D False-Positive Collapse](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig04_carina_8band_yso_ccds.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig04_carina_8band_yso_ccds.svg)
