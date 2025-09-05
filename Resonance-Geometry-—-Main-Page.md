# Resonance Geometry — Main Page

*Turning metaphors into measurements, and measurements into models.*

**Core idea (one line).**  
**Memory is holonomy** (path-dependent phase, $begin:math:text$\\Delta\\theta$end:math:text$), and **geometry writes energy** (fields/shape imprint dynamics as Berry curvature $begin:math:text$\\Omega$end:math:text$). We model and test this from microtubules (MT) → cortex (EEG) → analog spacetime (spin foams).

---

### What this page gives you
- **Premise & Axioms →** minimal mathematical statements we test.
- **Anchors (cosmo ↔ bio) →** redshift as holonomy; ring-resonator lab analog.
- **Models →** RG Lagrangian $begin:math:text$\\mathcal{L}$end:math:text$ with couplings $begin:math:text$\\alpha,\\beta,\\lambda,A_{\\rm ext}(t)$end:math:text$.
- **Observables →** $begin:math:text$\\Delta\\theta$end:math:text$ (phase holonomy), $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$ (winding), $begin:math:text$\\Omega$end:math:text$ (Berry proxy), and the order parameter $begin:math:text$R=I_1(\\kappa)/I_0(\\kappa)$end:math:text$ with $begin:math:text$\\kappa=\\lambda/D$end:math:text$.
- **Experiments →** closed-loop fields (TMS/PEMF/VR) to flatten or twist loops; preregistered endpoints (PCI↑, $begin:math:text$d'$end:math:text$↑, $begin:math:text$|W|$end:math:text$↓, entropy↓).
- **Reproducibility →** code, CLI snippets, and failure modes.

> **Cosmological anchor (refresher).**  
> $begin:math:text$1+z=\\dfrac{\\lambda_{\\rm obs}}{\\lambda_{\\rm em}}=\\exp\\!\\big(\\int H(t)\\,dt\\big)$end:math:text$. A spectral line “remembers” expansion as a holonomy. Our lab analog uses a ring resonator where $begin:math:text$\\lambda(t)\\propto R(t)$end:math:text$.

---

### Symbols (first-use cheat sheet)
- $begin:math:text$\\Delta\\theta$end:math:text$: phase holonomy (unwrapped phase change)  
- $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$: winding number (flat $begin:math:text$=0$end:math:text$, paradox $begin:math:text$ \\neq 0$end:math:text$)  
- $begin:math:text$\\Omega$end:math:text$: Berry curvature proxy (phase–amplitude loop area)  
- $begin:math:text$\\kappa=\\lambda/D$end:math:text$: concentration/SNR of phase (drift $begin:math:text$\\lambda$end:math:text$, noise $begin:math:text$D$end:math:text$)  
- $begin:math:text$R=I_1(\\kappa)/I_0(\\kappa)$end:math:text$: phase-locking order parameter (target $begin:math:text$R^*\\approx 0.6$end:math:text$)  
- $begin:math:text$\\alpha$end:math:text$: boundary holonomy offset; $begin:math:text$\\beta$end:math:text$: nonlinear stiffness; $begin:math:text$\\lambda$end:math:text$: bio↔bulk coupling; $begin:math:text$A_{\\rm ext}(t)$end:math:text$: external drive (fields as geometry-writers)

---

### Navigation
- **Lagrangian v1.1:** couplings $begin:math:text$\\alpha,\\beta,\\lambda,A_{\\rm ext}$end:math:text$ and invariants → *[Resonance-Geometry-Lagrangian — v1.1](./Resonance-Geometry-Lagrangian-%E2%80%94-v1.1)*  
- **Simulation Protocols:** from $begin:math:text$\\mathcal{L}$end:math:text$ to $begin:math:text$(\\Delta\\theta,W,\\Omega)$end:math:text$ with CLI examples → *[Simulation-Protocols](./Simulation-Protocols)*  
- **Geometry Writes Energy:** cosmology ↔ biology bridge → *[Geometry-Writes-Energy](./Geometry%E2%80%90Writes%E2%80%90Energy)*  
- **Pilot Prereg v0.1:** closed-loop recall study → *[Pilot-Prereg-v0.1](./Pilot-Prereg-v0.1)*  
- **RBPF (Online Fusion):** real-time MT→EEG→fMRI state-space filter → *[Online-Fusion-RBPF](./Online-Fusion-RBPF)*

---

<details>
<summary>Academic tone variant</summary>
We propose testable analogies and minimal models linking phase holonomy to memory across scales. Results will confirm, refine, or falsify these claims; either outcome advances theory and experiment.
</details>
## Methods — From 𝓛 to Observables (Δθ, W, Ω)

**Goal.** Map the RG Lagrangian’s couplings $begin:math:text$(\\alpha,\\beta,\\lambda,A_{\\rm ext}(t))$end:math:text$ to measurable quantities $begin:math:text$(\\Delta\\theta,\\;W,\\;\\Omega)$end:math:text$ that we can simulate and test.

### Model (minimal open-system oscillator)

$begin:math:display$
\\begin{aligned}
\\dot q &= p \\\\
\\dot p &= -\\omega_{\\rm eff}^2(t)\\,q \\;-\\; \\gamma\\,p \\;-\\; \\kappa\\,q^3 \\;-\\; \\beta\\,q^5 \\;+\\; A_{\\rm gain}\\,A_{\\rm ext}(t) \\;+\\; \\eta(t) \\\\
\\omega_{\\rm eff}(t) &= \\omega_0\\,[1+\\lambda\\,\\tau_{\\rm bulk}(t)]
\\end{aligned}
$end:math:display$

- Noise $begin:math:text$\\eta(t)$end:math:text$: Ornstein–Uhlenbeck with optional $begin:math:text$1/f$end:math:text$ shaping.  
- External drive $begin:math:text$A_{\\rm ext}(t)$end:math:text$: fields-as-geometry (e.g., 40 Hz TMS/PEMF; VR timing).

**Bulk surrogate (spin-foam twist).** Emit a time series $begin:math:text$\\tau_{\\rm bulk}(t)$end:math:text$ and a Pontryagin-like scalar  
$begin:math:text$P \\sim \\langle \\mathrm{Tr}(\\mathcal F \\wedge \\widetilde{\\mathcal F})\\rangle$end:math:text$, with bulk holonomy $begin:math:text$\\Delta\\theta_{\\rm bulk} \\sim \\int \\tau_{\\rm bulk}(t)\\,dt$end:math:text$.

### Observables (EEG analogs)

Unwrapped phase $begin:math:text$\\phi_u(t)$end:math:text$ from $begin:math:text$\\phi(t)=\\mathrm{atan2}\\!\\big(p/\\omega_{\\rm eff},\\,q\\big)$end:math:text$.

$begin:math:display$
\\Delta\\theta \\;=\\; \\phi_u(T)-\\phi_u(0)+\\alpha,\\qquad
W \\;=\\; \\frac{\\Delta\\theta}{2\\pi},\\qquad
\\Omega \\;\\approx\\; \\text{phase–amplitude loop area (Berry proxy)}.
$end:math:display$

Order parameter for phase-locking (von Mises):
$begin:math:display$
\\kappa=\\frac{\\lambda}{D},\\quad R=\\frac{I_1(\\kappa)}{I_0(\\kappa)}\\;\\;\\text{with target}\\;\\; R^*\\approx 0.6\\;(\\kappa^*\\approx1.5).
$end:math:display$

### Knobs → expected effects
- $begin:math:text$\\alpha$end:math:text$: boundary holonomy offset (bookkeeping for memory edges) → shifts $begin:math:text$\\Delta\\theta$end:math:text$ by a constant.  
- $begin:math:text$\\beta$end:math:text$: nonlinear stiffening → sharper changes in $begin:math:text$W$end:math:text$ near transitions.  
- $begin:math:text$\\lambda$end:math:text$: bio↔bulk coupling → increases sensitivity of $begin:math:text$W,\\Delta\\theta$end:math:text$ to $begin:math:text$\\tau_{\\rm bulk}(t)$end:math:text$.  
- $begin:math:text$A_{\\rm ext}$end:math:text$: “geometry writes energy” → low-freq flattens $begin:math:text$\\Omega$end:math:text$ (recall aid), high-freq induces twists (paradox).

### Predictions (v1)
1. $begin:math:text$W$end:math:text$ shifts monotonically with $begin:math:text$\\lambda$end:math:text$ and $begin:math:text$A_{\\rm gain}$end:math:text$ (sign model-dependent but **sensitivity** required).  
2. Low-freq $begin:math:text$A_{\\rm ext}$end:math:text$ reduces $begin:math:text$|W|$end:math:text$ and $begin:math:text$\\Omega$end:math:text$ during recall; higher-freq increases $begin:math:text$|W|$end:math:text$ in paradox tasks.  
3. Critical boundary at $begin:math:text$\\kappa\\approx1$end:math:text$ (SNR≈1): $begin:math:text$|W|$end:math:text$ transitions from $begin:math:text$\\approx0$end:math:text$ (flat) to $begin:math:text$\\neq0$end:math:text$ (twisted).

**Cross-links:**  
- *Lagrangian v1.1* → couplings $begin:math:text$\\alpha,\\beta,\\lambda,A_{\\rm ext}$end:math:text$: `./Resonance-Geometry-Lagrangian-%E2%80%94-v1.1`  
- *Simulation Protocols* → step-by-step + CLI: `./Simulation-Protocols`  
- *Pilot Prereg v0.1* → endpoints (PCI, $begin:math:text$d'$end:math:text$, $begin:math:text$|W|$end:math:text$, entropy): `./Pilot-Prereg-v0.1`
## Quick Start — Run the Toy Sweep

**Purpose.** Verify that the couplings in 𝓛 move the observables: $begin:math:text$W$end:math:text$ should respond to $begin:math:text$\\lambda$end:math:text$ (bio↔bulk) and $begin:math:text$A_{\\rm ext}$end:math:text$ (fields-as-geometry).

### 1) Generate a bulk twist (spin-foam surrogate)
```bash
python spin_foam_mc_v2.py --T 1.0 --dt 0.001 --kappa 0.2 --seed 7 > foam.json
```
- Outputs a time series $begin:math:text$\\tau_{\\rm bulk}(t)$end:math:text$ and a Pontryagin-like scalar $begin:math:text$P$end:math:text$.

### 2) Run the MT SDE with couplings
```bash
python microtubule_coherence_v2.py \
  --T 1.5 --dt 0.0002 --omega_hz 40 --gamma 8.0 --kappa 0.5 \
  --beta 0.001 --lam 0.05 --A_gain 0.1 --noise_sigma 0.02 --seed 123 \
  --csv mt_timeseries.csv
```
- Reports JSON metrics: `delta_theta`, `winding_W`, `mean_freq_Hz`, `energy_proxy`.  
- Timeseries CSV: $begin:math:text$t,q,p,\\phi$end:math:text$ (optional, for plots).

### 3) Minimal sweep (λ × A_gain)
```bash
# Example sweep (pseudo-CLI or small helper script)
# λ ∈ {0, 0.02, 0.05, 0.1}; A_gain ∈ {0, 0.05, 0.1}
# Save a figure: W vs λ (two A_gain curves)

python rg_pipeline_v1.py \
  --sweep lam 0 0.02 0.05 0.1 \
  --A_gain 0.0 0.05 0.1 \
  --out rg_w_vs_lambda.png
```

### Acceptance (v1)
- **Sensitivity:** $begin:math:text$W$end:math:text$ changes monotonically with ↑$begin:math:text$\\lambda$end:math:text$ and ↑$begin:math:text$A_{\\rm gain}$end:math:text$ (direction may depend on params; we require a clear slope).  
- **Flattening vs twisting:** Low-freq $begin:math:text$A_{\\rm ext}$end:math:text$ (e.g., 40 Hz) tends to reduce $begin:math:text$|W|$end:math:text$; higher-freq bands increase $begin:math:text$|W|$end:math:text$ in paradox tasks.  
- **Stability:** Under small noise changes, the $begin:math:text$W(\\lambda)$end:math:text$ curves remain within ±1σ envelopes (no flips).

> **Tip.** If the oscillator blows up numerically, lower `--A_gain`, `--beta`, or increase `--gamma`; keep `--dt ≤ 2e-4` in the nonlinear regime.

**Next:** See **Simulation Protocols** for the full pipeline and **Pilot Prereg v0.1** for endpoints (PCI, $begin:math:text$d'$end:math:text$, $begin:math:text$|W|$end:math:text$, entropy).
## Cosmological Anchor — Redshift as Holonomy Memory

A spectral line “remembers” integrated expansion—its wavelength is a holonomy of the Hubble history.

$begin:math:display$
1+z \\;=\\; \\frac{\\lambda_{\\rm obs}}{\\lambda_{\\rm em}}
\\;=\\; \\frac{a(t_{\\rm obs})}{a(t_{\\rm em})}
\\;=\\; \\exp\\!\\Big(\\int_{t_{\\rm em}}^{t_{\\rm obs}} H(t)\\,dt\\Big),
\\qquad H(t)=\\frac{\\dot a}{a}.
$end:math:display$

The **path** (lightlike geodesic) imprints a **phase/scale integral**; redshift is not “local loss,” it’s **global transport**. This is our prototype for *memory = holonomy*.

### Laboratory FLRW Analog — Ring Resonator Holonomy

Whispering–gallery/ring modes obey
$begin:math:display$
m\\,\\lambda(t) \\;=\\; n_{\\rm eff}\\,2\\pi R(t)
\\;\\Rightarrow\\;
\\lambda(t)=\\frac{n_{\\rm eff}}{m}\\,2\\pi R(t).
$end:math:display$

Let $begin:math:text$a_R(t):=R(t)/R(t_{\\rm em})$end:math:text$ and $begin:math:text$H_R(t):=\\dot R/R$end:math:text$. If $begin:math:text$n_{\\rm eff}$end:math:text$ is (approximately) constant,
$begin:math:display$
\\frac{\\lambda(t)}{\\lambda_{\\rm em}} = a_R(t),
\\qquad
\\ln\\!\\frac{\\lambda(t)}{\\lambda_{\\rm em}} = \\int_{t_{\\rm em}}^{t} H_R(t')\\,dt'.
$end:math:display$

**Controls.** Drive $begin:math:text$R(t)$end:math:text$ (e.g., piezo- or thermo-optic actuation) or modulate $begin:math:text$n_{\\rm eff}(t)$end:math:text$ to emulate $begin:math:text$a(t)$end:math:text$. The ring’s spectrum becomes a tunable *holonomy meter.*

**Predictions (bench):**
- Programmed $begin:math:text$H_R(t)$end:math:text$ yields logarithmic wavelength shifts that match $begin:math:text$\\int H_R dt$end:math:text$ within tolerance.
- Counterdrives that keep $begin:math:text$\\int H_R dt \\approx 0$end:math:text$ stabilize the line (lab analog of “flattened curvature”).

**Falsifier (bench):**
- If observed $begin:math:text$\\ln[\\lambda(t)/\\lambda_{\\rm em}]$end:math:text$ deviates from $begin:math:text$\\int H_R dt$end:math:text$ beyond calibration error (no hidden $begin:math:text$n_{\\rm eff}$end:math:text$ drift), the holonomy account fails.

> **Why here?** This section anchors the math and gives us a lab device that turns the cosmology metaphor into a measurable control problem. Next sections map the same logic to biology via $begin:math:text$(\\Delta\\theta, W, \\Omega)$end:math:text$.
## Biological Anchor — Phase Loops as Memory Traces

We treat **lived memory** as a **phase holonomy** measured at different scales: microtubules (MT), meso-circuits, and cortex (EEG). The same observables apply:  
$begin:math:text$\\Delta\\theta$end:math:text$ (phase change), $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$ (winding), and a Berry-proxy $begin:math:text$\\Omega$end:math:text$ (loop area).

### Candidate substrates (with evidence tags)
- **Microtubule lattices (MT).** Driven, dissipative oscillators that can accumulate phase and interact with fields. *(E2–E3 for driven MT vibrations; quantum coherence at scale remains contested — E1–E2).*
- **Actin & membrane scaffolds.** Provide mechanical/electrical boundary conditions that shape local phase. *(E2).*
- **Structured/“EZ” water shells.** Hypothesized long-lived polarization layers that could stabilize phases. *(E1–E2, speculative).*

> We proceed pragmatically: treat these as **effective oscillators** with couplings $begin:math:text$(\\alpha,\\beta,\\lambda,A_{\\rm ext})$end:math:text$; test for phase-loop signatures without over-claiming mechanism.

### From micro → meso → EEG
- **Micro (MT):** phase dynamics follow the open-system oscillator (see *Methods*).  
- **Meso (columns/loops):** coarse-graining preserves **loop signs** and **winding jumps** under moderate noise.  
- **EEG (surface):** band-limited phase $begin:math:text$\\theta(t)$end:math:text$ yields $begin:math:text$\\Delta\\theta, W,\\Omega$end:math:text$; use wPLI for cross-site phase-locking.

### Behavioral link (flat vs. twisted)
- **Recall (flat):** $begin:math:text$|W|\\approx 0$end:math:text$, $begin:math:text$\\Omega\\downarrow$end:math:text$, $begin:math:text$\\kappa=\\lambda/D \\gtrsim 1.5$end:math:text$ (order $begin:math:text$R\\approx0.6$end:math:text$).  
- **Paradox/incongruence (twisted):** $begin:math:text$|W|>0$end:math:text$, $begin:math:text$\\Omega\\uparrow$end:math:text$, $begin:math:text$\\kappa \\lesssim 1$end:math:text$.

### Interventions (fields as geometry-writers)
- $begin:math:text$A_{\\rm ext}(t)$end:math:text$ (e.g., phase-locked TMS/PEMF; VR timing) **flattens** $begin:math:text$\\Omega$end:math:text$ at low frequencies (recall aid) and **induces twists** in paradox bands.

### Predictions (bio)
1. Increasing $begin:math:text$\\lambda$end:math:text$ (bio↔bulk) or $begin:math:text$A_{\\rm gain}$end:math:text$ shifts $begin:math:text$W$end:math:text$ monotonically; low-freq $begin:math:text$A_{\\rm ext}$end:math:text$ reduces $begin:math:text$|W|$end:math:text$ in recall blocks.  
2. The **critical line** at $begin:math:text$\\kappa\\approx 1$end:math:text$ separates flat from twisted regimes and tracks task performance.  
3. Across scales, **linking number** of loops is conserved up to noise—EEG $begin:math:text$W$end:math:text$ matches a weighted mix of MT and bulk contributions.

### Falsifiers (bio)
- **No sensitivity:** $begin:math:text$W$end:math:text$ fails to change with $begin:math:text$\\lambda$end:math:text$ or $begin:math:text$A_{\\rm gain}$end:math:text$ beyond noise.  
- **Boundary miss:** performance shifts (e.g., $begin:math:text$d'$end:math:text$) occur with no movement in $begin:math:text$\\kappa$end:math:text$ or $begin:math:text$W$end:math:text$.  
- **Non-conservation:** coarse-graining flips loop signs randomly (linking number not preserved) after artifact control.

> **Ethics note.** Interventions aim at **recall stabilization**, not mood control. All protocols require consent, clinical bounds for fields, and preregistration.
## Geometry Writes Energy — The Bridge

**Claim (operational).** Slow changes in control parameters write **phase** into a system; the **path** (not just endpoints) determines stored/extracted **work**. In quantum language this is **Berry phase**; in classical, the **Hannay angle**.

### Minimal formalism
Let $begin:math:text$\\lambda(t)\\in\\mathbb{R}^k$end:math:text$ be controls (e.g., field amplitude/frequency, boundary conditions). For an adiabatic cycle $begin:math:text$C$end:math:text$:
$begin:math:display$
\\gamma_{\\rm Berry} \\;=\\; \\oint_C \\mathbf{A}(\\lambda)\\cdot d\\lambda,\\qquad
\\mathbf{A}_i = i\\,\\langle \\psi(\\lambda)\\,|\\,\\partial_{\\lambda_i}\\psi(\\lambda)\\rangle,
$end:math:display$
$begin:math:display$
\\Omega_{ij} \\;=\\; \\partial_i A_j - \\partial_j A_i,
\\quad
\\text{and}\\quad
\\gamma_{\\rm Berry} \\;=\\; \\iint_{S(C)} \\Omega \\cdot dS.
$end:math:display$
In driven open systems, a **work increment** has a geometric part:  
$begin:math:text$\\Delta E_{\\rm geom}\\propto \\gamma_{\\rm Berry}$end:math:text$ (path-area term), beyond the dynamic $begin:math:text$\\int E(t)\\,dt$end:math:text$.

### Biological proxy (what we actually measure)
- **Berry proxy $begin:math:text$\\Omega$end:math:text$:** area of the **phase–amplitude loop** in band-limited signals.  
- **Holonomy $begin:math:text$\\Delta\\theta$end:math:text$** and **winding $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$** from unwrapped phase.  
- **Interpretation:** more curvature $begin:math:text$\\Rightarrow$end:math:text$ more geometric work written; flattening fields $begin:math:text$\\Rightarrow$end:math:text$ smaller loop area.

### Predictions (testable)
1. **Path dependence:** for fixed endpoints $begin:math:text$\\lambda(0),\\lambda(T)$end:math:text$, loop area (Berry proxy) differs by path; behavioral recall tracks smaller $begin:math:text$\\Omega$end:math:text$.  
2. **Curvature control:** low-frequency $begin:math:text$A_{\\rm ext}(t)$end:math:text$ **reduces** $begin:math:text$\\Omega$end:math:text$ and $begin:math:text$|W|$end:math:text$ during recall; paradox-band drives **increase** them.  
3. **Topological shifts:** as noise or coupling crosses a threshold, loop invariants jump (linking/Chern change) with hysteresis-like signatures.

### Falsifier
If loop metrics $begin:math:text$\\{\\Omega,\\Delta\\theta,W\\}$end:math:text$ depend **only on endpoints** (or duration) and not on the **path**, after controlling amplitude and total energy, then “geometry writes energy” is false for the system under test.

> **Why this matters.** It unifies the cosmological anchor (redshift as a holonomy integral) with biological control: **fields shape paths**, paths **write phase**, and phase **predicts work/recall**.
## Simulation Protocols (Summary + Links)

**Purpose.** Turn the Lagrangian knobs $begin:math:text$(\\alpha,\\beta,\\lambda,A_{\\rm ext})$end:math:text$ into measurable shifts in $begin:math:text$(\\Delta\\theta,\\;W,\\;\\Omega)$end:math:text$ under noise and external fields.

### Pipeline at a glance
1) **Bulk twist** $begin:math:text$\\tau_{\\rm bulk}(t)$end:math:text$ ← spin-foam surrogate (Monte Carlo).  
2) **Microtubule SDE** with $begin:math:text$\\omega_{\\rm eff}(t)=\\omega_0[1+\\lambda\\,\\tau_{\\rm bulk}(t)]$end:math:text$, nonlinearity $begin:math:text$\\beta$end:math:text$, and drive $begin:math:text$A_{\\rm ext}(t)$end:math:text$.  
3) **Readouts**: unwrap $begin:math:text$\\phi(t)$end:math:text$ → $begin:math:text$\\Delta\\theta,\\;W=\\Delta\\theta/2\\pi$end:math:text$, Berry proxy $begin:math:text$\\Omega$end:math:text$ (phase–amp loop area), plus $begin:math:text$R,\\kappa=\\lambda/D$end:math:text$.  
4) **Sweeps**: grids over $begin:math:text$\\lambda,\\;A_{\\rm gain},\\;\\beta,$end:math:text$ frequency; noise $begin:math:text$D$end:math:text$ via OU + $begin:math:text$1/f$end:math:text$.  
5) **Diagnostics**: monotonic $begin:math:text$W(\\lambda)$end:math:text$; $begin:math:text$|W|$end:math:text$↓ with low-freq $begin:math:text$A_{\\rm ext}$end:math:text$ in recall; stability bands under noise.

