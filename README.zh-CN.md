[![AnViF — DSCA 043 第 3、6、8 帧的血管显影分数](assets/anvif.png)](https://jayzq666666-oss.github.io/AnViF-preview/)

<p align="center">
  <strong><a href="https://jayzq666666-oss.github.io/AnViF-preview/">▶ 打开在线演示</a></strong> &nbsp; · &nbsp;
  <a href="https://jayzq666666-oss.github.io/AnViF-preview/morphology.html">查看血管分段</a> &nbsp; · &nbsp;
  <a href="PSEUDOCODE.md">算法伪代码</a> &nbsp; · &nbsp;
  <a href="README.md">English</a>
</p>

**AnViF** 从一段脑血管数字减影造影（DSA）序列中提取血管，无需人工血管标注。它把不同帧中出现的血管汇集到**一张血管树掩膜**上，同时保留**每一帧的显影变化**。

上图来自 DSCA 043。第 3 帧已能看到主干，到第 8 帧，更多细小分支逐渐显现。[打开演示，选择 DSCA 043 查看完整八帧 →](https://jayzq666666-oss.github.io/AnViF-preview/)

## 直接在浏览器里体验

**演示地址** · https://jayzq666666-oss.github.io/AnViF-preview/

| [双序列对照 ↗](https://jayzq666666-oss.github.io/AnViF-preview/) | [血管段检查 ↗](https://jayzq666666-oss.github.io/AnViF-preview/morphology.html) |
| --- | --- |
| 任选两例，拖动分界线对照造影原图和显影分数图。用**空格键**暂停，按 **← / →** 逐帧查看。 | 点击两个连接点之间的血管中心线，再点击覆盖率柱状图，查看对应帧中有多少中心线被分割掩膜覆盖。 |

演示提供 DIAS 和 DSCA 的五例预计算结果。两条序列按帧号同步播放，实际采集时间可能不同。可下载单帧 16 位分数图，也可将血管段表导出为 CSV。

## 造影剂流过时，如何保留血管结构？

造影剂流出后，原本清晰的分支可能变淡。AnViF 用 **S** 表示各帧共享的血管结构，用 **Vₜ** 表示这一帧的可见程度。两者逐像素相乘得到 **qₜ = S × Vₜ**，描述该时刻的血管显影。

[![图 1：共享解剖结构与动态显影的分解流程](assets/factorization.png)](assets/factorization.png)

*图 1 · 上排从造影序列出发，展示血管树掩膜与逐帧显影两种输出。下排展示不确定区域的处理、细血管弱信号补偿和最终掩膜的生成。*

## 放大同一处血管，比较分割结果

[![图 2：DIAS 和 DSCA 四例分割结果及局部放大](assets/comparison.png)](assets/comparison.png)

*图 2 · 从左到右依次为输入投影和各方法的结果，最右列是 AnViF。金框对应相同的放大区域，白色表示正确检出，粉色表示误检，青色表示漏检。前两例和后两例分别接近各自队列中 AnViF Dice 的中位数和第 10 百分位。*

## 细分支、粗主干与血管连通性

[![图 3：细血管召回率、粗主干召回率和连通分量数量误差](assets/structure.png)](assets/structure.png)

*图 3 · 前两栏分别衡量细血管和粗主干的召回率，越高越好。第三栏衡量连通分量数量误差，越低越好。*

## 研究预览版

**AnViF: Anatomy–Visibility Factorization for Unsupervised Vessel Segmentation in Cerebral DSA**

[阅读算法伪代码](PSEUDOCODE.md) · [克隆仓库后打开离线演示](docs/index.html)

正式实现计划在论文发表后公开。图 1 至图 3 来自论文手稿。演示中的 Dice 采用阈值扫描结果，仅描述所选病例。显影分数未经概率校准，解剖初标供研究核对，不能用于临床诊断。
