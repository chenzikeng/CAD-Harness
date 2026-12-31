# CAD-Harness: An Agent-in-the-Loop Framework for Parametric CAD Design and Physical Verification

[![Preprint DOI](https://img.shields.io/badge/Research%20Square-10.21203%2Frs.3.rs--12244098%2Fv1-1B4F72.svg)](https://doi.org/10.21203/rs.3.rs-12244098/v1)
[![License: MIT](https://img.shields.io/badge/License-MIT-17A589.svg)](LICENSE)
[![Code Release](https://img.shields.io/badge/Code%20%26%20Skills-Upon%20Publication-D35400.svg)](#code--data-release-status)

**Authors:** Zikeng Chen¹, Xiaozheng Lai¹\* (`laixz@scut.edu.cn`), Armando Jose Young Zhang¹, Xiaoming Zhang²  
¹ *School of Computer Science and Engineering, South China University of Technology, Guangzhou, China*  
² *Danzao Central Primary School, Nanhai District, Foshan, China*

> **Preprint (Research Square, Published Dec 31, 2026):**  
> **DOI:** [https://doi.org/10.21203/rs.3.rs-12244098/v1](https://doi.org/10.21203/rs.3.rs-12244098/v1)

---

## Overview

**CAD-Harness** is a model-agnostic, zero-retraining **Agent-in-the-Loop (AiL)** framework for parametric boundary-representation (B-Rep) CAD design, modular multi-part assembly with kinematic-chain 3D interactive work instructions, and MuJoCo rigid-body physical verification. Unlike *Human-in-the-Loop (HiL)* workflows where engineers steer every inner optimization loop, CAD-Harness delegates iterative B-Rep compilation, interference elimination, and physics-driven surgical CAD rework to an autonomous inner loop behind a **single upfront Human Review Gate (`4/18 = 22.2%`)**.

<p align="center">
  <img src="figures/Fig1_Architecture.png" alt="CAD-Harness Architecture" width="100%">
</p>
<p align="center"><em><b>Fig. 1.</b> Architecture of CAD-Harness: six-pillar deterministic infrastructure coordinating single-part multimodal CAD (Part 1), modular assembly & 3D work instructions (Part 2), and Agent-in-the-Loop MuJoCo physical verification (Part 3).</em></p>

---

## Main Results

### Part 1 · Single-Part Multimodal CAD & Controlled Harness Ablations (`RealCADBench-V1.0`)

Across blind 3D geometric benchmarks, deterministic harness engineering contributes more to engineering reliability than raw model scale:
- **Engineering Graph-to-CAD (`D01–D20`, *N* = 20):** Combining a domain-aware Qwen4-Max visual frontend (`2×2` overlapping high-resolution tiling + GB/ISO surface-roughness guardrails) with DeepSeek 1214 inside CAD-Harness achieves **100.0% strict B-Rep executability**, **0.6391 Round-1 / 0.6204 Final Solid IoU**, and **CD = 0.53 × 10⁻³** (+38.0% pure same-model harness gain over bare API; outperforming standalone DeepSeek 1214 by +0.1407 IoU and surpassing 6.3 Astra (Codex) on Round 1).
- **Spec-to-CAD (`P01–P30`, *N* = 30):** CAD-Harness boosts an edge 3B-active MoE model (`Qwen4-35B-A3B`) by **+67.7% Final Solid IoU** (4.9× Round-1 IoU, `0.2491 → 0.4178`), surpassing 6.3 Astra (Codex) (`0.3941`), while `DeepSeek 1214` achieves the lowest Chamfer Distance (`3.33 × 10⁻³`).

| Modality & Benchmark | Model / Pipeline | Harness | Strict Exec | R1 Solid IoU | Final Solid IoU | Final Surf IoU | Final CD (×10³) |
|---|---|---|---:|---:|---:|---:|---:|
| **Engineering Graph-to-CAD (`D01–D20`)** | `Qwen4-Max + DS 1214` (No Harness) | Bare API | 80.0% | 0.1709 | 0.4494 | 0.3504 | 0.63 |
| **Engineering Graph-to-CAD (`D01–D20`)** | Pure `DeepSeek 1214` | `dsh` CAD-Harness | 100.0% | 0.4749 | 0.4797 | 0.3803 | 3.63 |
| **Engineering Graph-to-CAD (`D01–D20`)** | Edge `Qwen4-35B-A3B` (3B active) | `dsh` CAD-Harness | 100.0% | 0.5042 | 0.5134 | 0.4062 | 1.43 |
| **Engineering Graph-to-CAD (`D01–D20`)** | **`Qwen4-Max + DeepSeek 1214` (Ours)** | **`dsh` CAD-Harness** | **100.0%** | **0.6391** | **0.6204** | **0.5262** | **0.53** |
| **Engineering Graph-to-CAD (`D01–D20`)** | `6.3 Astra (Codex)` | `Codex` Harness | 100.0% | 0.6252 | 0.6538 | 0.5684 | 0.39 |
| **Spec-to-CAD (`P01–P30`)** | Edge `Qwen4-35B-A3B` (No Harness) | Bare API | 70.0% | 0.0874 | 0.2491 | 0.1797 | 5.09 |
| **Spec-to-CAD (`P01–P30`)** | `6.3 Astra (Codex)` | `Codex` Harness | 96.7% | 0.3148 | 0.3941 | 0.2668 | 4.87 |
| **Spec-to-CAD (`P01–P30`)** | **`DeepSeek 1214` (Ours)** | **`dsh` CAD-Harness** | **100.0%** | 0.3603 | **0.4138** | 0.2820 | **3.33** |
| **Spec-to-CAD (`P01–P30`)** | **`Qwen4-35B-A3B` (Ours, 3B active)** | **`dsh` CAD-Harness** | **100.0%** | **0.4246** | **0.4178** | **0.2922** | 5.09 |

<p align="center">
  <img src="figures/Fig2_Part1_RealCADBench.png" alt="Part 1 RealCADBench Results" width="100%">
</p>
<p align="center"><em><b>Fig. 2.</b> Blind 3D geometric evaluation and controlled same-model harness ablations on RealCADBench-V1.0.</em></p>

---

### Part 2 · Modular Divide-and-Conquer Assembly, Bilateral Re-Mating & 3D Work Instructions

CAD-Harness executes a five-stage modular pipeline (`Stage 0` Interface Contract → `Stage 1` watertight B-Rep parts → `Stage 2` zero-interference assembly → `Stage 3` nominal MuJoCo check → `Stage 4` URDF-verified 3D HTML assembly work instructions):
- **Bilateral Partner Re-Mating (`A06`):** Resolves both undersized loose mismatch (`−30%`, `24.0 mm` radial gap) and oversize interference (`+15%`, `7` clashes / `107,866.0 mm³ → 0`) while cascading downstream handwheel alignment (`X_knob = 253.6 / 277.6 / 289.6 mm`) and keeping base/motor dimensions frozen.
- **Articulated Robots:** Eliminates `1005.63 mm³` Stage 2 B-Rep interference on a 2-DOF pan-tilt gimbal and builds a zero-interference 6-DOF industrial manipulator (`10` links, `146` closed B-Rep bodies), raising 3D assembly sequence accuracy from `30%–50%` to **`100%`** via URDF kinematic-tree verification.

<p align="center">
  <img src="figures/Part2_FigA_Workflow_Flowchart.png" alt="Part 2 Five-Stage Modular Workflow" width="100%">
</p>
<p align="center"><em><b>Fig. 3.</b> Five-stage modular assembly, zero-interference rework, and URDF-verified 3D assembly work-instruction pipeline.</em></p>

<p align="center">
  <img src="figures/Part2_Fig_A06_Remating_Experiment.png" alt="A06 Bilateral Re-Mating Experiment" width="100%">
</p>
<p align="center"><em><b>Fig. 4.</b> Bilateral partner re-mating calibration on A06 (−30% loose gap vs. baseline vs. +15% oversize clash) with cascaded downstream alignment.</em></p>

<p align="center">
  <img src="figures/Part2_FigC_URDF_Sequence_CrossCheck.png" alt="URDF Kinematic-Chain Assembly Verification" width="100%">
</p>
<p align="center"><em><b>Fig. 5.</b> URDF parent–child kinematic cross-check eliminating floating parts in 3D assembly work instructions (30% → 100% accuracy on the 6-DOF arm).</em></p>

---

### Part 3 · Agent-in-the-Loop MuJoCo Physical Verification & Independent Third-Party Referee

On the zero-interference 6-DOF manipulator, the agent proposes `18` physical failure test cases, executes `4` human-selected checkpoints (`22.2%`) exposing `4/4` baseline physical failures (`112.3°` dynamic overturning, `126.5 N` tabletop impact, eccentric grasp slip), surgically refines only `3/10` links (`7/10` STL meshes byte-identical via SHA-256), and passes **`4/4`** on an independent, frozen third-party MuJoCo referee with **`55.8%` less mass** (`29.9` vs. `67.7 kg`) and **`57.6%` smaller base footprint** (`560` vs. `860 mm`) than `6.3 Astra (Codex)`.

<p align="center">
  <img src="figures/Fig4_Part3_AITL_Metrics.png" alt="Part 3 Quantitative Metrics" width="100%">
</p>
<p align="center"><em><b>Fig. 6.</b> Agent-in-the-Loop verification funnel, independent third-party referee stability, engineering cost comparison, and workspace tabletop safety.</em></p>

<p align="center">
  <img src="figures/Fig5_Part3_Visual_Evidence.png" alt="Part 3 Visual Evidence" width="100%">
</p>
<p align="center"><em><b>Fig. 7.</b> MuJoCo baseline failure keyframes (P02 dynamic overturning & P14 tabletop impact) vs. head-to-head refined 6-DOF manipulators (Qwen4-Max + DS 1214 vs. 6.3 Astra).</em></p>

---

## Code & Data Release Status

This manuscript is currently available as a preprint on **Research Square** ([DOI: 10.21203/rs.3.rs-12244098/v1](https://doi.org/10.21203/rs.3.rs-12244098/v1)) and prepared for peer-reviewed journal submission.

- **Currently available here:** Preprint link, main publication figures, summary benchmark tables, and citation metadata.
- **Upon formal publication:** The complete CAD-Harness protocol, modular skills (`skills/`), domain-aware 2D visual frontend, blind 3D geometric evaluator, declarative SolidCraft build scripts, exported STEP/STL/URDF assemblies, interactive 3D HTML assembly guides, and independent MuJoCo verification suites will be publicly released in this repository under the [MIT License](LICENSE) and archived on Zenodo.

---

## Citation

If you find **CAD-Harness** useful in your research, please cite our preprint:

```bibtex
@article{chen2026cadharness,
  title   = {CAD-Harness: An Agent-in-the-Loop Framework for Parametric CAD Design and Physical Verification},
  author  = {Chen, Zikeng and Lai, Xiaozheng and Young Zhang, Armando Jose and Zhang, Xiaoming},
  journal = {Research Square},
  year    = {2026},
  month   = {dec},
  doi     = {10.21203/rs.3.rs-12244098/v1},
  url     = {https://doi.org/10.21203/rs.3.rs-12244098/v1}
}
```

---

## License

Released under the [MIT License](LICENSE).