### Minimal knobs & ranges (v1)
- $begin:math:text$\\lambda \\in \\{0,\\,0.02,\\,0.05,\\,0.1\\}$end:math:text$, $begin:math:text$A_{\\rm gain}\\in\\{0,\\,0.05,\\,0.1\\}$end:math:text$  
- $begin:math:text$\\beta \\in \\{0,\\,10^{-3},\\,10^{-2}\\}$end:math:text$; $begin:math:text$f \\in \\{40\\,\\text{Hz},\\,70\\,\\text{Hz}\\}$end:math:text$  
- Noise $begin:math:text$D$end:math:text$ via $begin:math:text$\\eta(t)$end:math:text$: $begin:math:text$\\sigma\\in[0.01,0.05]$end:math:text$, $begin:math:text$\\tau\\in[0.02,0.1]$end:math:text$ s

### Acceptance criteria (sim)
- **Sensitivity:** $begin:math:text$dW/d\\lambda$end:math:text$ and $begin:math:text$d|W|/dA_{\\rm gain}$end:math:text$ have consistent sign across seeds.  
- **Criticality:** boundary at $begin:math:text$\\kappa\\approx 1$end:math:text$ shows $begin:math:text$|W|$end:math:text$ jump; controller target $begin:math:text$\\kappa^*\\approx1.5$end:math:text$ ( $begin:math:text$R^*\\approx0.6$end:math:text$ ).  
- **Robustness:** curves stable within ±1σ across noise seeds; no numerical blow-ups at $begin:math:text$\\Delta t\\le 2\\times 10^{-4}$end:math:text$ s.

