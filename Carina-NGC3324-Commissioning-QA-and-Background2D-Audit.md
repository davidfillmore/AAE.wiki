# Carina / NGC 3324 (`PID 1059`) — `RomanCAL 1.2.0` Commissioning QA & `Background2D` Dark-Pillar Audit

Comparing **Carina `PID 1059`** (observed 23 Oct 2026, reference file `roman_wfi_photom_0098.asdf`) directly against our earlier **Orion `PID 1083`** audit (observed 8 Oct 2026, `roman_wfi_photom_0097.asdf`) reveals both **smaller zero-point offsets in the infrared** and **two pitfalls** for anyone who searches for young stars next to bright nebulosity (Sections 3 and 4).

---

## 1. Astrometry, PSF Sharpness & `photom_0098` Zero Points

| Metric | Orion `PID 1083` (Oct 8, `photom_0097`) | Carina `PID 1059` (Oct 23, `photom_0098`) |
|---|---|---|
| Raw L4 Astrometry vs. Gaia DR3 | `0.05″–0.35″` piecewise per-SCA jumps; parts of the mosaics combine images [misaligned by up to `1.7″`](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) | **`12–28 mas`** across all 4 tiles & 8 bands (zero SCA jumps!) |
| Post-Shift Residual vs. Gaia DR3 | `31.4 mas` (local RBF warp required) | **`7.9–18.6 mas`** (`<0.35 px`) via a single scalar tile shift |
| Direct L3 PSF Core FWHM | `0.20″–0.24″` (bright-core `NaN` holes) | **`0.193″` (`F062`) → `0.239″` (`F213`)** (`0` medium-star `NaN` holes) |
| Median 5σ Point-Source Depth | `24.6–25.7 AB` | **`25.31–26.60 AB`** (`~4.5 mag` deeper than VISTA) |
| Faint AB Zero-Point Offset vs. Ref | `+0.26` to `+0.42 mag` (revised December 15) | **`+0.12` to `+0.26 mag`** (`F158−F213` flat to **`-0.008 mag`**!) |

Benchmarked against `7,135` Preibisch et al. (2014) VISTA stars and `916` color-controlled Gaia DR3 stars (binned on Roman magnitude to avoid Eddington bias on shallower ground catalogs), all four anchor bands (`F062, F129, F158, F213`) exhibit a mild `+0.10–+0.15 mag` bump across `16.5–19.0 AB` tracing `RomanCAL`'s inverse-variance weight / PSF core transition, before settling onto a clean, flat faint plateau (`19–21.5 AB`):

- `F062 − Gaia G_AB` (`19–21.5`, $`N = 916`$): **`+0.255 ± 0.114 mag`**
- `F129 − VISTA` (`19–21.5`, $`N = 4,539`$): **`+0.205 ± 0.235 mag`**
- `F158 − VISTA` (`19–21.5`, $`N = 4,026`$): **`+0.128 ± 0.222 mag`**
- `F213 − VISTA` (`19–21.5`, $`N = 3,807`$): **`+0.125 ± 0.224 mag`**
- Differential NIR color zero points (`N = 3,726`): `d(F129 − F158) = +0.058 mag`, **`d(F158 − F213) = -0.008 mag`**.

[![8-Band Completeness, photom_0098 ZP Audit & PSF Sharpness](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig02_carina_photometry_and_zp_audit.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@acc8c3e/roman/carina_ngc3324/outputs/figures/fig02_carina_photometry_and_zp_audit.svg)

*The grey band labeled "Orion PID 1083" shows our first estimate for Orion (`0.45–0.67 mag`), since revised to `0.26–0.42 mag`.*

---

## 2. The Mosaics Are Well Aligned

In Orion, some input images inside the mosaics are [misaligned by up to 1.7″](Orion-M42-Commissioning-QA-and-Zero-Point-Audit#1-misaligned-images-inside-the-mosaics). The same test finds nothing of this kind in NGC 3324 or in the control field. The Carina mosaics combine 2 to 6 images at every point tested. Between areas with different sets of images, stars shift by at most 0.05 pixels and their sharpness changes by at most 5% ([table](https://github.com/davidfillmore/AAE/blob/main/roman/carina_ngc3324/outputs/tables/phase6_mosaic_test.json)). The areas tested hold 85 to 93% of the sources.

## 3. A Bias of the Official Catalog Next to Bright Nebulosity

`F184` contains the Paschen-alpha line of hydrogen, which glows brightly along the edge of the cloud. The coarse background model (`Background2D`) of `RomanCAL 1.2.0` cannot follow the sharp step to the dark cloud next to it. It subtracts too much light there and makes faint `F184` magnitudes in the official catalog (22 to 24 AB) 0.3 to 0.8 mag too faint. Ordinary reddened stars then look like protostars: of 200 such sources in the dark pillars, 185 lost their excess when we measured them with a local background.

**Recommendation:** next to bright nebulosity, measure faint sources on the images with a background annulus close to the star (we use 8 to 12 pixels) instead of taking magnitudes from the official catalog.

## 4. "Reddening-Free" Colors Are Not Free of Reddening

Search methods for young stars combine three filters so that dust should cancel. This works only if the ratio of the two color changes is the same for any amount of dust. In broad filters it is not, because dust also shifts the effective wavelength of each filter.

In NGC 3324 the index of ordinary stars rises by 0.11, 0.19, and 0.24 mag at `F158 − F213` = 1.0, 1.4, and 1.8, while our limit was 0.28 mag. Together with a definition of "protostar" that depended on reddening, this created a [surge of protostars](Carina-NGC3324-Cosmic-Cliffs-Overview#how-dust-misled-us) behind the Cosmic Cliffs that JWST does not confirm.

[![Dust raises the index of ordinary stars, and JWST shows which sources have warm dust](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig08_carina_dust_effect.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@acc8c3e/roman/carina_ngc3324/outputs/figures/fig08_carina_dust_effect.svg)

**Recommendations:**
1. Measure the index of ordinary stars as a function of reddening and judge candidates against that trend.
2. Put a control field behind artificial dust and count how many "young stars" it produces.
3. Do not derive the age or class of a young star from a color that depends on dust.
4. Look for photometry at longer wavelengths. At 4.4 µm, JWST settled most cases that Roman could not: of the 27 "protostars" behind the edge that it measured, 11 have a clear excess, 10 have none, and 6 are unclear.
5. Look at the images. Next to bright nebulosity, the light in the aperture may not come from the star. A few bright stars also have far too much light in their central pixels in one filter.

---

**More:** [Overview](Carina-NGC3324-Cosmic-Cliffs-Overview) · [Candidate Catalog](Carina-NGC3324-Candidate-Catalog)
