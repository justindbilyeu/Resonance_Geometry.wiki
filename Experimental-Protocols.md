# Experimental Protocols

**Detailed procedures for testing Geometric Plasticity predictions**

-----

## Overview

This page provides specific, reproducible protocols for testing the key predictions of Geometric Plasticity theory. All protocols include clear success/failure criteria, statistical power analysis, and control procedures.

**Status**: Protocols under development. Results to be reported with equal emphasis on positive and negative findings.

-----

## Protocol 1: Ringing Boundary Validation

### Objective

Test the GP prediction that systems exhibit oscillatory instability at a critical gain threshold determined by Hessian eigenvalue analysis.

### System: Coupled Electronic Oscillators

**Equipment Required**:

- Network of 3-10 phase-locked loop (PLL) circuits
- Programmable coupling strength control (voltage-controlled resistors)
- High-resolution frequency measurement (< 1 Hz precision)
- Real-time data acquisition system (> 1 kHz sampling)

**Experimental Parameters**:

- Coupling gain K = ηγ (variable from 0.01 to 10.0)
- Network topologies: chain, ring, complete graph
- Frequency range: 100 Hz - 10 kHz

### Procedure

**Phase 1: Baseline Characterization**

1. Measure individual oscillator frequencies without coupling
1. Verify phase-lock stability for each topology
1. Calibrate coupling strength vs control voltage relationship
1. Establish noise floor and measurement precision

**Phase 2: Critical Gain Measurement**

1. Start with K = 0.01 (well below predicted threshold)
1. Increase K in steps of 0.05
1. At each step:
- Wait 100 periods for equilibration
- Record 1000 periods of phase data
- Compute power spectral density
- Check for frequency splitting or broadening
1. Continue until clear oscillatory behavior emerges
1. Repeat with decreasing K to check for hysteresis

**Phase 3: Theoretical Comparison**

1. Compute theoretical K_c from graph Laplacian eigenvalues
1. Compare with measured transition point
1. Statistical analysis of agreement across topologies

### Success Criteria

**Primary hypothesis**: K_c(measured) = K_c(theory) ± 10%

**Secondary predictions**:

- Sharp transition from damped to oscillatory behavior
- Frequency of oscillation matches theoretical dispersion relation
- Network topology dependence follows Laplacian eigenvalue prediction

### Failure Criteria

Protocol fails if:

- No clear transition observed in range K ∈ [0.01, 10.0]
- Transition point differs from theory by > 25% consistently
- Oscillatory behavior appears below theoretical threshold

### Statistical Analysis

**Power calculation**: N = 30 trials per topology required for 80% power to detect 10% effect size (α = 0.05)

**Primary analysis**: One-sample t-test of (K_measured - K_theory)/K_theory against null hypothesis of 0

**Secondary analysis**: ANOVA across network topologies

-----

## Protocol 2: Information Coupling Validation

### Objective

Test whether coupling strength actually adapts based on mutual information as predicted by GP dynamics.

### System: Adaptive Kuramoto Network

**Equipment Required**:

- Digital signal processor for real-time MI computation
- Programmable oscillator network (FPGA-based)
- Information source with controllable statistics
- High-speed data logging (> 10 kHz per channel)

**Experimental Design**:

- 8-node Kuramoto network with adaptive coupling
- External information input I(t) with programmable MI
- Real-time coupling adaptation: ġ ∝ [Ī - λg - βLg]

### Procedure

**Control Experiment**:

1. Fixed coupling strengths (no adaptation)
1. Measure baseline synchronization vs coupling strength
1. Establish null distribution for MI measurements

**Adaptive Experiment**:

1. Initialize with small random coupling strengths
1. Apply information input with known MI structure
1. Allow coupling to adapt according to GP dynamics
1. Measure:
- Coupling evolution g(t)
- Mutual information I(t) between nodes
- Synchronization order parameter
- Witness field dynamics Ī(t)

**Test Conditions**:

- High MI input: I(t) with strong correlations
- Low MI input: I(t) with weak correlations
- Null condition: I(t) = white noise
- Control: Fixed couplings with same inputs

### Success Criteria

**Primary prediction**: Coupling strengths increase along high-MI pathways

**Quantitative test**: Correlation between Δg and MI > 0.5 (p < 0.01)

**Secondary predictions**:

- Faster convergence to synchronized state for high-MI inputs
- Witness field Ī(t) tracks information input I(t) with characteristic timescale 1/A

### Failure Criteria

- No correlation between coupling evolution and MI
- Adaptive network performs worse than optimized fixed couplings
- Witness dynamics don’t follow predicted exponential relaxation

-----

## Protocol 3: ITPU Hardware Validation

### Objective

Benchmark information-theoretic processing unit against CPU/GPU implementations.

### Test Cases

**Mutual Information Computation**:

- Dataset sizes: 10³ to 10⁶ samples
- Dimensionalities: 2D to 20D
- Ground truth: Analytical MI for multivariate Gaussian

**k-Nearest Neighbor Statistics**:

- Point sets: 10³ to 10⁵ points
- Metrics: Euclidean, Manhattan, custom
- Validation against sklearn implementations

**Streaming Entropy**:

- Data rates: 1 kHz to 1 MHz
- Window sizes: 100 to 10,000 samples
- Accuracy vs computational latency tradeoffs

### Performance Metrics

**Throughput**: Effective GB/s for MI computation
**Accuracy**: Mean absolute error vs analytical solutions
**Latency**: Real-time processing delay
**Power efficiency**: Operations per watt

### Success Criteria

**Performance targets**:

- 10× speedup over optimized CPU implementation
- < 5% accuracy degradation vs reference implementations
- Real-time processing for streaming data up to 100 kHz

-----

## Protocol 4: Biological System Tests (Exploratory)

### Objective

Investigate whether GP-like dynamics appear in biological systems.

**Status**: Highly speculative. Included for completeness but with low confidence.

### System: Microtubule Networks

**Experimental Approach**:

- In vitro microtubule polymerization assays
- External electromagnetic field modulation
- High-resolution fluorescence microscopy
- Spectroscopic measurement of coherence properties

**Measurements**:

- Polymerization/depolymerization rates
- Spatial correlation functions
- Response to periodic driving
- Temperature and ionic strength dependence

### Success Criteria

**Minimal requirement**: Reproducible, statistically significant response to controlled perturbations

**GP-specific predictions**:

- Oscillatory instability at predicted field strengths
- Hysteresis in response curves
- Information-dependent adaptation timescales

### Critical Notes

**This protocol is highly speculative** and included primarily to document the full scope of potential applications. Positive results would require extensive replication and control experiments before drawing connections to GP theory.

**Priority**: Low. Focus resources on electronic and computational validation first.

-----

## General Experimental Guidelines

### Data Management

- All raw data archived with metadata
- Analysis code version-controlled
- Negative results documented and published
- Reproducibility package for each protocol

### Statistical Requirements

- Pre-registered analysis plans
- Multiple comparison corrections
- Effect size reporting
- Confidence intervals for all estimates

### Quality Control

- Calibration procedures documented
- Control experiments for each protocol
- Blind analysis where feasible
- Independent replication encouraged

### Reporting Standards

- Results reported regardless of statistical significance
- Method sections sufficient for replication
- Raw data and analysis code made available
- Limitations and potential confounds discussed

-----

*These protocols represent our best current understanding of how to test GP predictions empirically. They will be updated based on pilot studies and community feedback. The goal is definitive validation or falsification, not confirmation of preconceived notions.*