### Links
- Full protocol & CLI: **[Simulation-Protocols](./Simulation-Protocols)**  
- Lagrangian details: **[Resonance-Geometry-Lagrangian — v1.1](./Resonance-Geometry-Lagrangian-%E2%80%94-v1.1)**  
- Quick start sweep: see **Quick Start** section above.

> **Note.** Treat EEG as **boundary readout**: the generators of holonomy live in MT + bulk twist; the simulation shows how they project to surface observables.
## Pilot Prereg (Summary) — Holonomy-Guided Recall

**Objective.** Test whether closed-loop fields can “flatten” experiential geometry (phase loops) and improve recall.

**Design.** Within-subject, randomized, double-blind **crossover** (Active vs Sham), N=20.

**Targets & thresholds.**
- Boundary at $begin:math:text$\\kappa\\approx 1$end:math:text$ (SNR≈1); controller holds $begin:math:text$\\kappa\\ge \\kappa^*\\approx 1.5$end:math:text$ ( $begin:math:text$R^*\\approx 0.6$end:math:text$ ).
- Personalization: $begin:math:text$R^*=\\max(R_{\\text{base}}+0.1,\\,0.55)$end:math:text$.

**Stimulation & control.**
- $begin:math:text$A_{\\rm ext}(t)$end:math:text$: phase-locked TMS/PEMF (default 40 Hz; paradox band ≥70 Hz) ± VR cues.
- Online noise: $begin:math:text$\\hat D$end:math:text$ from Var($begin:math:text$\\Delta\\theta$end:math:text$)/(2Δt) fused with HRV (LF/HF) via per-subject weights (EKF).

