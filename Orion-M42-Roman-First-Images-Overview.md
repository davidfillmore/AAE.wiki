# Orion Nebula (`M42` / Roman `PID 1083`): Faint Optical Dropouts, a Null Result

> **Dataset:** Nancy Grace Roman Space Telescope, Wide Field Instrument, commissioning Program 1083 (PI: C. Hedges, observed 8 Oct 2026, `RomanCAL 1.2.0`). Six skycells around the Trapezium (`13.4′ × 9.0′`) in `F062, F106, F146, F158, F213`, and eight off-cloud control skycells.  
> **Full report, code, and tables:** [`roman/orion_m42`](https://github.com/davidfillmore/AAE/tree/main/roman/orion_m42) · [RESULTS.md](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/RESULTS.md)

> **Correction (December 15, 2026).** The first version of this page announced 107 new substellar candidates. They are withdrawn. Tests with a control field and with JWST and HST photometry show that most of these sources are background stars and galaxies.

---

## The Question

Roman's first Orion images show many faint red points. Some are bright in the infrared (`F158`, `F213`) and invisible in the optical (`F062`). We call these **dropouts**, and our search finds 142 of them.

A young, free-floating planetary-mass object would look exactly like this. So would an ordinary star far behind the Orion cloud, because the cloud's dust removes blue light and lets infrared light through. Which are they?

## Test 1: How Many Background Sources Should There Be?

Away from the cloud, the same Roman program shows the normal sky: background stars and galaxies without the cluster. We took every source from eight such skycells, dimmed and reddened it by the dust behind the cluster, placed it in the cluster images, and ran the search again.

- **Expected from background alone:** 38 ± 6 dropouts.
- **Observed:** 44, in the 28% of the field where the photometry can be trusted.

Background sources are therefore the majority (96% probability). About 9 of the 44 are something else, and at most 21 (95% confidence). These few lie among the brighter dropouts and near the Trapezium, and several were known before.

[![Observed faint sources and the background predicted from the control field](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig18_background_model.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig18_background_model.svg)

*Blue: observed. Orange: background predicted from the control field. (a) All point sources; the cluster appears as an excess at `F213` < 21. (b, c) The dropouts by magnitude and color. (d) The dropouts by skycell; open symbols use published dust maps, filled symbols the dust measured from the colors of the sources.*

## Test 2: Do They Contain Water?

Objects cooler than about 2,850 K have water vapor in their atmospheres, which absorbs light near 1.4 and 1.9 µm. Dust cannot imitate this. Archival JWST and HST images cover 64 of the 142 dropouts in suitable filters.

- **13 of 64 show water absorption.** Corrected for measurement errors, the JWST data imply that 11% (5–23%) of the measured dropouts are cool objects.
- **None of the 13 is a secure new object.** Six were already listed from JWST images (Luhman 2024) and five from HST images (Robberto et al. 2020). The other two, #2947 and #1719, are 1.3σ and 0.9σ above the limit, which chance alone can explain. In a second water band, #2947 shows a weak signal as well. The chance that it is a cool object is 10 to 50%. Only a spectrum can decide.

[![Water absorption in JWST and HST photometry](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig19_water_band_tests.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig19_water_band_tests.svg)

*Sources in the shaded region show water absorption. Known cool objects (magenta) lie there; most dropouts (blue) do not.*

## What We Learned

- **About Orion:** a source toward the cluster that is red, compact, and invisible in the optical is most likely a background star or galaxy, and the fainter it is, the more likely. The dust behind the cluster is up to 1.7 times thicker than published maps show.
- **About the data:** parts of the public mosaics combine misaligned images. [Data Quality](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) explains how to recognize this.
- **About the method:** Roman's broad-band colors alone cannot tell a young brown dwarf from a reddened star. Simulated background sources receive the same spectral classes as the observed ones. A search like this needs a control field, a check of the image alignment, and spectra or water-band photometry.

## Other Results

- **Known brown dwarfs.** For 11 objects with JWST spectra and verified photometry, `F158 − F213` is 0.21 ± 0.06 mag redder than the relation of [Honaker et al. (2026)](https://arxiv.org/abs/2612.08216) for young dwarfs, while `F106 − F158` agrees (0.01 ± 0.11 mag). Part of the offset may be photometric.
- **Dust law.** The reddening of the stars does not decide between normal dust ($`R_V = 3.1`$) and the flatter law often adopted for Orion ($`R_V = 5.5`$).
- **Wide pairs.** The 142 dropouts contain no pair. The search recovers only 24% of injected companions, so this is a weak limit.

## Withdrawn Results

| Claim of the first version | Why it was withdrawn |
|---|---|
| 107 new substellar candidates, 54 of them "Tier 1 Gold" | Most dropouts are background sources. |
| Spectral types, classes, and masses of the dropouts | Background sources receive the same values. |
| Disks disappear toward the Trapezium (33.6% → 9.1%) | Light lost in misaligned `F158` images looks like a disk. With verified photometry the fractions are 8% and 7%. |
| $`R_V = 5.39`$, 6σ from normal dust | The method measured the intrinsic colors of stars, not the reddening. |
| #262 and #1183 as a pair 369 AU apart | Neither has verified photometry, and #262 has the HST color of a field star. |
| Water absorption measured in `F146` ("Tier A") | All 18 sources lie where the `F146` images are misaligned. |

The low p-values of the first version did not protect these claims. The statistics were correct, but the photometry behind them was not.

## Proplyds near the Trapezium

The first analysis also collected cutouts of compact objects near $`\theta^1`$ Ori C. They include the known proplyds 180-331 (#1399, first row) and 112-152 (#230, last row), disks that the ultraviolet light of $`\theta^1`$ Ori C evaporates. The reanalysis did not test the other entries.

[![Compact objects and proplyds near the Trapezium](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig05_proplyd_cutout_gallery.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/orion_m42/outputs/figures/fig05_proplyd_cutout_gallery.svg)

---

**More:** [Data Quality](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) · [Dropout Catalog](Orion-M42-Dropout-Catalog) · [Manuscript and Reviews](Orion-M42-Manuscript-and-Valency-Review)
