# AnViF

**Anatomy–Visibility Factorization for Unsupervised Vessel Segmentation in Cerebral DSA**

[Method pseudocode](PSEUDOCODE.md) · [Interactive demo](https://jayzq666666-oss.github.io/AnViF-preview/) · [Vessel morphology](https://jayzq666666-oss.github.io/AnViF-preview/morphology.html)

A vessel may fill in only a few frames of a cerebral angiogram. AnViF estimates a shared anatomical envelope **S** and a visibility map **Vₜ** for each frame. Their product **qₜ = S × Vₜ** describes instantaneous opacity. The final readout combines evidence across frames into one vessel mask for the sequence.

## Release status

This research preview contains pseudocode and an interactive viewer of precomputed examples. The full implementation is planned for release after paper publication.

## Explore the examples

Select two sequences, pause playback, and drag the divider to compare each frame with its score map. Use the arrow keys to step through the sequence. The morphology page lets you select a centerline segment and inspect its coverage across frames.

The Chinese-language viewer includes five selected DIAS and DSCA examples. Frame indices are synchronized for display only. Scores are uncalibrated. The displayed Dice values use thresholds from a threshold sweep and describe these examples only. Anatomical labels are provisional. For research use only.

To view offline, open [docs/index.html](docs/index.html) in a browser after cloning. Both pages embed their own assets.

## 中文说明

本预览版提供[算法伪代码](PSEUDOCODE.md)和五例交互演示。正式实现计划在论文发表后公开。网页展示预先计算的结果，可逐帧对照原图与显影分数，也可选取血管段查看覆盖率。所列 Dice 使用阈值扫描结果，仅用于说明入选病例。解剖初标供研究核对，不能用于临床诊断。