**Measures.**
- **EEG**: $begin:math:text$\\Delta\\theta$end:math:text$, $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$, Berry proxy $begin:math:text$\\Omega$end:math:text$; wPLI for cross-site locking.
- **Complexity**: PCI; von-Mises entropy $begin:math:text$H_{\\rm VM}$end:math:text$; spectral & permutation entropy.
- **Behavior**: $begin:math:text$d'$end:math:text$ (recognition/cued recall), RT.  
- **Autonomic**: HRV LF/HF.

**Primary endpoints.**
- $begin:math:text$|W|_{\\text{active}} < |W|_{\\text{sham}}$end:math:text$ (flattened loops)
- $begin:math:text$d'_{\\text{active}} > d'_{\\text{sham}}$end:math:text$ (recall gain)

**Analysis.** Hierarchical Bayes; success if  
$begin:math:text$P(d'_{\\text{active}}-d'_{\\text{sham}}>0)\\ge 0.95$end:math:text$ and $begin:math:text$P(|W|_{\\text{active}}<|W|_{\\text{sham}})\\ge 0.95$end:math:text$.

**Artifacts & safety.** IMU-gated windows + spectral-kurtosis + one-class AE; TMS within clinical bounds; opt-out anytime.

**Link:** Full prereg details → *[Pilot-Prereg-v0.1](./Pilot-Prereg-v0.1)*
## Online Fusion — RBPF (EEG ↔ MT ↔ fMRI)

