<a href="https://jayzq666666-oss.github.io/AnViF/?lang=en">
  <img src="assets/anvif.png" alt="AnViF — Shared Anatomy and Dynamic Visibility Factorization across frames 3, 6, and 8 of DSCA 043" width="100%">
</a>

<h1 align="center">AnViF</h1>

<p align="center">
  <strong>Shared Anatomy and Dynamic Visibility Factorization for Label-Free Vessel Segmentation in Cerebral Digital Subtraction Angiography</strong>
</p>

<p align="center">
  <a href="https://jayzq666666-oss.github.io/AnViF/?lang=en"><img src="https://img.shields.io/badge/%E2%96%B6_Live_Project_Page-Interactive_Canvas_Lab-117a72?style=flat-square" alt="Live Project Page"></a>
  <a href="https://jayzq666666-oss.github.io/AnViF/?lang=en#workbench"><img src="https://img.shields.io/badge/16--bit_Workbench-5_Live_LUTs_%26_2.5x_Loupe-1e5f8a?style=flat-square" alt="16-bit Workbench"></a>
  <a href="https://jayzq666666-oss.github.io/AnViF/morphology.html?lang=en"><img src="https://img.shields.io/badge/Morphology_Atlas-Bifurcation_%26_CSV-284b63?style=flat-square" alt="Morphology Atlas"></a>
  <a href="PSEUDOCODE.md"><img src="https://img.shields.io/badge/Algorithm-3--Stage_Pseudocode-3d4f60?style=flat-square" alt="Pseudocode"></a>
  <a href="README.zh-CN.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87%E6%96%87%E6%A1%A3-b5651d?style=flat-square" alt="中文文档"></a>
</p>

---

**AnViF** segments cerebral vasculature directly from unannotated digital subtraction angiography (DSA) sequences **without target-domain manual labels**. From each raw sequence, it simultaneously recovers a native-resolution **sequence-union vessel mask** and **unthresholded framewise opacity maps** (**qₜ = S ⊙ Vₜ**) that track contrast bolus progression from proximal arterial trunks to distal cortical twigs.

**Why AnViF?** Static temporal projections (MinIP) collapse bolus timing and accumulate skull-base subtraction clutter, whereas deformable video models built for beating coronary arteries warp vessels that remain quasi-static under head-immobilized cerebral DSA. AnViF aligns test-time optimization directly with cerebral X-ray attenuation physics: keeping vascular anatomy stationary in shared spatial coordinates (**S**) while modeling transient contrast passage (**Vₜ ∈ [0, 1]**) frame by frame.

<a href="https://jayzq666666-oss.github.io/AnViF/?lang=en#showcase">
  <img src="assets/wavefront_showcase.gif" alt="Dynamic contrast wavefront across DIAS s40, DIAS s42, DSCA 007, and DSCA 043" width="100%">
</a>

