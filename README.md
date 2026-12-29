### Autonomous R&D & Computational Physics Portfolio

Independent student researcher building automated cross-domain hypothesis pipelines and reproducible physics-informed simulation benchmarks across neuromorphic computing, brain-computer interfaces, spintronics, metamaterials, and chemical kinetics.

#### Core Automated Pipeline
- **[Frankenstein-Lab-247](https://github.com)** — 6-thread automated R&D pipeline that samples 10 open scientific archives (arXiv, PubMed, NASA NTRS, GBIF, Internet Archive) under structured cross-domain prompt constraints, executes generated validation scripts (`RDKit`, `Brian2`, `SciPy`) with up to 3 syntax/runtime error-correction retries, and filters outputs via automated thermodynamic auditing.

#### Reproducible Simulation Benchmarks (Each Repo Includes PNG Plots & Single-Command Scripts)

| Repository | Domain | Core Mechanism & Verified Benchmark Result |
| :--- | :--- | :--- |
| **[ENI-BCI-Resilience](https://github.com)** | Brain-Computer Interfaces & SNNs | Zero-leakage `Session-to-Session` benchmark (`PhysioNet EEGBCI`, N = 10) evaluating LMMSE cross-covariance waveform reconstruction under 50% random electrode failure (paired `Wilcoxon` statistical audit). |
| **[SMNI-Spintronic-SNN](https://github.com)** | Neuromorphic Hardware & Spintronics | 15-seed Monte-Carlo simulation of non-collinear antiferromagnetic Mn3SnN `LIF` crossbars (`300 K – 460 K`) with dynamic thermal threshold scaling and Néel phase-transition limits (`T_N ≈ 420 K`). |
| **[APOMORPH-VDW-Metamaterial](https://github.com)** | Soft Robotics & Metamaterials | 2nd-order Runge-Kutta (`RK2`) impact simulation (`2.00 – 12.00 m/s`) of adaptive TaSe2/MoS2 stiffness-switching lattices (`12.0 → 1.8 MPa`) with AlN piezoelectric energy recovery (`98.9%–99.6%` energy balance closure). |
| **[BSPR-3D-PFAS-Reactor](https://github.com)** | Chemical Kinetics & Environmental AI | 4-way ablation benchmark comparing `LIF` spiking neural power gating and ZIF-8 encapsulation for photocatalytic PFOA degradation (`92.9%` catalyst survival, `56.7%` lower specific energy `Wh/g`). |

---
*Tools & Stack:* `Python` · `NumPy` · `SciPy` · `MNE-Python` · `Brian2` · `RDKit` · `GitHub Actions`
