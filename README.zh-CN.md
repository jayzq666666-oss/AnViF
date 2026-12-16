<a href="https://jayzq666666-oss.github.io/AnViF/?lang=zh">
  <img src="assets/anvif.png" alt="AnViF — DSCA 043 第 3、6、8 帧的血管显影分数" width="100%">
</a>

<h1 align="center">AnViF</h1>

<p align="center">
  <strong>AnViF: Shared Anatomy and Dynamic Visibility Factorization for Label-Free Vessel Segmentation in Cerebral Digital Subtraction Angiography</strong>
</p>

<p align="center">
  <strong><a href="https://jayzq666666-oss.github.io/AnViF/?lang=zh">▶ 打开在线演示</a></strong> &nbsp;·&nbsp;
  <a href="https://jayzq666666-oss.github.io/AnViF/morphology.html?lang=zh">血管形态与分段检查</a> &nbsp;·&nbsp;
  <a href="PSEUDOCODE.md">算法伪代码</a> &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

---

**AnViF** 无需目标域人工血管标注，直接从脑血管数字减影造影（DSA）序列中提取完整血管结构。它为每条序列同时输出原生分辨率的**序列并集血管树掩膜**与**逐帧显影分数图**，完整刻画造影剂流经血管树的动态过程。

**为什么需要 AnViF？** 静态最小强度投影（MinIP）会丢弃血流时序并叠加颅底减影伪影；而面向冠脉运动设计的形变视频分割模型，会把头颅固定下基本静止的脑血管错误扭曲为运动几何。AnViF 将测试时优化直接对齐脑血管 DSA 的成像物理：在共享空间坐标系中保持血管解剖结构 **S** 静止，仅让显影可见度 **Vₜ** 随帧变化。