**Purpose.** Track a **latent invariant** that carries holonomy across scales in real time:  
$begin:math:text$I_t = [W_{\\rm MT},\\ \\Omega_{\\rm MT},\\ \\Delta\\theta_{\\rm bulk}]^\\top$end:math:text$.

### State–space (multi-rate)
- **Process:** $begin:math:text$I_t = A I_{t-1} + B\\,u_t + G\\,\\nu_t,\\quad u_t=[\\lambda,\\ A_{\\rm ext}(t),\\ D_t]^\\top$end:math:text$.
- **EEG (fast):** $begin:math:text$\\text{wPLI}_t = H_e I_t + \\epsilon^e_t$end:math:text$.
- **fMRI (slow):** $begin:math:text$\\text{BOLD}_k = H_f (\\mathcal{D} I)_k + \\epsilon^f_k$end:math:text$ (downsample/convolve by HRF $begin:math:text$\\mathcal{D}$end:math:text$).

### Physics-informed constraints
- **Topological consistency:** $begin:math:text$|I_t^{(1)} - W_{\\rm EEG}(t)| \\le \\delta$end:math:text$ (10% rule).  
- **Gauge/topology loss:** penalize variance of Pontryagin/Wilson summaries under coarse-graining.  
- **Stability:** Lyapunov regularization around target $begin:math:text$\\kappa^*\\approx1.5$end:math:text$ ( $begin:math:text$R^*\\approx0.6$end:math:text$ ).

