# Resonance Geometry — Ring Holonomy Lab (Landing Page)

**TL;DR**  
We test whether **geometric holonomy** leaves a **path-dependent memory** in a tunable optical ring. Three core readouts:
1) geometric scaling \(s=\tfrac{d\ln\lambda}{d\ln a}\stackrel{?}{=}1\);  
2) ellipticity (shear) splitting with \(\cos 2\) signature;  
3) FM sidebands with Bessel envelopes.  
Controls C1–C6 rule out drifts, dispersion, hysteresis, and mode mix-ups. Either geometry wins at the stated precision—or it doesn’t.

> *None of us know what the fuck we’re doing—so we measure.*

---

## Quick Start (Figures & Data)

- **A. Holonomy slope:**  
  ![Part A — Holonomy slope](../../figures/part_a_holonomy_slope.png)  
  Data: `data/part_a_data.csv`, slopes: `data/part_a_slopes.csv`

- **B. Ellipticity (shear) map:**  
  ![Part B — Ellipticity effects](../../figures/part_b_ellipticity.png)  
  Fit params: `data/part_b_fit_params.csv`, raw: `data/part_b_data.csv`

- **C. FM sidebands:**  
  ![Part C — FM sidebands](../../figures/part_c_fm_sidebands.png)  
  Time–freq:  
  ![Part C — Time–frequency](../../figures/part_c_time_frequency.png)  
  Raw: `data/part_c_data.csv`

---

## Pass / Fail (at a glance)

| Test                   | Pass Threshold                  | Fail Condition              | Readout                     |
|---|---:|---:|---|
| **Primary scaling**    | \(s=1.000\pm0.005\)             | \(|s-1|>0.005\)             | OLS slope on \(\ln\lambda\) vs \(\ln a\) |
| **Anisotropy form**    | \(\chi^2/\text{dof}<1.5\)        | Systematic angular residual | Fit to \(\cos2\) + small \(\cos4\)      |
| **Sideband linearity** | \(R^2>0.95\) vs \(J_1^2(\beta)\) | Poor correlation            | FFT spectral analysis                 |
| **Controls stable**    | All \(|r|<0.1\)                  | Any \(|r|>0.1\)             | Residuals vs C1–C6 controls          |
| **Replication**        | Labs agree within \(3\sigma\)    | \(>3\sigma\) disagreement   | Independent apparatus                 |

---

## Core Claim (Minimal Math)

$$
m\,\lambda = 2\pi R\,n_{\rm eff}, \qquad
a \equiv \frac{R}{R_{\rm em}}, \qquad
s \equiv \frac{d\ln\lambda}{d\ln a} = 1 + \frac{d\ln n_{\rm eff}}{d\ln a}.
$$

- **Prediction:** in the **geometric limit** \(d\ln n_{\rm eff}/d\ln a \to 0\), we must see \(s=1\).
- **Deviations** diagnose dispersion, thermo-optic drift, or analysis artifacts (handled by C1–C6).

---

## Formalization Map (3 Levels)

**Level 1 — Observables**  
• Ring holonomy (phase around closed path) • Ellipticity shear (anisotropic splitting) • FM sidebands (Bessel envelope)

**Level 2 — Geometry**  
• Connection 1-forms (gauge transport of phase) • Discrete curvature (Gauge–Kuramoto on a network) • Spectral geometry (eigenvalues ↔ invariants)

**Level 3 — Topology**  
• Holonomy group elements (curvature integrals) • Chern-class language (when appropriate) • Discrete differential geometry on a measurement lattice

> Principle: **measurement first**. We infer geometry from stable data regularities (holonomies, spectra), not vice versa.

---

## Experiments (Physics-Core First)

**E1 — Geometric Scaling**  
Goal: measure \(s=\tfrac{d\ln\lambda}{d\ln a}\).  
Prediction: \(s=1.000\pm0.005\) after corrections.  
Data: log–log slope of \(\ln(\lambda/\lambda_{\rm em})\) vs \(\ln a\).

**E2 — Ellipticity (Shear) Map**  
Weak ellipse \(R(\theta)=R_0[1+\varepsilon\cos2(\theta-\theta_0)]\), \(\varepsilon\ll1\).  
Expected splitting:
$$
\frac{\Delta\omega_m}{\omega_m} \approx
c_2\,\varepsilon\cos\!\big(2(\phi_m-\theta_0)\big)
+ c_4\,\varepsilon^2\cos\!\big(4(\phi_m-\theta_0)\big).
$$

**E3 — Holonomy Path Test**  
Polygonal loops \((N=4\to64)\) approach circle.  
Predictions: CW/CCW equality; \(O(N^{-2})\) convergence; robustness to small path perturbations.

**E4 — Biological Structure (Exploratory)**  
Optical/phase metrics on tissue (speculative; siloed from physics-core interpretation).

---

## Controls & Counterfeits (C1–C6)

