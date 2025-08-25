# Ring Holonomy Lab — One-Page Protocol & Data (Box 1/3)

> **TL;DR:** We tune a high-Q optical ring’s radius \(R(t)\) and test three predictions:  
> 1) **Geometric scaling:** \(s=\frac{d\ln\lambda}{d\ln a}=1.000\pm0.005\) after dual-λ drift correction.  
> 2) **Shear memory:** small ellipticity gives a **cos 2φ** split with a small **cos 4φ** correction.  
> 3) **FM sidebands:** non-adiabatic drive produces sidebands with power \(P_n\propto J_n^2(\beta)\).  
> Blinded, preregistered, controls C1–C9, and dual-site replication. If it fails, we publish that too.

## Pass / Fail

| Test | What we vary | Observable | Pass (success) | Fail (falsification) |
|---|---|---|---|---|
| **E1 Geometric scaling** | Radius ramp \(a=R/R_{\rm em}\) | \(s=\tfrac{d\ln\lambda}{d\ln a}\) | \(s=1.000\pm0.005\) after dual-λ correction | \(|s-1|>0.01\) or no path-dependence |
| **E2 Shear (ellipticity)** | \(R(\theta)=R_0[1+\varepsilon\cos 2(\theta-\theta_0)]\) | \(\Delta\omega/\omega(\phi)\) | Fit \(\cos2\phi+\varepsilon\,\cos4\phi\), \(\chi^2/\text{dof}<1.5\), residuals \(\propto \varepsilon^2\) | Wrong angular law; no \(\varepsilon^2\) residuals |
| **E3 Non-adiabatic sidebands** | \(R(t)=R_0[1+\delta\cos\Omega t]\) | Sideband power \(P_n\) | \(P_1\sim J_1^2(\beta)\), \(R^2>0.95\), linear small-β | No sidebands; wrong scaling; persistence without drive |

### Copy-paste equations (render anywhere)
```latex
% Mode condition
m\,\lambda = 2\pi R\,n_{\rm eff}

% Geometric exponent
s = \frac{d\ln\lambda}{d\ln a} = 1 + \frac{d\ln n_{\rm eff}}{d\ln a}

% Ellipticity signature
\frac{\Delta\omega}{\omega} \approx c_2\,\varepsilon\cos\!\big(2\phi\big) + c_4\,\varepsilon^2\cos\!\big(4\phi\big)

% FM sidebands
P_n \propto J_n^2(\beta),\quad \beta=\delta\omega_0/\Omega
```md
# Ring Holonomy Lab — Controls, Methods, Figures (Box 2/3)

## Controls (Counterfeits we kill) — **C1–C9**
1. **C1 Dual-λ dispersion check** (1310/1550 nm): subtract \(d\ln n_{\rm eff}/d\ln a\).  
2. **C2 Reference cavity:** independent length drift monitor (<10⁻⁹).  
3. **C3 Actuator metrology:** capacitive calibration + bidirectional sweeps (hysteresis/creep).  
4. **C4 TE/TM separation:** polarization-resolved readout; Jones-matrix check.  
5. **C5 Anticrossing avoidance:** continuous mode tracking; preset exclusion rules.  
6. **C6 Environment decorrelation:** temperature/pressure/vibration sensors; residuals uncorrelated.  
7. **C7 Blinded shams:** sham/active sequences indistinguishable to analysts until unblinding.  
8. **C8 Synthetic challenge:** inject synthetic datasets to validate the analysis pipeline.  
9. **C9 Drive linearity audit:** verify piezo & RF-chain linearity; no “slope-1 by actuator nonlinearity”.

## Methods (at a glance)
- **Platform:** SiN or LiNbO₃ ring, \(Q>10^6\), \(R_0\sim100{-}500\,\mu\)m, telecom band (1310/1550 nm).  
- **Tuning:** piezo (±0.5% radius), heaters (adiabatic), RF modulation (non-adiabatic).  
- **Stability:** mK thermal control, vacuum chamber, polarization control.  
- **Sampling:** E1 — 20 log-spaced \(a\) points × 10 reps; E2 — 72 angles (5°); E3 — 15 β values.  
- **Analysis:** OLS (HC3 errors) on \(\ln\lambda\) vs \(\ln a\); nonlinear fits for \(\cos2+\cos4\); FFT for sidebands; blinded until lock.  
- **Replication:** claim requires **dual-site** agreement within 3σ (ideally different platforms).