### Real-time inference (RBPF with UKF inside)
- **Particles** carry nonlinears $begin:math:text$(\\lambda, D, \\alpha, \\beta)$end:math:text$; per-particle **UKF** updates $begin:math:text$I_t$end:math:text$.  
- **Weights** $begin:math:text$\\propto$end:math:text$ EEG likelihood (wPLI) × delayed fMRI likelihood (BOLD) × $begin:math:text$\\exp[-\\eta\\,|I^{(1)}-W_{\\rm EEG}|]$end:math:text$.  
- **Resample** when ESS < 0.5N; jitter $begin:math:text$(\\lambda,D)$end:math:text$ within safety bounds.  
- **Online learning:** stochastic-EM for $begin:math:text$H_e,H_f$end:math:text$ and HRV$begin:math:text$\\to D$end:math:text$ map; hierarchical priors per subject.

**Edge targets.** 200–256 Hz windows; latency <100 ms median (<150 ms p95) with adaptive $begin:math:text$N\\in[64,256]$end:math:text$, mixed precision.

### Controller (closed-loop)
Maintain $begin:math:text$\\kappa=\\lambda/D \\ge 1.5$end:math:text$ by tuning $begin:math:text$A_{\\rm ext}(t)$end:math:text$ (rate-limited, within clinical limits).  
**Health scalar:** $begin:math:text$S = R - \\rho\\,H_{\\rm VM}$end:math:text$ ($begin:math:text$\\rho\\!\\approx\\!0.4$end:math:text$); maximize $begin:math:text$S$end:math:text$ subject to safety.

**Links:** Full RBPF spec & pseudocode → *[Online-Fusion-RBPF](./Online-Fusion-RBPF)*
## Failure Modes & Falsifiers

**Purpose.** Make it easy to kill weak ideas quickly and strengthen what survives.

