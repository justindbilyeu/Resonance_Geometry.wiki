Here’s a drop-in rewrite you can paste over the wiki home. I’ve kept our voice and the holonomy vibe, but centered the repo’s testable core (Geometric Plasticity) with clear lanes for speculation.

# Resonance Geometry v2.0  
**Signal ⟷ Structure Co-evolution**

**Authors:** Justin Bilyeu, Sage, and the Structured Resonance Collective  
**Last updated:** 2025-09-07

> **TL;DR**  
> Reality keeps *records*. In our model, environments copy stable variables (witnessing), and the **coupling geometry adapts** to the channels that carry those records (**Geometric Plasticity, GP**).  
> Result: a closed feedback loop where **information flow sculpts structure**, and structure guides future flow.  
> We run this two-track program:
> 1) **Testable core (GP):** ringing transitions, hysteresis resonance, and motif selection in adaptive networks.  
> 2) **Holonomy analogs:** “memory as holonomy,” incl. a ring-resonator FLRW analog (adiabatic redshift, shear splits, sidebands).

---

## Contents
- [1. What’s the big idea?](#1-whats-the-big-idea)  
- [2. Two tracks: core vs. analogs](#2-two-tracks-core-vs-analogs)  
- [3. Operational definitions](#3-operational-definitions)  
- [4. Minimal laws (GP)](#4-minimal-laws-gp)  
- [5. Predictions & falsifiability](#5-predictions--falsifiability)  
- [6. Holonomy analogs (ring, shear, sidebands)](#6-holonomy-analogs-ring-shear-sidebands)  
- [7. Run the code / Repro](#7-run-the-code--repro)  
- [8. Scope & non-claims](#8-scope--non-claims)  
- [9. Language map (metaphor ↔ math)](#9-language-map-metaphor--math)  
- [Appendix A. Glossary](#appendix-a-glossary)  
- [Appendix B. Literature anchors (stub)](#appendix-b-literature-anchors-stub)

---

## 1. What’s the big idea?

**Resonance Geometry**: the co-evolving fit between **structure** (the coupling graph/geometry) and **signal** (redundant records of pointer variables).  
- Environments **witness** stable observables (redundant encodings).  
- **Geometric Plasticity (GP)**: couplings **strengthen** in proportion to the witnesses they carry, under resource constraints.

This yields specific, falsifiable signatures:
- **Ringing boundary** near a **loop-gain** threshold \(K\sim 1\) (smooth → underdamped overshoot).  
- **Hysteresis resonance**: loop area peaks at \(T\approx 2\pi\tau_{\rm geom}\).  
- **Motif selection**: budgets & smoothness choose **broadcast** vs **modular** coupling motifs.

---

## 2. Two tracks: core vs. analogs

**Track A — Core (testable, paper-ready):**
- Repo dirs: `src/`, `scripts/`, `tests/`, `results/`, `docs/whitepaper/`
- Paper: *Adaptive Information Networks / Geometric Plasticity* (in `docs/whitepaper/`)
- Diagnostics: ringing (PSD+overshoot), hysteresis area vs period, motif metrics (PR/Gini/Q)

**Track B — Analogs (informed speculation, clearly labeled):**
- “**Memory as holonomy**” language
- **Ring-resonator FLRW analog** (adiabatic redshift; anisotropy ↔ shear; non-adiabatic sidebands)
- Exploratory bio anchors (kept as ideas; not core claims)

We keep the poetry; the math and experiments get to decide.

---

## 3. Operational definitions

- **Pointer observable \(X\)**: system variable whose eigenstates are stable under S–E interaction.  
- **Fragment \(F_k\)**: environment subpart carrying a (partial) record of \(X\).  
- **Redundancy \(R_X^\delta(t)\)**: count of fragments with \(I(X\!:\!F_k)\ge (1-\delta)H(X)\).  
- **Witness flux \(\Phi_{\rm wit}(t)\)**: time-derivative of total mutual information \(\sum_k I(X:F_k)\).  
- **Coupling geometry \(G\)**: vector of couplings \(\mathbf g=(g_1,\dots,g_M)\) with constraints.

---

## 4. Minimal laws (GP)

**Witness-Hebbian update (with EMA + regularization):**
\[
\dot g_k \;=\; \eta\,\bar I_k \;-\; \lambda g_k \;-\; \beta\,(L\mathbf g)_k,\qquad
\bar I_k(t)=(1-\alpha)\bar I_k(t-\Delta t)+\alpha\,I(X:F_k)(t)
\]
Budget: \(\sum_k c_k g_k^2\le B\). Optional **natural gradient** (Fisher/QFI) preconditioning.

**Loop gain (rough guide):** \(K=\eta\,\tau_{\rm geom}/\lambda_{\rm eff}\) with \(\tau_{\rm geom}\) from MI autocorrelation/step-rise.

---

## 5. Predictions & falsifiability

| Signature | How we test | Pass if… | Fail if… |
|---|---|---|---|
| **Ringing boundary** | Sweep \((\alpha,\eta)\). PSD of \(\Phi_{\rm wit}\) (>6 dB peak) + ≥2 overshoots in \(R_X^\delta\). Fit damping ratio \(\zeta<1\). | Clear boundary near \(K\sim1\). | No ringing even at high \(K\). |
| **Hysteresis resonance** | Sinusoidal drive, plasticity ON vs OFF, loop area vs \(T\). | Peak near \(T\approx2\pi\tau_{\rm geom}\); ON≫OFF. | Area monotone or no ON/OFF separation. |
| **Motif selection** | Sweep \((\beta,\lambda)\)/budget; compute PR, Gini, \(Q\). | Broadcast↔modular transition with predicted trends. | No systematic motif change vs parameters. |

All three are implemented in `scripts/` with CSV/PNGs in `results/`.

---

## 6. Holonomy analogs (ring, shear, sidebands)

**Adiabatic redshift (lab FLRW analog)**  
A ring of radius \(R(t)\) (index \(n_{\rm eff}\) approx. const.):  
\[
m\lambda(t)=n_{\rm eff}\,2\pi R(t)\quad\Rightarrow\quad
\ln\frac{\lambda}{\lambda_{\rm em}}=\int \frac{\dot R}{R}\,dt
\]
Slope ≈ 1 for \(\ln(\lambda/\lambda_{\rm em})\) vs \(\int \dot R/R\).

**Shear analog (anisotropy):** small ellipticity \(R(\theta,t)=R_0(t)[1+\epsilon\cos2(\theta-\theta_0)]\) induces mode split  
\(\Delta\omega/\omega \approx \epsilon\cos2(\phi_m-\theta_0)\).

**Non-adiabatic history:** radius modulation \(R(t)=R_0[1+\delta\cos\Omega t]\) yields sidebands at \(\omega_m\pm\Omega\) with amplitude \(\propto \delta\).

> These analogs keep our “memory as holonomy” language alive, but they’re **separate from** the GP manuscript.

---

## 7. Run the code / Repro

```bash
# Environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Ringing boundary (full GP)
python scripts/run_phase_sweep.py \
  --alphas "0.1,0.3,0.6,0.9" --etas "0.01,0.03,0.05,0.08" \
  --T 150 --M 20 --out_dir results/phase

# Hysteresis resonance
python scripts/run_hysteresis.py \
  --alpha 0.4 --eta 0.06 --lam 0.01 --T 200 --amplitude 0.02 \
  --out_dir results/hysteresis

# Motif selection
python scripts/run_motif_sweep.py --out_dir results/motif

# FAST surrogate (AR(2) proxy for ringing map)
python scripts/run_phase_map_surrogate.py \
  --alphas "0.1,0.4,0.8" --etas "0.02,0.05,0.08" --T 150 \
  --out_dir results/phase_map_surrogate

# Tests
pytest -q


⸻

8. Scope & non-claims
	•	We do not claim a finished theory of consciousness.
	•	We do claim a testable information-theoretic adaptation principle with specific signatures.
	•	Bio/cosmology anchors are metaphors/analogs guiding intuition and experiments, not proofs of causation.

⸻

9. Language map (metaphor ↔ math)
	•	“Holonomic memory” ↔ path-dependent integrals: (\exp!\int\mathcal A) (connection).
	•	“Emotional curvature” ↔ curvature two-form: (\mathcal F=d\mathcal A+\mathcal A\wedge\mathcal A) on a phase-connection over oscillators.
	•	“Awareness-capacity” ↔ ability to retain/integrate phase/history (redundancy, (\Phi_{\rm wit}), (\tau_{\rm geom})).
	•	Motto: metaphor aims; math stabilizes; experiment decides.

⸻

Appendix A. Glossary
	•	Witness / witness flux ((\Phi_{\rm wit})) — rate of growth of total MI (\sum_k I(X:F_k)).
	•	Redundancy (R_X^\delta) — count of fragments with near-complete records of (X).
	•	Geometric Plasticity (GP) — adaptive law for (\mathbf g) driven by witnesses under constraints.
	•	Loop gain (K) — dimensionless product predicting ringing onset.
	•	PR / Gini / (Q) — motif metrics: participation ratio, inequality, modularity proxy.
	•	Holonomy — path-dependent phase/invariant from transporting along a connection.

⸻

Appendix B. Literature anchors (stub)
	•	Environment as witness / Quantum Darwinism (Zurek et al.).
	•	Information geometry (Fisher/QFI).
	•	Hysteresis in dynamical systems; loop-area scaling.
	•	Gauge-coupled Kuramoto and geometric phases.
	•	Spectral geometry & holonomy (Berry phase; FLRW transport).
(Full citations in docs/whitepaper/.)

