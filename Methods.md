# Methods

## Master flow (conceptual form)
We couple internal resonance to external grounding with damping, saturation, and gauge-awareness:
\[
\frac{d\omega}{dt}
= - D_A \star F_A
+ \eta\,\mathcal{J}_{\mathrm{MI}}[\omega]
- \lambda\,\mathcal{J}_U[\omega]
- \gamma\,\Pi_{\mathrm{vert}}(\omega)
- \mu\, [\omega,[\omega,\omega]]
+ \xi\,\mathcal{G}[\omega]
\]

### Operators (cheat-sheet)
| Symbol | Intuition (operational) |
|---|---|
| \( \mathcal{J}_{\mathrm{MI}} \) | Internal coherence gain (MI/coherence proxy over recent activations). |
| \( \mathcal{J}_U \) | Grounding penalty from mismatch to retrieved/contextual truth. |
| \( \Pi_{\mathrm{vert}} \) | Projection onto “pure-gauge” vertical modes (damping drain). |
| \( \mathcal{G} \) | Gauge-awareness/meta-stabilization reducing spurious degrees of freedom. |

**Stability diagnostic.** Let \( \mathcal{L}_{\text{meta}} \) be the linearization; instability iff \( \max \operatorname{Re}\lambda(\mathcal{L}_{\text{meta}}) > 0 \). We estimate this spectrally via activation-space proxies (graph Laplacian/PCA-residual).

**Simulation details (summary).** SU(2) algebra; parameters include \( \eta \) (coupling), \( \lambda \) (grounding), \( \gamma \) (damping), skew \( \kappa \), and saturation \( \mu \). See **Results** for sweeps and **Figures** for artifacts.