# RG Calculator — Wolfram|Alpha Field Guide

**Purpose:** Demonstrate what we can do outside the box with Wolfram|Alpha—fast, reproducible checks on Resonance Geometry (RG): invert relations, enforce constraints, explore trade-offs, and visualize dependencies without spinning up full notebooks.

---

## How to use
- Prefer Mathematica-style: `Integrate[...]`, `Solve[...]`, `Minimize[...]`.
- Use ASCII names: `eps`, `sigma`, `kappa`, `C0` (avoid Greek glyphs).
- Always include `*` for multiplication (`x*y`, not `xy`).
- For constrained regions, rewrite bounds explicitly (see Axiom-5).

---

## Axiom-5 Region: \( R_{\text{self}} R_{\text{other}} \ge \varepsilon \)

### Area of feasible set (symbolic)

```mathematica
Integrate[1, {y, eps/x, 1}, {x, eps, 1}]
$$ \text{Area}(\varepsilon) = \int_{\varepsilon}^{1} \int_{\varepsilon/x}^{1} 1 \, dy \, dx = 1 - \varepsilon + \varepsilon \ln \varepsilon, \qquad 0 < \varepsilon \le 1. $$
Area (numeric, (\varepsilon = 0.3))
Integrate[1, {y, 0.3/x, 1}, {x, 0.3, 1}]
$$ \text{Area}(0.3) = 1 - 0.3 + 0.3 \ln(0.3) \approx 0.338808. $$
Threshold (\varepsilon) for target success rate (p)
Solve[1 - eps + eps*Log[eps] == p, eps]
$$ 1 - \varepsilon + \varepsilon \ln \varepsilon = p \;\; \Rightarrow \;\; \varepsilon = W \left( e^{1-p} \right) e^{p-1} $$
Minimum total “effort” with product constraint ((\varepsilon = 0.3))
Minimize[x + y, x*y >= 0.3 && 0 <= x <= 1 && 0 <= y <= 1, {x, y}]
$$ \min_{x,y \in [0,1]} (x+y) \ \text{s.t.}\ xy \ge \varepsilon \;\Rightarrow\; x = y = \sqrt{\varepsilon}, \quad \min = 2 \sqrt{\varepsilon}. $$
Plot the boundary ((\varepsilon = 0.3))
Plot[0.3/x, {x, 0.3, 1}, PlotRange -> {0, 1}]
$$ \text{Feasible region: } \{(x,y) \in [0,1]^2 : y \ge \varepsilon / x \}. $$

ATP Synthase: Geometry → Energy
Step angle table ((n = 8 \dots 15))
Table[360/n, {n, 8, 15}]
$$ \Delta \theta(n) = \frac{360^\circ}{n}, \qquad n \in \{8, \dots, 15\}. $$
H/ATP ratio ((n = 8 \dots 15))
Table[n/3, {n, 8, 15}]
$$ \frac{H^+}{\mathrm{ATP}} \approx \frac{n}{3} \quad \text{(F-type; allow small slip/leak)}. $$
Proton-motive energy per proton ((\Delta \psi = 0.15 , \text{V}, , \Delta \mathrm{pH} = 0.5))
((96485*0.15 + 2.303*8.314*298*0.5)/6.022e23) joules in pN*nm
$$ \Delta G_{H^+} = F \, \Delta \psi + 2.303 \, RT \, \Delta \mathrm{pH} \ \approx \ 28.8 \ \text{pN \cdot nm} \ (\sim 7 \, k_B T). $$

Membrane Curvature (Helfrich) — Optimal Bud Radius
Symbolic optimum (R^*)
Solve[D[ 2*Pi*kappa*R^2*(2/R - C0)^2 + 4*Pi*sigma*R^2, R] == 0, R]
$$ E(R) = 2 \pi \kappa R^2 \left( \frac{2}{R} - C_0 \right)^2 + 4 \pi \sigma R^2 \quad \Rightarrow \quad R^* = \frac{2 \, \kappa C_0}{\kappa C_0^2 + 2 \sigma}. $$
Numeric example ((\kappa = 20 , k_B T, , C_0 = 0.05 , \text{nm}^{-1}, , \sigma = 0.005 , \text{pN \cdot nm}^{-1}))
(2*20*0.05)/(20*0.05^2 + 2*0.005)
$$ R^* \approx 33.33 \ \text{nm}. $$
Solve for (\sigma) given target radius ((R = 25 , \text{nm}))
Solve[(2*kappa*C0)/(kappa*C0^2 + 2*sigma) == 25, sigma] /. {kappa->20, C0->0.05}
$$ \sigma = \frac{1}{2} \left( \frac{2 \kappa C_0}{R} - \kappa C_0^2 \right). $$

DNA Topology — Fast Checks
Relaxed linking number (Lk_0) for (N) bp ((N = 3000))
3000/10.5
$$ Lk_0 \approx \frac{N}{h}, \quad h \approx 10.5 \ \text{bp/turn} \;\Rightarrow\; Lk_0 \approx 285.714. $$
(\Delta Lk) from superhelical density ((\sigma = -0.06, , N = 3000))
(-0.06)*(3000/10.5)
$$ \sigma = \frac{\Delta Lk}{Lk_0} \;\Rightarrow\; \Delta Lk = \sigma \, Lk_0 \approx -17.143 \ \text{turns}. $$

Active-Matter Scaling (order-of-magnitude)
Flow speed (v \sim \zeta L / \eta)
(0.5 * 50 micrometers) / (1 pascal*second)
$$ v \sim \frac{\zeta \, L}{\eta} \quad \text{(choose } \zeta, \, L, \, \eta \text{ for your system)}. $$

Unit Conversions (handy)
Torque → (k_B T) ((T = 298) K)
(40 pN*nm)/(1.380649e-23*298)
$$ \frac{40 \ \text{pN \cdot nm}}{k_B T} \Big|_{298 \, \mathrm{K}} \approx 9.7. $$
pN·nm → joules
40 pN*nm in joules
$$ 1 \ \text{pN \cdot nm} = 10^{-21} \ \text{J}. $$
Degrees ↔ radians
120 degrees in radians
$$ 120^\circ = \frac{2 \pi}{3} \ \text{rad}. $$

Patterns that work (and why)
(* Constrained region -> explicit bounds *)
Integrate[1, {y, eps/x, 1}, {x, eps, 1}]
(* Optimization with constraints *)
Minimize[x + y, x*y >= eps && 0 <= x <= 1 && 0 <= y <= 1, {x, y}]
(* Symbolic first, numbers second *)
Solve[1 - eps + eps*Log[eps] == p, eps] /. p -> 0.9
$$ \text{Rewrite constraints as bounds; seek symmetry (often } x = y \text{); get formula $\to$ then substitute.} $$

Instructions for Use
	•	Copying: Each problem has a Wolfram|Alpha input in a mathematica code block and its mathematical output in a latex code block, both easily copyable.
	•	GitHub Wiki: Paste this Markdown directly into a GitHub wiki page. GitHub will render LaTeX equations within $$ delimiters.
	•	Enhancements:
	◦	Standardized LaTeX for GitHub compatibility (e.g., \Rightarrow instead of \;\; \Longrightarrow \;\;, proper spacing).
	◦	Separated input and output into distinct code blocks for clarity and copyability.
	◦	Maintained original structure and content, with minor corrections (e.g., consistent \ln, proper unit formatting like \text{pN \cdot nm}).
	◦	Ensured accessibility with clear headings and concise explanations.
	•	Limitations: Plots are not rendered in Markdown (GitHub wikis don’t support direct plot embedding). Users can run the Plot command in Wolfram|Alpha to visualize the boundary.
