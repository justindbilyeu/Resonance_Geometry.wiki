## Pilot Prereg v0.1 — Holonomy-Guided Recall (EEG/TMS/VR)

**Objective.** Test whether closed-loop fields can “flatten” experiential geometry (phase loops) and improve recall.

**Hypotheses (H):**
- **H1 (Holonomy):** Active stimulation reduces loop twist: |W|_active < |W|_sham, Δθ_active ↓, Ω_active ↓.
- **H2 (Behavior):** Recall sensitivity improves: d′_active > d′_sham.
- **H3 (Complexity):** PCI_active > PCI_sham; entropy drops: H_VM, spec-entropy, perm-entropy ↓.
- **H4 (Threshold):** Transition at κ≈1 (SNR≈1); stable recall when κ≥κ*≈1.5 (R≈0.6).

**Design.** Within-subject, randomized, double-blind **crossover** (Active vs Sham). N=20 (pilot).

**Participants.** Adults 18–65; exclude epilepsy, metallic implants, seizure history. IRB + consent.

**Tasks.** (i) Calm baseline; (ii) Recall (word-pairs / autobiographical cues); (iii) Paradox task (incongruent primes).

**Stimulation/Control.**
- **A_ext**: phase-locked TMS/PEMF (default 40 Hz; paradox band ≥70 Hz) + optional VR memory cues.
- **Controller target:** $begin:math:text$R^*= \\max(R_{base}+0.1,\\,0.55)$end:math:text$; maintain $begin:math:text$\\kappa=\\lambda/D \\ge 1.5$end:math:text$.
- **Online noise:** $begin:math:text$\\hat{D}$end:math:text$ from Var(Δθ)/(2Δt) fused with HRV (LF/HF) via per-subject weights (EKF).

**Signals & Metrics.**
- **EEG** (ear-EEG ok): band-pass → Hilbert phase θ(t);  
  $begin:math:text$\\Delta\\theta = \\phi_u(T)-\\phi_u(0)$end:math:text$, $begin:math:text$W=\\Delta\\theta/2\\pi$end:math:text$, Berry proxy Ω (phase–amp loop area).
- **Complexity:** PCI; H_VM (von Mises), spectral entropy, permutation entropy.
- **Autonomic:** HRV LF/HF (PPG).  
- **Behavior:** d′ (old/new or cued-recall), RT.

**Analysis.**
- **Primary endpoints:** $begin:math:text$|W|_{active} < |W|_{sham}$end:math:text$, $begin:math:text$d′_{active} > d′_{sham}$end:math:text$.
- **Bayes HB model** (subject-level priors; federated-ready).  
  Success if $begin:math:text$P(d′_{active}-d′_{sham}>0)\\ge0.95$end:math:text$ and $begin:math:text$P(|W|_{active}<|W|_{sham})\\ge0.95$end:math:text$.
- **Manipulation check:** $begin:math:text$\\hat{\\kappa}$end:math:text$ crosses 1 at paradox; controller holds $begin:math:text$\\hat{\\kappa}\\ge1.5$end:math:text$.

**Artifacts & Sleep.**
- Stagewise baselines (N2/N3/REM if sleep involved); EMA drift.  
- Rejection: IMU gating + spectral kurtosis + one-class SVM / autoencoder.

**Safety.** TMS within clinical guidelines; VR cybersickness screen; opt-out anytime. No covert monitoring.

**Reproducibility.** Pre-register; share code/params; store only de-ID features; on-device processing where possible.

**Notes.** von Mises link: $begin:math:text$p(\\theta)\\propto e^{\\kappa\\cos(\\theta-\\mu)}$end:math:text$, $begin:math:text$R=I_1(\\kappa)/I_0(\\kappa)$end:math:text$; boundary at $begin:math:text$\\kappa\\approx1$end:math:text$.