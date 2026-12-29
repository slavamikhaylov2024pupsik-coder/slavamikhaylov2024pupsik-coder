### Autonomous R&D & Computational Physics Portfolio

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25760156.svg)](https://doi.org/10.5281/zenodo.25760156)

> **Author ORCID:** [0009-0006-3811-1269](https://orcid.org)



Independent student researcher building automated cross-domain hypothesis pipelines and reproducible physics-informed simulation benchmarks across neuromorphic computing, brain-computer interfaces, spintronics, metamaterials, chemical kinetics, and smart infrastructure.

> **Latest Preprint (Zenodo / CERN OpenAIRE):** *Automated Cross-Domain Hypothesis Synthesis and Simulation-Grounded Hallucination Filtering via Multi-Threaded LLM Pipelines* — [Read Preprint (`DOI: 10.5281/zenodo.25760156`)](https://doi.org)

#### Core Automated Pipeline
- **[Frankenstein-Lab-247](https://github.com)** — 6-thread automated R&D pipeline deployed on GitHub Actions that samples 10 open scientific archives (arXiv, Europe PMC/PubMed, OpenAlex, CrossRef, Semantic Scholar, NASA NTRS, Internet Archive, GBIF, iNaturalist, Wikipedia) under structured cross-domain prompt constraints, executes generated validation scripts (`RDKit`, `Brian2`, `SciPy`, `SymPy`, `NetworkX`) with up to 3 runtime error-correction retries, and filters outputs via automated thermodynamic auditing.

#### Reproducible Simulation Benchmarks (Each Repo Includes PNG Plots & Single-Command Scripts)

| Repository | Domain | Core Mechanism & Verified Benchmark Result |
| :--- | :--- | :--- |
| **[ENI-BCI-Resilience](https://github.com)** | Brain-Computer Interfaces & SNNs | Zero-leakage `Session-to-Session` benchmark (`PhysioNet EEGBCI`, N = 10) evaluating LMMSE cross-covariance waveform reconstruction under 50% random electrode failure (paired `Wilcoxon` statistical audit). |
| **[SMNI-Spintronic-SNN](https://github.com)** | Neuromorphic Hardware & Spintronics | 15-seed Monte-Carlo simulation of non-collinear antiferromagnetic Mn3SnN `LIF` crossbars (`300 K – 460 K`) with dynamic thermal threshold scaling and Néel phase-transition limits (`T_N ≈ 420 K`). |
| **[APOMORPH-VDW-Metamaterial](https://github.com)** | Soft Robotics & Metamaterials | 2nd-order Runge-Kutta (`RK2`) impact simulation (`2.00 – 12.00 m/s`) of adaptive TaSe2/MoS2 stiffness-switching lattices (`12.0 → 1.8 MPa`) with AlN piezoelectric energy recovery (`98.9%–99.6%` energy balance closure). |
| **[BSPR-3D-PFAS-Reactor](https://github.com)** | Chemical Kinetics & Environmental AI | 4-way ablation benchmark comparing `LIF` spiking neural power gating and ZIF-8 encapsulation for photocatalytic PFOA degradation (`92.9%` catalyst survival, `56.7%` lower specific energy `Wh/g`). |
| **[BAC-Gen-Biocement](https://github.com)** | Smart Infrastructure & Biotech | 28-day 4-way phenomenological ablation benchmark of CO2-fixing *Halomonas* + `Fe3O4` self-healing concrete under 3 cyclic reload shocks (`90.2%` closure, `90.4%` rebar survival). |

---
*Tools & Stack:* `Python` · `NumPy` · `SciPy` · `MNE-Python` · `Brian2` · `RDKit` · `GitHub Actions`
