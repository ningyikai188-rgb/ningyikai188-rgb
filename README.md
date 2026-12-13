# Yikai Ning

**Undergraduate Student, Department of Engineering, King's College London**  
*General Engineering (3-Year Programme, Penultimate Year)*

[![Academic Email](https://img.shields.io/badge/KCL%20Email-yikai.ning%40kcl.ac.uk-blue?style=flat-square&logo=maildotru)](mailto:yikai.ning@kcl.ac.uk)
[![Personal Email](https://img.shields.io/badge/Personal%20Email-ningyikai188%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ningyikai188@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--0209--9142-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0001-0209-9142)

---

### Research Interests

- **Computational Solid Mechanics & Finite Element Analysis:** Open-source automated 3D/shell FEM workflows (`Gmsh`, `CalculiX`) and thin-walled structural stability (GMNIA).
- **Trustworthy Scientific Machine Learning (SciML):** Surrogate modelling for parametric CAE, physics-informed active learning, and distribution-free uncertainty quantification (Conformalized Quantile Regression).
- **Numerical Verification & Validation (V&V):** Geometry-dependent discretization bias diagnostics, pre-registered reproducible pipelines, and rigorous blind-test benchmarking.

---

### Featured Open-Source Research

#### 1. Same-Mesh Validation & Discretization Bias in Parametric FE Surrogates
**Repository:** [`fead-same-mesh-validation`](https://github.com/ningyikai188-rgb/fead-same-mesh-validation) *(Manuscript submitted to Finite Elements in Analysis and Design)*

- **8,476 completed 3D `C3D10` solves** (`Gmsh` + `CalculiX` / Intel oneMKL PARDISO) across two independent parametric geometries (L-bracket and stepped shaft) plus canonical $K_t$ verification benchmarks.
- Demonstrates how standard same-mesh surrogate validation conceals geometry-dependent discretization bias, supported by **SHA-256 pre-registered analysis pipelines**, a **9-check read-only post-hoc verification suite**, and a **33-paper systematic literature audit (2022–2026)**.

<p align="center">
  <img src="https://github.com/ningyikai188-rgb/fead-same-mesh-validation/blob/main/figures/fig3_h1_concealment_and_controls.png?raw=true" alt="Same-mesh validation concealment and control benchmarks" width="88%" />
</p>

#### 2. Multi-Mode Buckling & Safe Surrogate Modelling of Cold-Formed Steel Columns *(Ongoing)*
- Built a unified open-source `Gmsh` + `CalculiX` multi-mode GMNIA pipeline validated 1:1 against 24 physical column tests (408/408 converged runs; mean $P_{\text{num}}/P_{\text{exp}} = 0.969$, CoV 5.37%).
- Developing physics-informed active learning and stratified one-sided **Mondrian Conformalized Quantile Regression (CQR)** in `PyTorch` for conservative lower-bound structural design against EN 1993-1-14 and AS/NZS 4600 DSM. *(Code to be released upon manuscript submission.)*

---

### Technical Stack

- **Simulation & Meshing:** `CalculiX` (`C3D10`, `S4`, `S8R`), `Gmsh`, `ParaView`, `SLURM` HPC job arrays
- **ML & Scientific Computing:** `Python`, `PyTorch`, `SciPy`, `scikit-learn`, `NumPy`, `Pandas`, `Matplotlib`
- **Reproducibility:** `Git`, `LaTeX`, SHA-256 frozen verification pipelines