### Schematic caption slots (add your figures later)
- _Fig. S1_ Ring + bus-waveguide, piezo/heater blocks, dual-λ readout (E1).  
- _Fig. S2_ Ellipticity tooling, angle reference, TE/TM splitter (E2).  
- _Fig. S3_ RF drive chain, FM spectrum, definition of \(\beta\) (E3).

## Figures (PNG for phones, SVG for print)
- **E1 Holonomy slope:**  
  ![E1 holonomy slope](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_a_holonomy_slope.png?raw=1)  
  [[SVG]](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_a_holonomy_slope.svg)
- **E2 Ellipticity (cos 2 + cos 4):**  
  ![E2 ellipticity](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_b_ellipticity.png?raw=1)  
  [[SVG]](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_b_ellipticity.svg)
- **E3 FM sidebands:**  
  ![E3 FM sidebands](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_c_fm_sidebands.png?raw=1)  
  [[SVG]](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_c_fm_sidebands.svg) · _Time–frequency:_ [[PNG]](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_c_time_frequency.png?raw=1) [[SVG]](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/figures/part_c_time_frequency.svg)
# Ring Holonomy Lab — Data, Prereg, BOM, Footer (Box 3/3)

## Data (CSV)
- **Holonomy raw:**  
  [`part_a_data.csv`](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/data/part_a_data.csv)
- **Holonomy slopes:**  
  [`part_a_slopes.csv`](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/data/part_a_slopes.csv)
- **Ellipticity samples:**  
  [`part_b_data.csv`](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/data/part_b_data.csv)
- **Ellipticity fit params (c₂, c₄):**  
  [`part_b_fit_params.csv`](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/data/part_b_fit_params.csv)
- **FM sidebands:**  
  [`part_c_data.csv`](https://github.com/justindbilyeu/Resonance_Geometry/blob/main/experiments/ring_holonomy_lab/simulation/data/part_c_data.csv)

> **Analysis script (suggested path):**  
> `experiments/ring_holonomy_lab/simulation/ring_holonomy_lab_sim.py`

## Red-Team, Prereg, Replication
- **Red-team template:** `.github/ISSUE_TEMPLATE/red_team.md` (propose a counterfeit, map to C1–C9).  
- **Replication template:** `.github/ISSUE_TEMPLATE/replication.md` (results + controls + data links).  
- **Prereg (OSF):** primary endpoint \(s\), blind/unblind rules, pass/fail thresholds, multi-site replication commitment.  
- **Publication commitment:** results posted **regardless of outcome**.

## BOM (first pass, vendor-ready)
- **SiN/LiNbO₃ ring:** \(Q>10^6\), FSR 5–25 GHz, low scattering (Ligentec / NanoLN).  
- **Piezo (radius):** PI P-753 class (±500 nm stroke, <1 µs, <0.1% hysteresis).  
- **Thermal stage:** ±1 mK stability (Montana Instruments).  
- **Vacuum:** 10⁻⁶ Torr, low vibration (KJ Lesker).  
- **Lasers:** dual-λ 1310/1550 nm, <100 kHz linewidth, mode-hop free (Santec TSL-710).  
- **Spectrometer/homodyne:** <1 pm resolution (Ibsen I-MON 512).  
- **RF source:** 1 Hz–1 GHz, low phase noise (Keysight N5181B).  
- **Polarization optics:** TE/TM splitters, polarization controllers.

## Phone-friendly tips
- Keep figures in **PNG** for mobile; link **SVG** for print.  
- Put equations in **code blocks** (renders everywhere).  
- Use short headers & bullets; avoid deep nesting.

---

**Ring Holonomy Lab — v1.2** (filename/workflow unchanged; changes noted in git history).  
We’re not arguing metaphysics here. We’re measuring. None of us knows what the fuck we’re doing until the data speaks—so let’s get the data.