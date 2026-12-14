[![AnViF — Vessel visibility in frames 3, 6 and 8 of DSCA 043](assets/anvif.png)](https://jayzq666666-oss.github.io/AnViF-preview/)

<p align="center">
  <strong><a href="https://jayzq666666-oss.github.io/AnViF-preview/">▶ Open live demo</a></strong> &nbsp; · &nbsp;
  <a href="https://jayzq666666-oss.github.io/AnViF-preview/morphology.html">Explore vessel segments</a> &nbsp; · &nbsp;
  <a href="PSEUDOCODE.md">Pseudocode</a> &nbsp; · &nbsp;
  <a href="README.zh-CN.md">中文</a>
</p>

**AnViF** traces cerebral vessels across a digital subtraction angiography (DSA) sequence without manual vessel labels. It produces a **single vessel map** for the sequence and **framewise opacity maps** that show how contrast moves through the tree.

In the banner, the main trunk is already visible in frame 3. By frame 8, contrast has reached a network of smaller branches. [Follow DSCA 043 through all eight frames →](https://jayzq666666-oss.github.io/AnViF-preview/)

## Try it in your browser

**Live demo** · https://jayzq666666-oss.github.io/AnViF-preview/

| [Compare two sequences ↗](https://jayzq666666-oss.github.io/AnViF-preview/) | [Inspect a vessel segment ↗](https://jayzq666666-oss.github.io/AnViF-preview/morphology.html) |
| --- | --- |
| Choose two cases. Drag the divider to compare the angiogram with its score map. Press **Space** to pause and **← / →** to step through frames. | Click a centerline between two junctions. Select a bar in the coverage chart to see how much of that segment is visible in the corresponding frame. |

The Chinese-language demo includes five precomputed DIAS and DSCA examples. Playback aligns frame numbers only. You can download a 16-bit score map or export the segment table as CSV.

## How AnViF separates anatomy from visibility

A branch can disappear from view while contrast washes out. AnViF estimates one shared anatomical envelope **S** and a visibility map **Vₜ** for each frame. Their pixelwise product **qₜ = S × Vₜ** describes the vessel opacity at that moment.

[![Figure 1. From cerebral angiography frames to shared anatomy, changing visibility, and two outputs](assets/factorization.png)](assets/factorization.png)

*Figure 1 · Follow the top row from the input sequence to the vessel mask and dynamic opacity. The lower panels show how AnViF handles uncertain regions, weak attenuation and the final mask decision.*

## Where do the segmentations differ?

[![Figure 2. Four DIAS and DSCA examples with matched enlargements and pixel-level errors](assets/comparison.png)](assets/comparison.png)

*Figure 2 · Read across each row from the input projection to AnViF on the right. Gold boxes mark the same region in each method. White shows correct vessel detections, pink shows extra detections and cyan shows missed vessels. The first two examples are near the cohort median and the last two near the 10th percentile of AnViF Dice.*

## Thin branches, large trunks and connectivity

[![Figure 3. Thin-vessel recall, wide-trunk recall and connected-component error on DIAS and DSCA](assets/structure.png)](assets/structure.png)

*Figure 3 · The first two panels measure how much of each vessel size group is recovered. The third measures the error in the number of connected components. Higher recall and lower component error are preferable.*

## Research preview

**AnViF: Anatomy–Visibility Factorization for Unsupervised Vessel Segmentation in Cerebral DSA**

[Read the pseudocode](PSEUDOCODE.md) · [Open the offline viewer after cloning](docs/index.html)

The full implementation is planned for release after publication. Figures 1–3 come from the manuscript. The demo uses selected cases and thresholds from a sweep. Its Dice values describe those examples only. Scores are uncalibrated and anatomical labels are provisional. For research use only.
