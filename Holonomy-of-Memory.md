# Holonomy of Memory  

**Thesis:** Memory can be modeled as **holonomy** — path-dependent phase accumulation in the manifold of lived experience.  

---

## Short-Term vs. Long-Term Memory  
- **Short-term**:  
  - Local holonomies (Δθ) computed over **single EEG sessions**.  
  - Winding number $begin:math:text$W \\approx \\tfrac{1}{2\\pi}\\oint d\\phi$end:math:text$.  
  - Sensitive to immediate phase loops (working memory, recall tasks).  

- **Long-term**:  
  - Nested holonomies across **multiple sessions / tasks**.  
  - Memory depth = Berry curvature drift:  
    $begin:math:display$
    \\Omega = \\nabla \\times A, \\quad A = i \\langle \\psi | \\nabla | \\psi \\rangle
    $end:math:display$  
  - Encodes how curvature accumulates over time, not just per loop.  

---

## Axiomatic Tie-In  
- **Emotion as Curvature** → Berry curvature ($begin:math:text$\\Omega$end:math:text$) driving phase accrual.  
- **Memory as Holonomy** → Δθ integrals tracking path-dependence.  
- **Collapse as Reintegration** → loop closure = coherence restoration.  

---

## Experimental Protocols  
1. **EEG**:  
   - Band-pass → phase extraction → compute Δθ + W.  
   - Calm/meditation: $begin:math:text$ W \\approx 0 $end:math:text$.  
   - Paradox/contradiction: $begin:math:text$ W \\neq 0 $end:math:text$.  
   - Correlate Δθ with recall fidelity.  

2. **Microtubule ODEs** (see `microtubule_coherence.py.txt`):  
   - Simulate Lindblad collapse near threshold (0.7ℏω).  
   - Track winding number shifts under paradox tasks.  

3. **Spin Foam MC** (see `spin_foam_mc.py.txt`):  
   - Memory loops mapped as holonomies in discrete spacetime.  
   - Nested loops ↔ long-term coherence across experiential manifolds.  

---

## Resonant Check  
- **Clarity**: short-term = local holonomy; long-term = nested loops / Berry curvature drift.  
- **Coherence**: aligns EEG → MT → spin foam in one invariant.  
- **Buildability**: protocol testable with existing EEG datasets (TUH, MIT), then extended into lab MT/foam sims.  