*Dynamic bolus wavefront across four public DIAS and DSCA sequences (**DIAS s40**, **DIAS s42**, **DSCA 007**, **DSCA 043**). Hue encodes the earliest frame in which each vessel pixel enters the framewise mask (**qₜ ≥ 0.5**), while luminance tracks continuous in-tree opacity **qₜ**. [Interact with all four sequences, switch encodings, and drag the 2× cortical zoom box live →](https://jayzq666666-oss.github.io/AnViF/?lang=en#showcase)*

---

## Interactive Project Page & Live Radiological Lab

**Bilingual Project Site (EN / 中文)** · **https://jayzq666666-oss.github.io/AnViF/**

| [1 · Supplementary Highlights Sandbox ↗](https://jayzq666666-oss.github.io/AnViF/?lang=en#showcase) | [2 · Dual-Sequence 16-bit Workbench ↗](https://jayzq666666-oss.github.io/AnViF/?lang=en#workbench) | [3 · Vessel Morphology & Topology Atlas ↗](https://jayzq666666-oss.github.io/AnViF/morphology.html?lang=en) |
| --- | --- | --- |
| Real-time pixel Canvas distillation of our supplementary videos: **(S1)** 4-case synchronized wavefront & draggable **2×** distal cortical zoom; **(S2)** raw-frame SNR clutter vs. clean **Qₜ** with clickable proximal/distal bolus curves; **(S3)** **S ⊙ Vₜ** factorization vs. saturating warm-start prior **Tₜ**. | Compare any two of five native-resolution DIAS/DSCA sequences side by side. Drag horizontal or vertical split curtains, switch among **5 live color LUTs** (*Bioluminescent*, *Wavefront*, *Cyan Overlay*, *Rainbow*, *Grayscale*), hover with a **2.5× magnifier loupe**, and download untouched **16-bit score PNGs**. | Click any skeleton centerline between two vascular junctions to inspect projected lumen width, arc length, provisional territory (*ICA / ACA / MCA / ECA*), and 8-frame centerline coverage histograms. Save reviewed labels locally or export full segment tables as **CSV**. |

To preview the entire bilingual project site locally without any build step:

```bash
git clone https://github.com/jayzq666666-oss/AnViF.git
cd AnViF
python -m http.server -d docs 8000
# Open http://localhost:8000/?lang=en
```

---

## Clutter Rejection & Bolus-Timing Fidelity Without Thresholds

[![Why single-frame thresholds and static projections fail on DSCA 007](assets/clutter_bolus_showcase.png)](https://jayzq666666-oss.github.io/AnViF/?lang=en#showcase)

*Why single-frame filtering fails (**DSCA 007**, frame 8/8, 952×952): **(1)** Raw angiogram frame **I₈** with proximal ICA (**P**), distal cortical MCA (**D**), and gold **2×** microvascular crop. **(2)** Model-free intra-frame contrast SNR **(μ₈ − I₈)₊ / 6σ₈** exposes **13.7% of FOV** off-tree cranial subtraction residuals and quantum noise. **(3)** Under the **exact same [0, 1] LUT**, AnViF isolates clean vascular opacity (**0.0% off-tree clutter**). **(4)** Matched **2×** distal MCA arbor zoom and synchronized 8-frame trajectories showing early proximal trunk arrival (*t* = 3) vs. progressive distal cortical filling (*t* = 5–8, *r* = 0.999 / 0.998).*

---

## Anatomy–Visibility Factorization Architecture

Under a logarithmic X-ray attenuation model (**Iₜ ≈ Bₜ − A qₜ**), AnViF factorizes framewise vessel opacity into a shared anatomical envelope **S** and a bounded transient visibility field **Vₜ ∈ [0, 1]**, coupled as **qₜ = S ⊙ Vₜ**.

[![Figure 1. Anatomy–visibility factorization, asymmetric anchoring, dilution compensation, and self-calibrated readout](assets/factorization.png)](assets/factorization.png)

*Figure 1 · **(a)** Shared anatomy **S** and dynamic visibility **Vₜ** jointly recover a static sequence-union mask and frame-resolved opacity **qₜ** (explore live in the [interactive showcase](https://jayzq666666-oss.github.io/AnViF/?lang=en#showcase)). **(b)** Evidence-gated asymmetric anchoring relaxes prior stiffness in uncertain zones to recover faint distal branches. **(c)** Native-resolution dual-branch refinement and monotone dilution compensation restore attenuated small vessels. **(d)** Sequence-local HGB rescoring, boundary-arc threshold calibration, and bolus-consistent tree verification suppress cranial clutter without target-domain tuning. See [PSEUDOCODE.md](PSEUDOCODE.md) for the complete three-stage algorithmic outline.*

---

## Key Quantitative Results

Native-resolution sequence-union evaluation on **DIAS20** (*n* = 20, 4–8 frames, 800×800) and **DSCA44** (*n* = 44 from 14 patients, 8 frames, 472×512 to 1232×1232), averaged across three random seeds (42, 142, 242) on a dedicated NVIDIA RTX 4090 GPU.

| Method | Supervision / Track | DIAS20 Dice / clDice | DSCA44 Dice / clDice | Wide-Trunk Recall (DIAS / DSCA) | RTX 4090 Latency (DIAS / DSCA) |
| --- | --- | :---: | :---: | :---: | :---: |
| Sato–MinIP | Label-free filter | 0.6028 / 0.4665 | 0.6467 / 0.5080 | 94.1% / 96.4% | — |
| Jerman–MinIP | Label-free filter | 0.6320 / 0.5582 | 0.7001 / 0.6510 | 84.0% / 84.4% | — |
| FreeCOS (XCAD) | Coronary SSL | 0.5322 / 0.3717 | 0.4970 / 0.4461 | 96.0% / 99.0% | — |
| DeNVeR | Label-free flow TTO | 0.6665 / 0.5435 | 0.6424 / 0.4869 | 98.2% / 98.5% | 1606.7 s / 1637.0 s* |
| **AnViF (Full)** | **Label-free S ⊙ Vₜ TTO** | **0.7562 / 0.6601** | **0.7855 / 0.7423** | **99.0% / 99.2%** | **189.3 s / 233.3 s** |
| AnViF-Distilled U-Net + Stage 3 | Label-free 8-frame student | 0.7317 / **0.6655** | 0.7611 / 0.6793 | — | **0.80 s / 1.31 s** |
| nnU-Net v2† (DSCA144-trained) | Cross-cohort supervised (DIAS20†) | 0.7410† / 0.6887† | 0.8782 / 0.8656 | 88.9%† / 98.8% | — |

*\*DeNVeR timing excludes reused RAFT optical-flow preprocessing. †Cross-cohort zero-shot transfer (DSCA144 → DIAS20).*

- **Strongest label-free segmentation**: Outperforms DeNVeR by **+8.97 pp** Dice (+11.66 pp clDice) on DIAS20 and **+14.31 pp** Dice (+25.54 pp clDice) on DSCA44 while running **7.0–8.5× faster** (4.59–6.87 GiB peak VRAM).
- **Zero-shot cross-cohort stability**: On DIAS20, target-label-free AnViF surpasses DSCA144-trained U-Net (0.6056), VSS-Net (0.6462), and FPD-SegDSA (0.7214), matches 1,000-epoch nnU-Net v2 (+1.51 pp Dice, 95% CI [−0.35, +3.58]), avoids proximal trunk dropout (**99.0% vs. 88.9%** wide-trunk recall), and achieves the lowest component-count error (**|Δβ₀| = 58.8 / 39.4**).
- **Dual-track speed via label-free distillation**: Distilling frozen AnViF consensus seeds into an 8-frame 2D U-Net (0.68 GiB VRAM) with Stage 3 verification runs **178–236× faster** (0.80 s / 1.31 s per sequence) within ~2.45 pp Dice of Full AnViF.
- **External clinical bolus-timing fidelity**: On 30 external clinical DICOM sequences (233 frames, 4 fps), factorized opacity **qₜ = S ⊙ Vₜ** reproduces physician-verified ICA-to-M1 peak-transit difference (ΔTTP) with **0.008 s MAE** and **29/30 (96.7%) exact peak-frame matches** (11/12 on non-modal sequences), compared with 0.375 s MAE (8/30) for the warm-start prior and 0.233 s MAE (9/30) for 3-point temporal smoothing.

---

## Qualitative Stratification & Topological Connectivity

[![Figure 2. Quantile-stratified DIAS and DSCA examples with matched enlargements and pixel-level errors](assets/comparison.png)](assets/comparison.png)

*Figure 2 · Cohort-median (**a** DIAS s47, **b** DSCA 042) and challenging 10th-percentile (**c** DIAS s44 with skull-base clutter, **d** low-resolution 512×512 DSCA 022) sequences. Gold boxes show matched enlargements; white = true positive, magenta = false positive, cyan = false negative.*

[![Figure 3. Thin-vessel recall, wide-trunk recall, and connected-component error on DIAS20 and DSCA44](assets/structure.png)](assets/structure.png)

*Figure 3 · **(a)** Distal thin-vessel centerline recall (*d* ≤ 3 px, higher is better). **(b)** Proximal wide-trunk recall (*d* > 6 px, exposing cross-cohort supervised trunk dropout < 90% in red while AnViF preserves 99.0% / 99.2%). **(c)** 8-connected component-count error |Δβ₀| (log scale, lower is better).*

---

## Repository Structure & Release Roadmap

```text
AnViF/
├── assets/                   # Hero banner, animated 4-case wavefront GIF, clutter-bolus card & Figs. 1–3
├── docs/                     # Bilingual GitHub Pages flagship site & interactive radiological workbenches
│   ├── index.html                # Project page + 3 supplementary Canvas labs + 5-LUT 16-bit workbench
│   ├── morphology.html           # Bifurcation skeleton, territory inspector & CSV exporter
│   ├── assets/                   # Self-hosted webfonts & WebP manuscript figures
│   └── data/
│       ├── showcase/             # Compact WebP layers & ROI trajectories for DIAS s40/s42 & DSCA 007/043
│       ├── cases/                # Native-resolution WebP frames & 16-bit grayscale score PNGs
│       └── morphology/           # Per-case skeleton graphs, centerline coverage & provisional labels
├── PSEUDOCODE.md             # Three-stage AnViF algorithmic outline
├── CITATION.cff              # Machine-readable citation metadata
└── LICENSE                   # MIT License terms
```

- [x] Bilingual flagship project page & three real-time supplementary Canvas labs (*Wavefront / Clutter & Dual-ROI / Factorization*)
- [x] Bilingual native-resolution side-by-side opacity workbench (*5 live LUTs, 2.5× magnifier loupe & 16-bit PNG export*)
- [x] Bilingual vessel morphology, bifurcation topology explorer & CSV segment export
- [x] Three-stage AnViF algorithm pseudocode and benchmark summary figures
- [ ] Full test-time fitting pipeline (`anvif.py`), deterministic EPI runner & cohort scripts *(planned upon publication)*
- [ ] Label-free consensus-seed distillation training & feed-forward student inference scripts *(planned upon publication)*

---

## Datasets, Citation & Research Notice

This project evaluates on two public cerebral DSA benchmarks—please cite and follow their original data licenses when using those datasets:
- **DIAS**: W. Liu *et al.*, "DIAS: A dataset and benchmark for intracranial artery segmentation in DSA sequences," *Medical Image Analysis*, vol. 97, p. 103247, 2024. [DOI: 10.1016/j.media.2024.103247](https://doi.org/10.1016/j.media.2024.103247)
- **DSCA**: J. Zhang *et al.*, "DSCA: A digital subtraction angiography sequence dataset and spatio-temporal model for cerebral artery segmentation," *IEEE Transactions on Medical Imaging*, vol. 44, pp. 2515–2527, 2025. [DOI: 10.1109/TMI.2025.3540886](https://doi.org/10.1109/TMI.2025.3540886)

```bibtex
@article{anvif2026,
  title   = {AnViF: Shared Anatomy and Dynamic Visibility Factorization for Label-Free Vessel Segmentation in Cerebral Digital Subtraction Angiography},
  author  = {{AnViF Authors}},
  year    = {2026},
  note    = {Manuscript under review},
  url     = {https://github.com/jayzq666666-oss/AnViF}
}
```

**License & Research Notice** · The interactive web viewer code, documentation, and pseudocode in this repository are released under the [MIT License](LICENSE). Precomputed visual examples in `docs/data/` and manuscript figures in `assets/` are provided strictly for academic research visualization and remain subject to the DIAS and DSCA dataset licenses (no external clinical DICOM data are included). Demo table Dice values correspond to five curated cases with threshold-sweep display cutoffs and do not represent cohort-wide benchmark means; opacity scores are uncalibrated and provisional anatomical labels are not intended for clinical diagnosis.
