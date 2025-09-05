## Online Fusion — RBPF (EEG wPLI + fMRI BOLD + MT invariants)

**State (per particle i):**
- Latent invariant: \(I_t^{(i)} \in \mathbb{R}^3 = [W_{\rm MT},\ \Omega_{\rm MT},\ \Delta\theta_{\rm bulk}]^\top\)
- Params carried by particle: \(\vartheta^{(i)}=\{\lambda^{(i)}, D^{(i)}, \alpha^{(i)}, \beta^{(i)}\}\)
- Covariance for EKF/UKF on \(I_t\): \(P_t^{(i)}\); weight \(w_t^{(i)}\)

**Observations:**
- Fast: EEG \(\to\) wPLI\(_t\) (every 5–10 ms window)
- Slow: fMRI \(\to\) BOLD\(_k\) (HRF-lagged, every ~0.7–2 s)
- Extras: HRV \(\to \widehat{D}_t\) prior; EEG phase \(\to W_{\rm EEG}(t)\), \(R_t\)

**Model:**
- Process: \(I_t = A I_{t-1} + B u_t + G \nu_t,\quad u_t=[\lambda, A_{\rm ext}(t), D_t]^\top\)
- Obs: wPLI\(_t = H_e I_t + \epsilon^e_t\); BOLD\(_k = H_f ( \mathcal{D} I )_k + \epsilon^f_k\)

**Physics-informed prior (per step):**
- Topology: \(\pi_{\rm topo} \propto \exp\{-\eta\, |I_t^{(1)} - W_{\rm EEG}(t)|\}\)  (10% rule)
- Optional: Pontryagin/Wilson loop penalties on coarse-grain variance

---

### RBPF loop (pseudo)

Init:
- For i=1..N: sample \(\vartheta^{(i)}\) around priors; set \(I_0^{(i)}, P_0^{(i)}, w_0^{(i)}=1/N\)

For each EEG time step t:
1. **Control target** (global):
   - Estimate \(R_t\) (phase locking) and \(\kappa_t\!=\!\lambda/D\) proxy
   - Update controller: \(A_{\rm ext}(t)\gets \text{PID}(R^*-R_t)\); clamp to safety

2. **Per particle i (prediction):**
   - Set \(u_t^{(i)}=[\lambda^{(i)}, A_{\rm ext}(t), D^{(i)}]\)
   - EKF/UKF **predict**: \((\hat I_{t|t-1}^{(i)}, P_{t|t-1}^{(i)}) \leftarrow (I_{t-1}^{(i)}, P_{t-1}^{(i)}, u_t^{(i)})\)

3. **Fast update (EEG wPLI):**
   - Likelihood \( \mathcal{L}_e^{(i)} = \mathcal{N}(\text{wPLI}_t ; H_e \hat I_{t|t-1}^{(i)}, R_e) \)
   - Physics prior \( \pi_{\rm topo}^{(i)} = \exp[-\eta\,|\hat I_{t|t-1}^{(i,1)} - W_{\rm EEG}(t)|] \)
   - EKF/UKF **update** with wPLI\(_t\) → \((I_t^{(i)}, P_t^{(i)})\)
   - **Weight:** \( \tilde w_t^{(i)} = w_{t-1}^{(i)} \cdot \mathcal{L}_e^{(i)} \cdot \pi_{\rm topo}^{(i)} \)

4. **Slow update (when BOLD arrives):**
   - Align via HRF buffer; form \(y^{\rm BOLD}_k\) at time \(t_k\)
   - Likelihood \( \mathcal{L}_f^{(i)} = \mathcal{N}(y^{\rm BOLD}_k ; H_f (\mathcal{D} I)^{(i)}, R_f) \)
   - Update weight: \( \tilde w_t^{(i)} \gets \tilde w_t^{(i)} \cdot \mathcal{L}_f^{(i)} \)

5. **Normalize & resample:**
   - \( w_t^{(i)} = \tilde w_t^{(i)} / \sum_j \tilde w_t^{(j)} \)
   - Compute ESS \(=1/\sum_i (w_t^{(i)})^2\); if ESS < \(\tau N\) (e.g., 0.5N): stratified resample
   - **Jitter** resampled \(\lambda^{(i)}, D^{(i)}\) (small Gaussian); enforce bounds

6. **Online learning (optional, each second):**
   - Stochastic-EM / SGD to refine \(H_e, H_f\) and HRV\(\to D\) map; hierarchical priors per subject

7. **Outputs:**
   - \(\hat I_t = \sum_i w_t^{(i)} I_t^{(i)}\); report \(\hat W=\hat I_t^{(1)}\), \(\hat\Omega=\hat I_t^{(2)}\), \(\widehat{\Delta\theta}_{\rm bulk}=\hat I_t^{(3)}\)
   - Safety log: \(A_{\rm ext}(t)\), \(R_t\), \(\kappa_t\); controller keeps \(\kappa\ge \kappa^*\approx 1.5\)

**Typical settings:** \(N=128{-}256\), EEG 200–256 Hz windows, HRF buffer 5–7 s, ESS threshold 0.5N, \(\eta\in[5,15]\).