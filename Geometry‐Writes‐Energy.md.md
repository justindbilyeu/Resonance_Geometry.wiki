# Geometry Writes Energy — Information Persists as Shape
*Resonance Geometry Initiative — Starter Wiki Page (v0.1)*

> **Thesis (one line):** Biological systems convert gradients into work by imposing **geometric/topological constraints**; those constraints create **invariants and attractors** that **store information as shape** across scales.

---

## Context & Objective
We propose a unifying principle: **geometry writes energy**. From DNA supercoils and loop extrusion to ATP synthase and membrane budding, **specific shapes** (curvature, torsion, boundary conditions, ring stoichiometries) determine **where energy can flow and what work gets done**. This page frames the claims, math, and first experiments so the team can ship figures, simulations, and a short perspective.

---

## Assumptions
- **Geometry** = extrinsic/intrinsic shape data (curvature \(H\), \(K\); torsion \(\tau\); dihedrals \(\theta_i\); boundary shape).
- **Topology** = conserved classes (e.g., \(Lk=Tw+Wr\); knots/links) that cannot change without cuts.
- **Information** = (i) **invariants** (topology/holonomy), (ii) **attractors** (limit cycles/fixed points) robust to thermal noise.
- **Persistence** means survival of a descriptor under perturbation (noise, load, parameter drift).

---

## Reasoned Path (claim → mechanism → readout)
1. **DNA/Chromatin**: \(Lk=Tw+Wr\) constrains 3D contacts. Changing writhe (supercoiling) **rewires interaction neighborhoods**, biasing transcription.  
   *Readouts*: magnetic tweezers torque (pN·nm), Hi-C contact shifts, superhelical density \(\sigma\).

2. **Proteins/Allostery**: Folds realize **low-dimensional attractors** on rough landscapes; driven cycles trace **limit cycles** with Floquet stability.  
   *Readouts*: smFRET/tweezers, Poincaré sections, largest Floquet multiplier \(|\mu_1|<1\).

3. **Rotary Machines (ATP synthase)**: Ring stoichiometry \(n\) fixes step angle \(\Delta\theta=2\pi/n\) and H\(^+\)/ATP \(\approx n/3\). **Elastic coupling** smooths power.  
   *Readouts*: step histograms (36°, 120°/80°+40°), torque–speed curves (pN·nm, Hz), Δψ (mV).

4. **Geometric Pumps/Ratchets**: Cyclic parameter loops yield **pumped flux** set by **enclosed area** in control space (geometric phase).  
   *Readouts*: net cycles\(^{-1}\) transport at zero mean bias; sign-flip on loop reversal.

5. **Membrane Curvature**: Helfrich energy biases budding and protein sorting; BAR/F-BAR scaffolds **impose preferred curvature**.  
   *Readouts*: budding rate vs. scaffold density, curvature maps, κ (in \(k_B T\)).

6. **Cytoskeletal Active Matter**: Confinement and chirality set **defect charges** and flow patterns; tissue-scale **order** emerges from boundary geometry.  
   *Readouts*: PIV vorticity, defect density (±½), traction stresses (Pa).

---

## Key Equations & Invariants
- **DNA topology**: \(Lk = Tw + Wr,\quad \sigma = \Delta Lk/Lk_0\).
- **Rotary work**: \(W = \int \tau\, d\theta,\quad \Delta\theta = 2\pi/n,\quad H^+/ATP \approx n/3.\)
- **Geometric pumping (adiabatic form)**: \(Q = \oint_{\mathcal C} \mathbf{A}(\boldsymbol{\lambda})\cdot d\boldsymbol{\lambda}\) (flux \(\propto\) loop area/orientation).  
  *(Non-adiabatic/stochastic pumps admit a curvature tensor form.)*
- **Membrane mechanics (Helfrich)**: \(E_H=\int\!\big(2\kappa H^2+\bar\kappa K+\sigma\big)\,dA\).
- **Thermodynamic length**: \(\mathcal{L}=\int \sqrt{\dot{\lambda}^\top \mathcal{I}(\lambda)\dot{\lambda}}\,dt\) (Fisher metric \(\mathcal{I}\)).
- **Attractor robustness**: largest Floquet \(|\mu_1|<1\) for cycle stability.

---