- **C1 Dual-λ**: separate geometry from dispersion using two colors (e.g., 1310/1550 nm).  
- **C2 Reference cavity**: independent length standard (<\(10^{-9}\) drift).  
- **C3 Actuator metrology**: capacitive calibration; bidirectional sweeps.  
- **C4 TE/TM separation**: polarization-resolved runs; Jones-matrix check.  
- **C5 Anticrossing avoidance**: live mode tracking; exclude discontinuities.  
- **C6 Environment isolation**: correlate residuals with T/P/vibration; require \(|r|<0.1\).

**Known counterfeits:** thermo-optic drift, actuator hysteresis, local dispersion kinks, polarization mixing, fiber strain, detector/analysis biases. Each is mapped to (and suppressed by) a specific control above.

---

## Methods (Short)

- **Hardware**: high-Q SiN or LiNbO\(_3\) ring; piezo + thermal tuning; vacuum; sub-pm wavelength tracking at ~1310/1550 nm; TE/TM control; independent reference cavity.  
- **Sequence**: baseline → radius sweep \(0.95<a<1.05\) → log-slope → ellipticity sweep \(\theta_0\) → FM drive \(R(t)=R_0[1+\delta\cos\Omega t]\) → sidebands.  
- **Analysis**: OLS with robust SE; angular fits in \(\cos2\) & \(\cos4\); FFT for sidebands; Bonferroni correction.  
- **LaTeX insert**: see `AnnexA_and_Methods.tex` (no `\documentclass`).

<details><summary><b>Annex A — Full Minimal Model (tap to expand)</b></summary>

### Scaling Relations
$$
m \lambda = 2\pi R\, n_{\text{eff}}, \qquad
a = \frac{R}{R_{\text{em}}}, \qquad
s = \frac{d \ln \lambda}{d \ln a} = 1 + \frac{d \ln n_{\text{eff}}}{d \ln a}.
$$

### Ellipticity Signature
$$
\frac{\Delta\omega_m}{\omega_m} \approx
c_2\,\varepsilon \cos\!\big(2(\phi_m-\theta_0)\big)
+ c_4\,\varepsilon^2 \cos\!\big(4(\phi_m-\theta_0)\big).
$$

### Sideband Structure
For \(R(t)=R_0[1+\delta\cos\Omega t]\),
$$
E(t)=E_0 e^{i\omega_0 t+i\beta\sin\Omega t},\quad \beta=\frac{\delta\omega_0}{\Omega},\quad
P_n \propto J_n^2(\beta),\ J_1(\beta)\approx \beta/2\ (\beta\ll1).
$$
</details>

---

## Preregistration (Keys)

- **Primary endpoint:** slope \(s\) on \(\ln(\lambda/\lambda_{\rm em})\) vs \(\ln a\) (95% CI).  
- **Success:** \(s=1.000\pm0.005\) after systematic corrections.  
- **Secondary:** anisotropy \(c_2,c_4\) (good fit), sideband linearity vs \(J_1^2(\beta)\), control residuals \(|r|<0.1\).  
- **Design:** 20 radius points × 10 reps; 72 angles; 15 β values; OLS + robust SE; FFT; nonlinear fits.  
- **Exclusions:** env excursions, power drift >10%, anticrossings, instrument limits.  
- **Commitment:** publish regardless of outcome; document deviations.

---

## Red-Team (How this could fool us)

1) **Thermal masquerade** → C2+C6; active stabilization; coefficient check  
2) **Piezo hysteresis** → C3; bidirectional sweeps; linearity fits  
3) **Mode competition** → C5; continuous tracking; exclusion rule  
4) **Env. correlation** → C6; randomized schedule; isolation  
5) **Polarization mixing** → C4; polarization-resolved runs  
6) **Dispersion camouflage** → C1; Sellmeier verification  
7) **Detector nonlinearity** → absolute cal; cross-detectors  
8) **Fiber strain coupling** → stress-relief; photoelastic checks  
9) **Software bias** → prereg; blinded analysis; independent re-analysis  
10) **Error conspiracy** → full control audit; Monte-Carlo; external replication

---

## Repo Map (pointers)

- Figures: `figures/part_a_holonomy_slope.(png|svg)`, `part_b_ellipticity.(png|svg)`, `part_c_fm_sidebands.(png|svg)`, `part_c_time_frequency.(png|svg)`  
- Data: `data/part_a_data.csv`, `data/part_a_slopes.csv`, `data/part_b_data.csv`, `data/part_b_fit_params.csv`, `data/part_c_data.csv`  
- LaTeX insert: `AnnexA_and_Methods.tex` (drop-in; no `\documentclass`)  
- Sim code: `sim/` (ring holonomy, ellipticity, FM sidebands)

---

## How to Contribute

- **Physics-core:** replicate E1–E3; file an issue with your CI/controls; attach raw CSVs.  
- **Red-team:** propose a new counterfeit + test; add to C1–C6 or extend as C7+.  
- **Bio-hyp:** keep E4 siloed; no cross-claims without pre-registered links.

---

<sub>**Changelog (v1.2, 2025-08-24):** Added Formalization Map, Scope, Annex A (corrected ellipticity to \(\cos 2\) / \(\cos 4\)), Controls & Counterfeits, Experiments, Preregistration, and Red-Team; aligned with simulation outputs (Parts A–C). Filenames and build workflow unchanged.</sub>