顶部横幅展示了 DSCA 043 的逐帧显影过程：第 3 帧主干已清晰可见，到第 8 帧造影剂已充盈远端细小皮质分支。[在线查看 DSCA 043 完整八帧 →](https://jayzq666666-oss.github.io/AnViF/?lang=zh)

## 在线交互演示

**项目主页（中 / EN）** · https://jayzq666666-oss.github.io/AnViF/

| [双序列显影对照 ↗](https://jayzq666666-oss.github.io/AnViF/?lang=zh) | [血管形态与分段检查 ↗](https://jayzq666666-oss.github.io/AnViF/morphology.html?lang=zh) |
| --- | --- |
| 任选五例 DIAS / DSCA 预计算序列同屏对照。拖动上下拉幕比对造影原图与连续显影分数，支持 ×1–×8 显示增益、**← / →** 逐帧切换、**空格键**暂停，并可按需下载原尺寸 **16 位灰度分数 PNG**。 | 点击两个骨架连接点之间的血管中心线，查看投影宽度、弧长、解剖初标与 8 帧中心线覆盖率柱状图。支持按供血系统筛选、本地保存人工核对名称，以及导出全部分段 **CSV** 表。 |

两个演示页均支持右上角一键切换**中文 / EN**，影像资源按需懒加载。克隆仓库后也可在本地启动静态服务浏览：

```bash
git clone https://github.com/jayzq666666-oss/AnViF.git
cd AnViF
python -m http.server -d docs 8000
# 浏览器打开 http://localhost:8000/?lang=zh
```

## 共享解剖结构与动态显影分解

在对数 X 射线衰减模型（**Iₜ ≈ Bₜ − A qₜ**）下，AnViF 将逐帧血管显影分解为跨帧共享的解剖结构包络 **S** 与有界动态显影场 **Vₜ ∈ [0, 1]** 的逐像素乘积：**qₜ = S ⊙ Vₜ**。

[![图 1：共享解剖结构与动态显影分解、非对称区域锚定、稀释补偿与自校准读出](assets/factorization.png)](assets/factorization.png)

*图 1 · **(a)** 共享解剖 **S** 与逐帧显影 **Vₜ** 联合恢复静态血管树掩膜与逐帧显影分数 **qₜ**（动态显影回放可直接体验[在线演示](https://jayzq666666-oss.github.io/AnViF/?lang=zh)）。**(b)** 证据门控非对称区域锚定在不确定区域放松先验约束，以恢复微弱远端分支。**(c)** 原生分辨率双分支精修与单调稀释补偿增强细血管弱衰减信号。**(d)** 序列局部 HGB 重评分、边界弧伪影自校准阈值与血流一致的连通树验证，无需目标域调参即可抑制颅底伪影。完整三阶段算法流程见 [PSEUDOCODE.md](PSEUDOCODE.md)。*

## 核心实验结果

在 **DIAS20**（20 条测试序列，4–8 帧，800×800）与 **DSCA44**（14 例患者 44 条测试序列，8 帧，472×512 至 1232×1232）上的原生分辨率序列并集评价（三随机种子 42/142/242 均值）；运行耗时测自单张 NVIDIA RTX 4090 GPU。

| 方法 | 监督 / 部署轨道 | DIAS20 Dice / clDice | DSCA44 Dice / clDice | 粗主干召回率 (DIAS / DSCA) | RTX 4090 单序列耗时 (DIAS / DSCA) |
| --- | --- | :---: | :---: | :---: | :---: |
| Sato–MinIP | 无学习滤波 | 0.6028 / 0.4665 | 0.6467 / 0.5080 | 94.1% / 96.4% | — |
| Jerman–MinIP | 无学习滤波 | 0.6320 / 0.5582 | 0.7001 / 0.6510 | 84.0% / 84.4% | — |
| FreeCOS (XCAD) | 冠脉自监督迁移 | 0.5322 / 0.3717 | 0.4970 / 0.4461 | 96.0% / 99.0% | — |
| DeNVeR | 无标注形变测试时优化 | 0.6665 / 0.5435 | 0.6424 / 0.4869 | 98.2% / 98.5% | 1606.7 s / 1637.0 s* |
| **AnViF（完整流程）** | **无标注 S ⊙ Vₜ 测试时优化** | **0.7562 / 0.6601** | **0.7855 / 0.7423** | **99.0% / 99.2%** | **189.3 s / 233.3 s** |
| AnViF 蒸馏 8 帧 U-Net + Stage 3 | 无标注共识种子蒸馏学生 | 0.7317 / **0.6655** | 0.7611 / 0.6793 | — | **0.80 s / 1.31 s** |
| nnU-Net v2†（DSCA144 监督） | 跨中心零样本迁移（DIAS20†） | 0.7410† / 0.6887† | 0.8782 / 0.8656 | 88.9%† / 98.8% | — |

*\*DeNVeR 耗时不含复用的 RAFT 光流预处理。†跨中心零样本迁移（DSCA144 → DIAS20）。*

- **目标域无标注最优精度**：在 DIAS20 和 DSCA44 上分别领先 DeNVeR **+8.97 pp**（clDice +11.66 pp）和 **+14.31 pp**（clDice +25.54 pp），同时提速 **7.0–8.5×**（峰值显存 4.59–6.87 GiB）。
- **稳健的跨中心泛化**：在 DIAS20 上，无标注 AnViF 超过 DSCA144 全监督训练的 U-Net（0.6056）、VSS-Net（0.6462）和 FPD-SegDSA（0.7214），与 1,000 epoch 的 nnU-Net v2 持平（+1.51 pp Dice，95% CI [−0.35, +3.58]）且避免近端粗主干丢失（**99.0% vs. 88.9%**），连通分量误差降至全场最低（**|Δβ₀| = 58.8 / 39.4**）。
- **无标注蒸馏双轨部署**：用冻结的 AnViF 共识种子蒸馏 8 帧 2D U-Net（显存 0.68 GiB）并接 Stage 3 校验，单序列推理提速 **178–236×**（0.80 s / 1.31 s），Dice 仍保持在完整流程约 2.45 pp 以内。
- **外部 30 例临床 DICOM 血流达峰保真验证（4 fps）**：分解得到的逐帧显影 **qₜ = S ⊙ Vₜ** 复现经医师复核的 ICA→M1 达峰时间差 ΔTTP 达到 **0.008 s MAE**、**29/30（96.7%）精确帧匹配**（非众数子集 11/12），显著优于热启动先验（0.375 s MAE，8/30）与三点时序平滑（0.233 s MAE，9/30）。

## 分割结果定性对比

[![图 2：DIAS 和 DSCA 四例中位数与第 10 百分位病例分割结果及局部放大](assets/comparison.png)](assets/comparison.png)

*图 2 · 按三种子均值确定的队列中位数病例（**a** DIAS s47、**b** DSCA 042）与高难度第 10 百分位病例（**c** 颅底伪影严重的 DIAS s44、**d** 512×512 低分辨率 DSCA 022）。金框为对应局部放大；白色为正确检出（TP），粉色为误检（FP），青色为漏检（FN）。*

## 细分支、粗主干与血管连通性

[![图 3：细血管召回率、粗主干召回率和连通分量数量误差](assets/structure.png)](assets/structure.png)

*图 3 · **(a)** 远端细血管（*d* ≤ 3 px）中心线召回率，越高越好。**(b)** 近端粗主干（*d* > 6 px）召回率，红色标出跨中心监督模型在 DIAS20 上 < 90% 的主干脱落，而 AnViF 保持 99.0% / 99.2%。**(c)** 8 连通分量数量误差 |Δβ₀|（对数坐标），越低越好。*

## 仓库结构与开源计划

```text
AnViF/
├── assets/          # 顶部横幅与论文核心图表（图 1–3）
├── docs/            # 中英双语 GitHub Pages 在线交互演示（按需加载 WebP 与 16 位 PNG）
│   ├── index.html       # 双序列逐帧显影对照页
│   ├── morphology.html  # 血管分叉拓扑与解剖初标检查页
│   └── data/            # 共享病例影像、16 位分数图与分病例形态学 JSON
├── PSEUDOCODE.md    # AnViF 三阶段核心算法伪代码
├── CITATION.cff     # 机器可读引用元数据
└── LICENSE          # 许可说明
```

- [x] 中英双语双序列显影交互演示与 16 位分数图导出
- [x] 中英双语血管形态、分叉拓扑检查器与 CSV 导出
- [x] 三阶段算法伪代码与论文主要图表
- [ ] 完整逐序列拟合代码（`anvif.py`）、确定性 EPI 运行器与队列复现脚本 *（计划随论文发表开放）*
- [ ] 无标注共识种子蒸馏训练与前馈学生推理脚本 *（计划随论文发表开放）*

## 数据集致谢、引用与使用边界

本研究在以下两个公开脑血管 DSA 基准上开展评估，使用数据时请遵循原数据集许可并引用原论文：
- **DIAS**：W. Liu *et al.*, "DIAS: A dataset and benchmark for intracranial artery segmentation in DSA sequences," *Medical Image Analysis*, vol. 97, p. 103247, 2024. [DOI: 10.1016/j.media.2024.103247](https://doi.org/10.1016/j.media.2024.103247)
- **DSCA**：J. Zhang *et al.*, "DSCA: A digital subtraction angiography sequence dataset and spatio-temporal model for cerebral artery segmentation," *IEEE Transactions on Medical Imaging*, vol. 44, pp. 2515–2527, 2025. [DOI: 10.1109/TMI.2025.3540886](https://doi.org/10.1109/TMI.2025.3540886)

```bibtex
@article{anvif2026,
  title   = {AnViF: Shared Anatomy and Dynamic Visibility Factorization for Label-Free Vessel Segmentation in Cerebral Digital Subtraction Angiography},
  author  = {{AnViF Authors}},
  year    = {2026},
  note    = {Manuscript under review},
  url     = {https://github.com/jayzq666666-oss/AnViF}
}
```

**许可与科研边界说明** · 本仓库中的网页演示代码、文档与伪代码遵循 [MIT 许可](LICENSE)。`docs/data/` 中的五例预计算展示影像与 `assets/` 中的论文图表仅用于学术研究展示，仍受 DIAS 与 DSCA 原数据集许可约束（本仓库不含任何外部临床 DICOM 数据）。演示表中的 Dice 为五例精选病例在阈值扫描下的结果，不代表测试集整体指标；显影分数未经概率校准，解剖初标仅供研究核对，不得用于临床诊断。