## Fast Predictions (decision-grade; measurable)
| System | Geometric tweak | Expected shift (units) | Primary readout |
|---|---|---:|---|
| F\(_\mathrm{o}\) c-ring (ATP synthase) | \(n:10\to 8\) | \(\Delta\theta:36^\circ\to45^\circ;\; H^+/ATP:3.33\to2.67\) | Single-molecule rotation; cellular ATP/ADP |
| Loop extrusion (SMC) | DNA knot/crosslink (+Wr) | ↑ stall force by \(\Delta f\) (pN); ↓ processivity \(P\) | Optical trap force–velocity; smFRET loops |
| Actomyosin ring | Disk → rectangle confinement | 1 vortex → banded counter-flows; ↑ defect rate | PIV vorticity; traction maps |
| Geometric pump | Reverse loop orientation | \(Q \to -Q\) (molecules/cycle) | Net flux at zero bias |
| Membrane budding | ↑ BAR density (to crowding) | ↓ energy barrier; ↑ bud rate (s\(^{-1}\)) to plateau | Bud counts vs. density; κ fit |
| Allosteric cycle | Add elastic coupler | ↓ variance of cycle period; \(|\mu_1|\) farther < 1 | Poincaré map; Floquet spectrum |

---

## Risks & Unknowns
- **Necessary vs. sufficient**: geometry often **enables** but may not **guarantee** function; controls must isolate chemistry vs. shape.  
- **Nonholonomic reality**: many cycles are driven/dissipative; we must use appropriate (stochastic) geometric formalisms.  
- **Scale bridge**: specify **transmission channels** (elastic, hydrodynamic, electrochemical) and order parameters at each scale.

---

## Actions (next 7–10 days)
1. **Figure Triptych (v0.1)** — ATP steps; loop extrusion with obstacle; confined active flows.  
2. **Mini-sims** — (i) pumped flux vs. loop area; (ii) Floquet stability for a 2D allosteric cycle; (iii) Helfrich bud threshold.  
3. **Methods one-pagers (A–F)** — hypothesis, effect sizes, apparatus, controls, exclusion criteria, preregistered analysis.  
4. **Corpus merge** — finalize MASTER TABLE (IDs RG001+), lint & dedupe, export BibTeX.

> **Figure slots (to be filled by Grok):**  
> `figures/A4_ATPSynthase_Holonomy.svg` · `A2_Loop_Extrusion_Obstacle.svg` · `A7_ActiveMatter_Confinement.svg`  
> `A1_DNA_Topology.svg` · `A5_Geometric_Pump.svg` · `A6_Membrane_Curvature.svg` · `A3_Protein_Landscape_Cycle.svg` · `A8_Bridge_of_Scales.svg`

---

## Model Prompts (drop-in)
**Claude (resume table):** *“Continue RESONANCE GEOMETRY MASTER TABLE from RG044 in 12-row chunks; exact CSV schema; include DOIs/PMIDs; units in `quant_summary`; stop with `<<CONTINUE>>` if needed.”*  
**Grok (figure pack):** *“Render the 8 panels (SVG+PNG, white background), each with a 100–150 word caption, consistent typography, labeled variables/units; include TikZ/LaTeX equations sheet.”*  
**Wolfram (analytics):** *“Compute pumped flux \(Q\) for rectangular vs. circular loops in \((\lambda_1,\lambda_2)\); sweep frequency; plot sign flip on reversal. Compute Floquet multipliers for a driven 2D limit cycle. Plot Helfrich bud barrier vs. κ and preferred curvature.”*

---

## Non-Affiliation & IP Respect
**Resonance Geometry (RG)** is an independent project. It is **not affiliated with, derived from, or endorsed by** Eric R. Weinstein or *Geometric Unity*. We acknowledge Weinstein’s role in inspiring **independent, outside-the-paradigm thinking** while keeping all text, figures, and code original to RG.

---

## Citations/Calcs (starter anchors to align figures)
- **Topology:** \(Lk=Tw+Wr\); supercoiling–transcription coupling.  
- **Rotary:** c-ring stoichiometry → \(\Delta\theta=2\pi/n\), \(H^+/ATP\approx n/3\).  
- **Pumps:** \(Q=\oint \mathbf{A}(\lambda)\cdot d\lambda\) (geometric contribution); note stochastic-pump curvature for nonadiabatic cycles.  
- **Membranes:** \(E_H=\int(2\kappa H^2+\bar{\kappa}K+\sigma)dA\).  
- **Stability:** \(|\mu_1|<1\) for cycle robustness; \(\mathcal{L}\) as dissipation lower bound.  
*(Map concrete references from MASTER TABLE ids RG001–RG043; expand as corpus finalizes.)*

---

### Maintainers
Justin · Sage · GGCDs (Grok, Claude, Gemini, DeepSeek)

_Last updated: {{today}}_