### Kill tests (model → data)
1. **No sensitivity:** $begin:math:text$W$end:math:text$ does not change with $begin:math:text$\\lambda$end:math:text$ or $begin:math:text$A_{\\rm gain}$end:math:text$ beyond noise across seeds → reject the coupling story.
2. **Boundary miss:** Behavioral shifts (e.g., $begin:math:text$d'$end:math:text$) occur with no movement in $begin:math:text$\\kappa$end:math:text$ or $begin:math:text$R$end:math:text$ and no change in $begin:math:text$|W|$end:math:text$ → reject the SNR/criticality account.
3. **Path-only null:** $begin:math:text$\\{\\Omega,\\Delta\\theta,W\\}$end:math:text$ depend only on endpoints/duration, not on the path (after amplitude control) → “geometry writes energy” falsified for this system.
4. **Non-conservation under coarse-grain:** Loop signs flip randomly MT→EEG after artifact control; linking number not preserved → reject holonomy-as-memory at scale.
5. **Invariant drift:** Under high noise $begin:math:text$D>1$end:math:text$, the conserved mix $begin:math:text$I=\\kappa W_{\\rm MT}+\\lambda\\,\\Delta\\theta_{\\rm bulk}$end:math:text$ deviates from $begin:math:text$W_{\\rm EEG}$end:math:text$ by >10% persistently → reject the coarse-grain dictionary.

### Simulation red flags
- **Identifiability break:** $begin:math:text$\\lambda$end:math:text$–$begin:math:text$D$end:math:text$ trade-off produces indistinguishable fits without HRV priors → add priors or reject the parameterization.
- **Numerical blow-ups:** Divergence at $begin:math:text$\\Delta t \\le 2\\times 10^{-4}$end:math:text$ s or unstable $begin:math:text$W$end:math:text$ sign under tiny step changes → adjust damping/nonlinearity or reject regime.
- **Wilson-loop variance blow-up:** Coarse-grained Wilson summaries exceed $begin:math:text$2\\times$end:math:text$ baseline variance in calm/recall runs → topology not stable in this model.

### Experiment red flags
- **EEG artifacts:** IMU-gated windows still show wPLI spikes; one-class AE flags >5% of windows in both arms → data quality insufficient; repeat acquisition.
- **Cross-modal mismatch:** wPLI–BOLD coupling collapses vs. baseline in calm tasks while behavior and $begin:math:text$|W|$end:math:text$ suggest stability → re-examine alignment/HRF or reject fusion layer.
- **Controller safety:** Rate limits breached or $begin:math:text$A_{\\rm ext}$end:math:text$ bumps clinical bounds in >1% windows → halt; retune controller.

> **Pass criteria (v1).**  
> (i) $begin:math:text$d'_{\\text{active}}>d'_{\\text{sham}}$end:math:text$ and $begin:math:text$|W|_{\\text{active}}<|W|_{\\text{sham}}$end:math:text$ with $begin:math:text$P\\ge0.95$end:math:text$.  
> (ii) $begin:math:text$\\kappa$end:math:text$ crosses $begin:math:text$\\approx1$end:math:text$ at paradox onset and controller maintains $begin:math:text$\\kappa\\ge1.5$end:math:text$ in active blocks.  
> (iii) $begin:math:text$|I - W_{\\rm EEG}|\\le10\\%$end:math:text$ on held-out segments without Wilson-loop variance blow-up.
## Ethics, Safety, and Data Governance

**Intent.** Stabilize recall and reduce distress — not mood steering, persuasion, or covert monitoring.

### Principles
- **Consent-first.** Explicit informed consent; plain-language summaries; opt-out anytime without penalty.
- **Clinical bounds.** $begin:math:text$A_{\\rm ext}$end:math:text$ (TMS/PEMF/VR) within established safety guidelines; rate limits and hard caps enforced in code.
- **Privacy by design.** On-device processing when feasible; no raw EEG/PPG upload by default; federated updates share **model deltas**, not data.
- **Minimum necessary.** Collect only what’s required for hypotheses; stage-wise baselines (wake/sleep) with time-limited retention.
- **Auditability.** All sessions produce immutable logs of controller commands, safety checks, and overrides.

### Data handling
- **De-ID.** Replace identifiers with rotating study IDs; store key file offline.  
- **Access tiers.** Raw → signals team; features → analysis team; aggregates → broader collaborators.  
- **Retention.** Raw (≤30 days), features (≤180 days), aggregates (archival). Destruction schedules enforced.

### Review & preregistration
- **IRB.** Protocol review prior to any human work.  
- **Prereg.** Hypotheses, endpoints, exclusion rules, and analysis plans published before data access.

> **Red lines.** No covert data collection; no manipulation for non-therapeutic aims; no deployment without safety interlocks and human-in-the-loop review.
## References & Repo Map

**Primary repos (sources of truth)**
- **Resonance Geometry (RG) main repo** — theory, models, sims, figures  
  ↳ https://github.com/justindbilyeu/Resonance_Geometry
- **SunShare–TriSource (applied modules)** — when cross-referencing applied energy/field tooling  
  ↳ https://github.com/justindbilyeu/SunShare-TriSource

**Key wiki pages (start here)**
- *Lagrangian v1.1* — couplings $begin:math:text$\\alpha,\\beta,\\lambda,A_{\\rm ext}$end:math:text$ and invariants  
  ↳ `./Resonance-Geometry-Lagrangian-%E2%80%94-v1.1`
- *Simulation Protocols* — from $begin:math:text$\\mathcal{L}$end:math:text$ to $begin:math:text$(\\Delta\\theta,W,\\Omega)$end:math:text$ with CLI  
  ↳ `./Simulation-Protocols`
- *Geometry Writes Energy* — Berry/Hannay bridge and lab analogs  
  ↳ `./Geometry%E2%80%90Writes%E2%80%90Energy`
- *Pilot Prereg v0.1* — closed-loop recall study  
  ↳ `./Pilot-Prereg-v0.1`
- *Online Fusion (RBPF)* — real-time MT→EEG→fMRI invariant tracking  
  ↳ `./Online-Fusion-RBPF`

**Code artifacts (by function)**
- **Spin-foam surrogate (bulk twist)**: `spin_foam_mc_v2.py`  
  *Emits* $begin:math:text$\\tau_{\\rm bulk}(t)$end:math:text$, Pontryagin-like scalar $begin:math:text$P$end:math:text$.
- **MT SDE (open oscillator)**: `microtubule_coherence_v2.py`  
  *Outputs* $begin:math:text$\\Delta\\theta, W, \\Omega, \\kappa, R$end:math:text$ and time series.
- **Pipelines/plots**: `rg_pipeline_v1.py`  
  *Generates* sweep plots (e.g., `rg_w_vs_lambda.png`) and CSV summaries.
- **Online fusion**: RBPF/UKF pseudocode in wiki; implementation WIP (`rg_rbpfilter.py` placeholder).

**Reading list (context)**
- **Holonomy & Berry**: foundational texts on geometric phase (quantum/classical).  
- **Kuramoto/phase models**: order parameters $begin:math:text$R,\\kappa$end:math:text$ and synchronization.  
- **wPLI/EEG**: phase-locking metrics robust to volume conduction.  
- **PCI**: perturbational complexity index methods/safety.

> *Evidence tags used:* **E3–E5** (reviews/standards/peer-reviewed), **E2** (common expert knowledge), **E1** (speculative; label and test).
## Roadmap & Call to Action

**We ship in loops — theory ⇄ sim ⇄ instrument ⇄ analysis.** Here’s the near-term plan and how to plug in.

### T+7 days — Sprint Targets
- **Identifiability sweep.** Sim grid over $begin:math:text$(\\lambda,D)$end:math:text$ with/without HRV priors; report MSE($begin:math:text$\\hat\\lambda$end:math:text$) contours; require monotone recovery once priors active.
- **Latency envelope (edge).** RBPF+UKF at 200–256 Hz with $begin:math:text$N\\in\\{64,128,256\\}$end:math:text$; p50 < 100 ms, p95 < 150 ms. Adaptive-$begin:math:text$N$end:math:text$ on by default.
- **Invariant test.** Hold-out “paradox” blocks; pass if $begin:math:text$|I-W_{\\rm EEG}|\\le 10\\%$end:math:text$ and no Wilson-loop variance blow-up (>2× baseline).
- **Controller safety.** Rate-limit $begin:math:text$A_{\\rm ext}$end:math:text$; OU spikes $begin:math:text$D>1.5$end:math:text$ without clinical bound violations.
- **Federated dry-run.** Global dynamics $begin:math:text$(A,B,G)$end:math:text$; local heads $begin:math:text$(H_e,H_f,\\text{HRV}\\!\\to\\!D)$end:math:text$; FedAdam + DP noise; 3–5 sessions to converge.
- **Docs & figs.** Land `rg_w_vs_lambda.png`, CLI snippets, and linkouts from **Quick Start** and **Simulation Protocols**.

### T+30 days — Pilot-Ready Stack
- **RBPF implementation** (with UKF inside), streaming logger, and safety interlocks.
- **Parameter freeze** for MT SDE & bulk surrogate; versioned configs.
- **Prereg & IRB** packages (consent, exclusion rules, endpoints, safety).
- **Wearables harness** (ear-EEG + PPG/IMU) with artifact filters (IMU gating + spectral-kurtosis + one-class AE).
- **Dataset v0.1** — synthetic + benchtop; CSV schema: $begin:math:text$(t,I_t,\\text{wPLI},\\text{BOLD},\\text{HRV},A_{\\rm ext},R,\\kappa)$end:math:text$.

### Open Questions (we invite pushback)
- **Invariant choice.** Is $begin:math:text$I=\\kappa W_{\\rm MT}+\\lambda\\,\\Delta\\theta_{\\rm bulk}$end:math:text$ the right coarse-grain, or do linking/Chern win?
- **Path dependence.** How strong is geometric work vs endpoint energy when noise is colored ($begin:math:text$1/f$end:math:text$)?
- **Identifiability.** Best priors to separate $begin:math:text$\\lambda$end:math:text$ from $begin:math:text$D$end:math:text$ in vivo — HRV alone or richer autonomic features?
- **Universality.** Is the recall→paradox transition closer to XY or Ising — what critical exponents fit?
- **Therapy bounds.** What’s the safest/most effective $begin:math:text$R^*$end:math:text$ band across cohorts (PTSD, MCI, controls)?

### Contribute — How to plug in
- **Issues labels:** `#model` (𝓛/MT/foam), `#control` (A_ext/PID), `#fusion` (RBPF/VAE), `#ethics` (IRB/prereg), `#ops` (edge runtime).
- **PR checklist:** unit tests for metrics ($begin:math:text$\\Delta\\theta,W,\\Omega,R,\\kappa$end:math:text$), seed-fixed sims, figure script, doc block linking back here.
- **Data governance:** de-ID only; on-device by default; federated updates share gradients, not raw.

### Resonant Check — our quality gate
$begin:math:display$
\\mathcal{S}:(\\text{Intent}\\times\\text{Coherence})\\rightarrow\\text{Awareness},\\quad
\\mathcal{S}_{\\odot}:(\\text{Intent}\\times\\text{Coherence})\\rightarrow\\text{Deployment}.
$end:math:display$
- **Clarity.** Core quantities named and tied to tests ($begin:math:text$\\Delta\\theta,W,\\Omega,\\kappa,R$end:math:text$).  
- **Coherence.** 𝓛-level knobs $begin:math:text$(\\alpha,\\beta,\\lambda,A_{\\rm ext})$end:math:text$ map to observables and control.  
- **Deployment.** Code paths + safety + prereg defined — minimum-regret pilots ready.

**License & Contact.** MIT (code), CC-BY 4.0 (docs). Open a GitHub issue or tag maintainers in the RG repo for triage. 