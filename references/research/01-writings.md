# Track 1 底稿：学术著作、综述与课程讲义分析（王建方 Prof. Jianfang Wang）

> **来源声明与检索说明**：
> 1. 文献计量与论文元数据通过 **OpenAlex** API（author ID [`A5053188695`](https://openalex.org/A5053188695)，ORCID [`0000-0002-2467-8751`](https://orcid.org/0000-0002-2467-8751)，CUHK 机构 ID [`I177725633`](https://openalex.org/I177725633)）获取，并与课题组官网论文目录（[`https://jfwang.nanoseedz.com/publications/`](https://jfwang.nanoseedz.com/publications/)）及 CUHK 学者档案（[`https://research.cuhk.edu.hk/en/persons/jianfang-wang`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）逐条交叉清洗去噪，原始清洗数据存至 [`references/sources/openalex-publications.json`](../sources/openalex-publications.json)。
> 2. 课程讲义全部核自本地一手英文教学档案（`e:\Gemini\5738_PPT\AMSC5738_Surface Science and Thin Film Technology\EN\` 及 `Homework\`、`EAXM\`）；第 2 章缺页（2.7–2.12，Slides 15–67）仅从 `explain/Chapter_2_Vacuum_67页逐页精讲.pdf` 页面上方嵌入的原版英文幻灯片图像与框内英文原文提取，**未引用任何 AI 中文讲解文字作为本人言论**。详情见 [`references/sources/amsc5738-slides-digest.md`](../sources/amsc5738-slides-digest.md)。
> 3. 严格未采用任何知乎、微信公众号、百度百科或百度知道内容。

---

## 一、出版全景与数据清洗发现（OpenAlex × 课题组官网交叉核验）

### 他做的（计量事实 `[一手/交叉印证]`）
- **OpenAlex 同名消歧陷阱与清洗结果**：OpenAlex 将多名同名作者（包括同济大学老年医学、苏州科技大学/哈工大厌氧氨氧化污水处理、国防科大、内蒙古农大等）合并进了 [`A5053188695`](https://openalex.org/A5053188695)（原始显示 507 篇、50,682 次引用）。经按作者机构与课题组官网 [`jfwang.nanoseedz.com/publications/`](https://jfwang.nanoseedz.com/publications/)（截至 2026 年共编号 337 篇，另有数篇综述/社论及合作书章）逐条比对，剔除 136 条同名噪声并补全 16 条漏索引条目后，得到 **369 篇经核实的纯正学术产出**，**总被引 49,401 次**、**$h$-index = 106**、**$i_{10}$-index = 298**（[`openalex-publications.json`](../sources/openalex-publications.json)；CUHK 官方页自述为 Google Scholar $>46,000$ 次引用、$>300$ 篇论文，[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）。
- **分阶段产出节奏**（[`openalex-publications.json`](../sources/openalex-publications.json)）：
  - **1994–2002（本科/北大硕士/哈佛博士）**：10 篇（高引极集中，含 3 篇 *Nature*/*Science*）。
  - **2003–2005（UCSB 博士后）**：8 篇（介孔氧化物与受限自组装）。
  - **2006–2015（CUHK 助理教授→正教授）**：136 篇（胶体金纳米棒/纳米双锥合成、光学定量与等离激元调控爆发期）。
  - **2016–2020（CUHK 正教授→裘槎优秀科研者）**：103 篇（等离激元光催化固氮/氧化、主动等离激元、SERS、纳米杯磁性等离激元）。
  - **2021–2027（物理系主任及近期）**：112 篇，其中 **2023–2027 年占 69 篇**（手性等离激元纳米晶与自旋霍尔效应、2D TMDC NPoM 强耦合/谷相干极化激元、无肖特基势垒等离子体光催化、MOF-NPoM SERS 分子富集）。
- **核心发文期刊分布**（Top 10，[`openalex-publications.json`](../sources/openalex-publications.json)）：*ACS Nano* (32)、*Nanoscale* (30)、*Small* (23)、*Adv. Opt. Mater.* (19)、*Adv. Mater.* (18)、*J. Am. Chem. Soc.* (17)、*Nano Lett.* (14)、*Angew. Chem. Int. Ed.* (14)、*J. Phys. Chem. C* (14)、*ACS Appl. Mater. Interfaces* (14)、*Adv. Funct. Mater.* (13)、*Nat. Commun.* (5)；另有 3 篇 *Chem. Rev.*、1 篇 *Chem. Soc. Rev.*、1 篇 *Acc. Chem. Res.*。

---

## 二、科研著作脉络：从软件副修与气相纳米线，到胶体等离激元、二维极化激元与手性光学

### 阶段 1（1994–1999）：软件副修底色与稀土萃取计算（USTC / 北大）
- **他做的 `[一手]`**：
  - 1993 年获中国科学技术大学无机化学学士（**辅修软件设计**），1996 年获北京大学无机化学硕士（[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）。
  - 科研生涯**第一篇正式发表论文**并非合成实验，而是一个**电子衍射图像强度测量软件程序**：T. Z. Cheng, J. F. Wang, Z. H. Wan, B. D. Sha, *"EDIM93: a program for electron diffraction intensity measurement from photographic data"*, *J. Appl. Crystallogr.* 27, 430–432 (1994), [`https://doi.org/10.1107/s0021889893012968`](https://doi.org/10.1107/s0021889893012968)（[`nanoseedz.com/publications/`](https://jfwang.nanoseedz.com/publications/) #1）。
  - 北大硕士阶段随严纯华（C. H. Yan）发表稀土溶剂萃取电子结构与**牛顿-拉夫逊多组分萃取平衡数值模拟及 EDXRF 自动控制软件**论文（*J. Alloys Compd.* 1996, *J. Rare Earths* 1996/1999, *Anal. Chim. Acta* 2000，[`nanoseedz.com/publications/`](https://jfwang.nanoseedz.com/publications/) #2–4, #6）。
- **我推断的**：早期「软件设计辅修 + 电子衍射程序 + 萃取数学建模」训练，使他在日后课题组里高度重视用数值模拟（FDTD 电磁计算）去严格交叉验证单颗粒暗场散射光谱实验，也在 AMSC5738 作业（`Homework 1 Q(3)`）要求学生用软件完成麦克斯韦-玻尔兹曼高能尾积分。

### 阶段 2（1999–2002）：哈佛 Lieber 组——气相外延与一维半导体纳米线光物理
- **他做的 `[一手]`**：
  - 博士师从 Charles M. Lieber，1999 年起先做 $\mathrm{MoO_3}$ 纳米晶摩擦润滑（*J. Phys. Chem. B* 1999，[`nanoseedz.com`](https://jfwang.nanoseedz.com/publications/) #5），随即切入激光烧蚀/VLS 气相合成一维半导体纳米线：
  - *Appl. Phys. Lett.* 2000 合成并测量 $\mathrm{GaAs}$ 纳米线光学性质（330 次引用，[`https://doi.org/10.1063/1.125956`](https://doi.org/10.1063/1.125956)）；
  - *Nature* 2001, 409, 66–69（3,626 次引用，他最高被引论文，[`https://doi.org/10.1038/35051047`](https://doi.org/10.1038/35051047)）证明单个 $\mathrm{InP}$ 纳米线可作为纳米电子与光电子器件构建单元；
  - *Appl. Phys. Lett.* 2001 exploiting **well-defined gold nanoclusters as catalysts via VLS mechanism** 实现单晶 $\mathrm{Si}$ 纳米线直径精准控制（1,306 次引用，[`https://doi.org/10.1063/1.1363692`](https://doi.org/10.1063/1.1363692)）；
  - **代表作 *Science* 2001（第一作者）**：J. Wang, M. S. Gudiksen, X. Duan, Y. Cui, C. M. Lieber, *"Highly Polarized Photoluminescence and Photodetection from Single Indium Phosphide Nanowires"*, *Science* 293, 1455–1457 (2001)（2,014 次引用，[`https://doi.org/10.1126/science.1062340`](https://doi.org/10.1126/science.1062340) / [`W2033787520`](https://openalex.org/W2033787520)）——通过单根孤立 $\mathrm{InP}$ 纳米线的偏振分辨光致发光（PL）与光电导测量，揭示沿长轴与垂直长轴之间高达数量级的巨偏振各向异性，将其归因于介电限域效应（dielectric contrast）。
  - *Nature* 2002（2,964 次引用，[`https://doi.org/10.1038/415617a`](https://doi.org/10.1038/415617a)）实现轴向调制的纳米线超晶格（`GaAs/GaP`, `n-Si/p-Si` 等）。
- **他说的 / 做的与课程的直接桥接 `[一手]`**：在 AMSC5738 `Chapter 5 Epitaxy.pdf` Slide 29（"Nanowire superlattices"）中，他直接将 **Nano Letters 封面纳米线异质结超晶格**与化学合成 $\mathrm{CdS/Ag_2S}$、脉冲激光沉积 $\mathrm{Si/SiGe}$ 超晶格并列于外延量子阱之后；而哈佛时期的气相生长、脉冲激光烧蚀与高真空输运经验，正与 AMSC5738 第 1、3、5、6 章完全同构。

### 阶段 3（2002–2005）：UCSB Stucky 组——介孔模板、纳米限域与「转入胶体金属纳米晶」前夜
- **他做的 `[一手]`**：
  - 2002–2005 年在 UCSB Galen D. Stucky 组从事博士后研究（[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)），发表介孔二氧化硅纳米纤维形态控制（*JACS* 2003；*Chem. Mater.* 2004；*Angew. Chem.* 2005）、多位点光存储复合介孔材料（*Adv. Funct. Mater.* 2004，[`https://doi.org/10.1002/adfm.200400032`](https://doi.org/10.1002/adfm.200400032)），以及合作发表 *Nat. Mater.* 2004, 3, 816–822 *"Composite mesostructures by nano-confinement"*（685 次引用，[`https://doi.org/10.1038/nmat1230`](https://doi.org/10.1038/nmat1230)）。
  - 临赴 CUHK 物理系履新前后，已与 C.-K. Tsung、Stucky 合作将金纳米棒嵌入介孔二氧化硅纳米纤维内部（*Adv. Funct. Mater.* 2006），并发现温和氧化对单晶金纳米棒的选择性端面缩短（*JACS* 2006，343 次引用，[`https://doi.org/10.1021/ja060447t`](https://doi.org/10.1021/ja060447t)）。

### 阶段 4（2005–2021）：CUHK 确立国际地位——金纳米棒/纳米双锥的「形貌-纯度-光学定量」工程体系
- **他做的与他说的 `[一手]`**：
  1. **纵向等离激元光学参数解耦（*ACS Nano* 2008 & *Langmuir* 2008）**：
     - 在 *ACS Nano* 2008, 2, 677–686（638 次引用，[`https://doi.org/10.1021/nn7003603`](https://doi.org/10.1021/nn7003603)）中，将**各向异性缩短**（保持直径、减短长度）与**横向外延包覆生长**（保持长度、增大直径）结合，制备出同波段但截面迥异的两套金纳米棒系列，以 Gans 理论与 FDTD 证明在固定长径比下散射/消光比随直径线性增长。
     - 在 *Langmuir* 2008, 24, 5233–5237（1,504 次引用，[`https://doi.org/10.1021/la800305j`](https://doi.org/10.1021/la800305j)）系统对比纳米球、立方体、分支、棒与双锥的折射率灵敏度：球形仅 `44 nm/RIU`，纳米分支最高达 `703 nm/RIU`，而**金纳米双锥（Au NBPs）拥有最高品质因数（FOM 从 1.7 随长径比升至 4.5）**。
  2. **攻克金纳米双锥纯度瓶颈（*Small* 2007 → *Adv. Opt. Mater.* 2015 → *Acc. Chem. Res.* 2019）**：
     - 早在 *Small* 2007（255 次引用，[`https://doi.org/10.1002/smll.200700379`](https://doi.org/10.1002/smll.200700379)）便注意到五重孪晶纳米双锥收率偏低及曲率导向氧化特性；直至 *Adv. Opt. Mater.* 2015, 3, 801–812（293 次引用，[`https://doi.org/10.1002/adom.201400505`](https://doi.org/10.1002/adom.201400505)），他设计的**四步组合工艺（种子生长 + 银层过生长 → 耗尽引力自沉降分离 → 化学刻蚀除银）**将此前长期卡在 `<60%`（早期 ~30%）的 Au NBP 数量纯度直接推至**接近 100%**，纵模波长覆盖 `~700–1200 nm`，实证 Au NBP 在峰宽、FOM、双光子发光与 SERS 上全面优于单晶 Au NR。
     - 在 *Acc. Chem. Res.* 2019, 52, 2136–2146（260 次引用，[`https://doi.org/10.1021/acs.accounts.9b00230`](https://doi.org/10.1021/acs.accounts.9b00230)）摘要中，他明晰概括这种几何-晶态本质差异：Au NBP 具有**五个等角分布且平行于长轴的孪晶面**与尖锐两端，并能利用五重孪晶作为**结构导向模板**去外延生长其他金属纳米结构。
  3. **四篇领域基石级大综述（2013–2023）**：
     - *Chem. Soc. Rev.* 2013, 42, 2679–2724（1,983 次引用，[`https://doi.org/10.1039/c2cs35367a`](https://doi.org/10.1039/c2cs35367a)）：金纳米棒生长、组装、杂化与等离激元光学的百科全书。
     - *Adv. Mater.* 2014, 26, 5274–5309（1,125 次引用，[`https://doi.org/10.1002/adma.201400203`](https://doi.org/10.1002/adma.201400203)）：金属/半导体杂化结构的等离子体-激子与能量转移协同设计。
     - *Chem. Rev.* 2018, 118, 3054–3099（731 次引用，[`https://doi.org/10.1021/acs.chemrev.7b00252`](https://doi.org/10.1021/acs.chemrev.7b00252)）：系统建立主动等离激元（Active Plasmonics）物理调控理论框架。
     - *Chem. Rev.* 2021, 121, 13342–13453（714 次引用，[`https://doi.org/10.1021/acs.chemrev.1c00422`](https://doi.org/10.1021/acs.chemrev.1c00422)）与 *Chem. Rev.* 2023, 123, 6891–6952（2,111 次引用，[`https://doi.org/10.1021/acs.chemrev.3c00159`](https://doi.org/10.1021/acs.chemrev.3c00159)）：确立金纳米棒为“最多才多艺的等离激元纳米粒子”，并协同徐红星综述光热转换纳米材料的能量守恒机理与纳米尺度测温表征。
  4. **等离激元传感与光化学能量利用路线**：
     - **传感器件**：*Nat. Commun.* 2013（788 次引用，[`https://doi.org/10.1038/ncomms3381`](https://doi.org/10.1038/ncomms3381)）做出 FOM 逼近理论极限的「金蘑菇阵列」；*Nanoscale Horiz.* 2024 联合国际团队撰写传感进展与挑战综述（232 次引用，[`https://doi.org/10.1039/d4nh00226a`](https://doi.org/10.1039/d4nh00226a)）。
     - **从肖特基结热载流子到「无肖特基势垒（Schottky-barrier-free）」范式**：早期做 `Au-Pd` 铃木偶联（*JACS* 2013，721 次引用，[`https://doi.org/10.1021/ja310501y`](https://doi.org/10.1021/ja310501y)）、`Au/BiOCl` 氧空位选择性苯甲醇氧化（*JACS* 2017，872 次引用，[`https://doi.org/10.1021/jacs.6b12850`](https://doi.org/10.1021/jacs.6b12850)）、`Au/超薄TiO2` 固氮（*JACS* 2018，514 次引用，[`https://doi.org/10.1021/jacs.8b03537`](https://doi.org/10.1021/jacs.8b03537)）。但他在 *ACS Nano* 2021 Perspective *"How to Utilize Excited Plasmon Energy Efficiently"*（[`https://doi.org/10.1021/acsnano.1c02627`](https://doi.org/10.1021/acsnano.1c02627)）坦承热载流子寿命短与电荷转移效率瓶颈；随后在 *Adv. Mater.* 2021（[`https://doi.org/10.1002/adma.202104226`](https://doi.org/10.1002/adma.202104226)）提出**“一石二鸟”无肖特基势垒设计**：直接用含氧空位 $\mathrm{MoO_{3-x}}$ 等离激元半导体（既作 $\mathrm{N_2}$ 化学吸附活性位，又直接产生 LSPR 热载流子，避开金属/半导体肖特基界面损耗，在 `1064 nm` 仍具 $>1\%$ 表观量子效率）。该概念延续至 2025–2026 年的 `TiN/TiO2`（*ACS AMI* 2025）、`WO3` 基双功能光催化（*Adv. Mater.* 2026）、`MoO3-x/Ag` 空气固氮太阳能转换率 $>0.28\%$（*Adv. Mater.* 2025）及 `RuCu` 纳米合金尿素光合成（*JACS* 2026，[`https://doi.org/10.1021/jacs.6c18367`](https://doi.org/10.1021/jacs.6c18367)）。

### 阶段 5（2019–2026 最新前沿）：课题组四大当前支柱（二维激子-NPoM 强耦合、手性等离激元自旋光学、光催化、MOF-SERS）
- **他说的 `[一手]`**：在课题组主页 [`jfwang.nanoseedz.com`](https://jfwang.nanoseedz.com/) 明确宣布当前四大方向为：`(1) Chiral plasmonic nanoparticles; (2) Plasmonic control of 2D excitons; (3) Plasmon-driven photocatalysis; (4) SERS-based detection`，强调“These projects are highly interdisciplinary. We aim at both fundamental scientific understanding and technological applications.”
- **他做的 2023–2026 代表性新突破 `[一手]`**：
  1. **二维材料激子–NPoM 纳米腔强耦合与室温谷相干**：
     - *ACS Nano* 2023（[`https://doi.org/10.1021/acsnano.2c09099`](https://doi.org/10.1021/acsnano.2c09099)）：利用不对称胶体金纳米杯（Au nanocup）的**磁等离激元（magnetic plasmon）**，仅通过调控单颗粒在 $\mathrm{WS_2}$ 单层上的空间取向即可把耦合从弱耦合扫至强耦合，拉比劈裂达 `106 meV`。
     - *Opto-Electron. Sci.* 2024 综述（[`https://doi.org/10.29026/oes.2024.240011`](https://doi.org/10.29026/oes.2024.240011)，90 次引用）：系统梳理 NPoM 亚纳米间隙对二维材料激子、声子与量子隧穿的调控，特别指出单原子厚度 2D 材料为**亚纳米尺度量子等离激元场探测**提供天然标尺。
     - *ACS Nano* 2025（[`https://doi.org/10.1021/acsnano.5c06093`](https://doi.org/10.1021/acsnano.5c06093)）：在 $\mathrm{WSe_2}$ 单层夹心金纳米盘-镜面（Au-nanodisk-on-mirror）腔中，在**室温及无外加磁场**条件下、在**小于 145 nm 空间尺度**实现谷相干（valley coherence）极化激元，突破传统 DBR 微腔需要 `~4 K` 与高达 `9 T` 磁场的限制。
     - *Laser Photonics Rev.* 2025（[`https://doi.org/10.1002/lpor.202402012`](https://doi.org/10.1002/lpor.202402012)）室温点亮 $\mathrm{WSe_2}$ 暗激子；*ACS Nano* 2026（20, 8579–8588，[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）构建金字塔阵列分层纳米腔同时探测 $\mathrm{WSe_2}$ 多类激子。
  2. **手性等离激元合成、圆偏振 OLED 与光子自旋霍尔效应**：
     - *Nat. Commun.* 2023, 14, 3783（[`https://doi.org/10.1038/s41467-023-39456-8`](https://doi.org/10.1038/s41467-023-39456-8)，128 次引用）：用**卤素辅助差异生长**从各向异性金纳米盘种子湿法宏量合成三重对称手性三曲星（nanotriskelions），单颗粒散射不对称因子 $g$-factor 分别达 `+0.57` 与 `-0.49`。
     - *Nat. Commun.* 2025, 16, 1658（[`https://doi.org/10.1038/s41467-025-57000-8`](https://doi.org/10.1038/s41467-025-57000-8)，48 次引用，入选 *Nat. Commun.* Editors' Highlights）：将手性等离激元纳米晶与超分子聚集体杂化制备圆偏振 OLED（CP-OLED），实现 `EQE = 2.5%`、`g_EL = 0.31`。
     - *Nat. Commun.* 2026, 17, 3246（[`https://doi.org/10.1038/s41467-026-70039-5`](https://doi.org/10.1038/s41467-026-70039-5)）：将左右旋手性金纳米立方体（chiral Au NC）定点装配于银纳米线（Ag NW）中点，实验验证并利用**光子自旋霍尔效应（photonic spin-Hall effect）**实现手性调控的 SPP 定向路由及 TMDC 谷极化激元定向发射。
     - 2026 年亦延伸出无激发依赖手性 SERS 定量（*Nano Lett.* 2026, 26, 6112）、扭曲二聚体近完美手性自旋-轨道转换（[`https://doi.org/10.1021/acs.nanolett.6c02728`](https://doi.org/10.1021/acs.nanolett.6c02728)）、磁等离激元增强手性金纳米杯（[`https://doi.org/10.1021/acsnano.6c09477`](https://doi.org/10.1021/acsnano.6c09477)）及纳米腔激子-等离激元杂化态（plexciton）手性反转（[`https://doi.org/10.1021/acsnano.5c20491`](https://doi.org/10.1021/acsnano.5c20491)）。
  3. **MOF–NPoM 间隙富集 SERS**：
     - *ACS Nano* 2024（[`https://doi.org/10.1021/acsnano.4c00208`](https://doi.org/10.1021/acsnano.4c00208)，121 次引用）用可调厚度的 `ZIF-8` 壳层充当 Au 纳米晶与金膜之间的间隙垫片兼分子捕集器，将难以吸附到金属表面的挥发性有机物（VOCs）拉进电磁热点，检测限达 $10^{-2}\ \mathrm{mg\,m^{-3}}$；*Nano Lett.* 2026（[`https://doi.org/10.1021/acs.nanolett.6c05098`](https://doi.org/10.1021/acs.nanolett.6c05098)）进一步改用拉曼惰性 MOF 纳米带作垫片以消除背景干扰。

---

## 三、课程讲义（AMSC5738）与教科书选择解剖：他保留什么、砍掉什么、如何跨界嫁接

### 1. 他说的（课程自我定位与设计告白 `[一手]`）
在 `EN/Notes for the course.pdf`（Slides 5–8）与 `EN/oral presentation.pdf`（Slides 3–4）中，王建方对 AMSC5738 的设计思路毫无掩饰：
- `"An experimental course. Emphasize how to apply learned knowledge to problem solving."`（`Notes Slide 6, 8`）
- `"Lack coherency among the contents; Contain many sub-topics, which are not closely related; Many qualitative descriptions and estimations, without rigorous derivations."`（`Notes Slide 6`）
- `"Many words on slides for better understanding."`（`Notes Slide 7`）
- `"Approach 2 - Use only with prior permission: The use of AI tools is permitted when students study the course materials, work on the homework assignments, and prepare for their oral presentations. It is not allowed in the mid-term exam or final exam."`（`Notes Slide 5`）
- `"I highly suggest you work and submit homework assignments and give oral presentations. Their points are easy to get. The points for the two exams are not easy. The exams will consist of multiple-choice questions and long questions. The former are taken from the lecture slides, and the latter are modified from questions in the homework assignments."`（`Notes Slide 8`）

### 2. 他做的（讲义 vs. 六本指定教材的精密对标 `[一手]`）
经将 6 份英文课件全部 409 页与 `surface` 技能内置的 6 本原版教材（Smith 1995、Ohring 1992、Oura 2003、Jones & Hitchman 2009、Lüth 2001/2015、Hudson 1992）逐章检索对比（见 [`amsc5738-slides-digest.md`](../sources/amsc5738-slides-digest.md) 第 4 节），发现极其鲜明的选择性剪裁：
1. **单主干重度依赖 Donald L. Smith（1995）**：
   - 课程主纲几乎 1 比 1 复刻化学工程出身、兼有工业薄膜研发（Xerox PARC）经验的 **Donald L. Smith** 的章节与子节顺序：Smith 第 2+3 章 $\to$ AMSC5738 第 2 章（2.1–2.12）；Smith 第 4 章（4.1–4.8）$\to$ 第 3 章（3.1–3.8）；Smith 第 5 章（5.1–5.7）$\to$ 第 4 章（4.1–4.7）；Smith 第 6 章（6.1–6.3）$\to$ 第 5 章（5.1–5.3）；Smith 第 7 章（7.1–7.4）$\to$ 第 6 章（6.1–6.4）。连同一数值算例（$5\ \mathrm{g\ Sb}$ 在 $500\ ^\circ\mathrm{C}$ 辐射时间常数 $\tau=82\ \mathrm{s}$，`Ch3 Slide 33` $\leftrightarrow$ Smith p. 115；虚漏加热器气袋，`Ch2 Slide 63` $\leftrightarrow$ Smith Fig. 3.5 p. 81）也直接沿用 Smith。
   - **Milton Ohring（1992）** 仅作为局部插图与表格补充（如金刚石应用表 `Ch1 Slide 23`、真空计/漏率曲线 `Ch2 Slides 33, 41, 62`、基础晶体学图）。
   - **Jones & Hitchman（2009）、Oura（2003）、Lüth（2001/2015）、Hudson（1992）与 Alford（2007）几乎未被讲义正面展开**：在 `Notes Slide 4` 他直接把 Hudson 从 6 本参考书中删去；第 6 章 CVD 照搬 Smith Ch 7 的流体/边界层/热力学传输框架，几乎略过 Jones & Hitchman 全书主打的有机金属配体化学与 ALD；Oura/Lüth 的 UHV 表面态、能带弯曲、LEED/STM 电子谱学以及 Alford 的薄膜表征（名义上的第 7/8 章）在 12 周授课课件中均未出现。
2. **「课堂砍推导、作业练推导、考试改作业」的三段式分工**：
   - 课堂课件里，他系统**省略繁复微积分或微分方程求解**（例如：略去麦克斯韦-玻尔兹曼 $v_{\mathrm{mp}}$ 推导、略去自由分子区气相传热 $h_c$ 推导、略去旋转盘轴对称 Navier-Stokes 边值 ODE 推导、**甚至删去了列在 `Ch4 Slide 2` 目录里的 `4.8 Temperature control` 与 `Ch5 Slide 2` 目录里的 `5.4–5.7` 全部幻灯片**）；
   - 转而在允许使用 AI 的作业中**强迫补回精确推导**（`HW1 Q(2)` 指定写出 $v_{\mathrm{mp}}$ 详细步骤、“because one can easily find the answer on the web”；`HW2 Q(5)` 推导薄膜多光束干涉级数；`HW3 Q(5)` 推导双板多次反射辐射温差 $\Delta T(\varepsilon, T_h)$；`HW5 Q(2)` 推导平板层流泊肃叶速度分布），最后在闭卷期中考试（`Midterm Q(23)`）将 `HW3 Q(5)` 升级为带中间托盘（pallet）的三板模型（对应 Smith Fig. 5.45）！
3. **跨界嫁接个人纳米科研品味到 1995 年薄膜微电子教材**：
   - 在 Smith 的传统硅/III-V 半导体薄膜骨架中，王建方主动嵌入大量自己背景相关的现代材料文献：
     - `Ch1 Slides 20–31`：用大量篇幅讲**中国洛阳 HPHT 金刚石压机、CVD 单晶金刚石高迁移率（*Science* 2002）、掺硼金刚石超导（*Nature* 2004）与 $\mathrm{Pb/Si}$ 量子阱超导振荡（*Science* 2004）**，并直接连接自己在物理系北座 G24 室的电子束蒸发系统（`Ch1 Slide 34`）。
     - `Ch4 Slides 39–41, 59–61, 68, 71–74, 84, 114`：讲晶体结构与成核形状时，直接引入 **Alivisatos 胶体 $\mathrm{CdX}$ 四足纳米晶（*Nat. Mater.* 2003, *Nature* 2004）**、**夏幼南五重孪晶胶体金属纳米晶（`Ch4 Slide 60`）**、单层 $\mathrm{MoS_2}$ 晶界（*Nat. Mater.* 2013）、生物矿化方解石与手性倾斜沉积（*Nat. Mater.* 2013）。
     - `Ch5 Slides 26–31`：外延应用讲完半导体 2DEG 与激光器后，直接跳跃到**二维 $\mathrm{TMDC}$ 应变超晶格（*Nature* 2017 / *Science* 2018）、魔角石墨烯 Moiré 超晶格（*Nature* 2018）、纳米线超晶格（`Slide 29`，呼应他哈佛时期的 *Nature* 2002 工作）与胶体纳米粒子超晶体（`Slides 30–31`）**。
     - `EN/oral presentation.pdf` 指定的 16 个顶刊文献报告（2012–2025），**11 个聚焦二维材料 CVD/外延/异质结，另含外延银膜等离激元纳米激光器（*Science* 2012）与超表面金属透镜（*Science* 2016 / *Nat. Nanotechnol.* 2018）**。
4. **七大反复出现的物理与工程核心锚点（Recurring Anchors `[一手]`）**：
   1) **Knudsen 入射通量方程作为通用换算尺**（`Ch2 s.13–14`, `Ch3 s.13–14`, `Ch4 s.9–11`, `Ch6 s.47`）：把抽象的分子碰撞速率直接锚定到可测量的气压 $p$、膜厚增长率 $dh/dt$ 与单分子层时间（$1\ \mathrm{L} \approx 0.2\ \mathrm{ML}$）。
   2) **薄膜纯度 = 主膜通量与杂质通量之比**（`Ch2 s.13`, `HW1 Q(6)`）：不只背真空等级名词，而是算杂质分压占比（如 $1.8\ \mu\mathrm{m/h}$ 下要达 $99.9\%$ 纯度需杂质 $p < 10^{-6}\ \mathrm{Pa}$）。
   3) **热力学平衡限 vs. 动力学控制与冻结**（`Ch3 s.2–15`, `Ch4 s.56–57`, `Ch5 s.35`, `Ch6 s.31–45`）：反复提醒“反应在热力学上可行 $\neq$ 实验时间内能发生”，且“实验阿伦尼乌斯斜率极小可能根本不是低 $E_a$ 化学反应，而是扩散控制”。
   4) **前驱体物理吸附捕获 ($\delta$) 与脱附 ($k_d$) 竞争窗口**（`Ch4 s.8–12, 20`）：说明为什么基底温度 $T_s$ 存在“低温未激活—中温高迁移光滑—高温再蒸发/脱附”的有限工艺窗口。
   5) **同源温度 $T_s/T_m$ 主导的 Z1 / ZT / Z2 / Z3 结构区模型**（`Ch4 s.75–80`, `Midterm Q(17–19)`）：区分“扩散冻结下的随机粗糙化+自遮蔽（$\Lambda < a$）”与“表面曲率驱动的 Gibbs-Thomson 晶粒粗化（$\Lambda > a$）”。
   6) **真空中的辐射热耦合、时间常数 $\tau$ 与发射率 $\varepsilon$ 陷井**（`Ch2 s.23`, `Ch3 s.30–33`, `HW3 Q(5)`, `Midterm Q(23)`）：强调低真空/高真空中气体对流消失，光亮金属（$\varepsilon=0.1$）与氧化金属（$\varepsilon=0.7$）会导致巨大的加热器-托盘-衬底温差 $\Delta T$ 与长达数十秒的热响应滞后。
   7) **CVD 反应控制 vs. 扩散控制双阻模型（$f_0$ 判据）**（`Ch6 s.56–59`）：用单一无量纲耗尽分数 $f_0 = (n_z - n_0)/n_z$ 判断反应器该优先保流场均匀性还是保温度均匀性。

---

## 四、别人说他的（公开文献与学术平台反馈 `[二手]`）

- **高引用与官方认可**：OpenAlex/CUHK 记录显示其长期位居高被引作者行列，*Nat. Commun.* 2023（金纳米三曲星）获选 Materials Science & Chemistry 焦点专题，*Nat. Commun.* 2025（CP-OLEDs）获选 Inorganic & Physical Chemistry Editors' Highlights（[`jfwang.nanoseedz.com`](https://jfwang.nanoseedz.com/)），并获 2020 年度裘槎优秀科研者奖及 2019 年 RSC Fellow（[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）。
- **与课程/学界的关联**：他与徐红星、Halas、Nordlander 等共同组织 2026 年第 7 届纳米光子学前沿国际会议（FOP7 2026，Croucher 资助），显示其在国际等离激元物理界的核心组织地位（[`research.cuhk.edu.hk`](https://research.cuhk.edu.hk/en/persons/jianfang-wang)）。*(注：对合成敏感性、光热与热电子争议及教学难度的外部批评详见 Track 4 底稿 `04-external-views.md`。)*

---

## 五、我推断的（跨材料推理 `[我推断]`）

1. **「化学学位 × 物理系主任 × 化工教材」的认知统一体**：表面上看，他本硕博均为化学出身（USTC 无机化学、PKU 无机化学、Harvard 物理化学），却任 CUHK 物理系主任并讲授薄膜技术。实际核验其著作与讲义后可以推断，**他的思维底层是「物理化学与化学工程式的直觉定量建模（phenomenological modeling + order-of-magnitude scaling）」**——他之所以 85%+ 选用化工背景的 Donald L. Smith 而冷落表面物理系谱的 Lüth（量子表面态）和 Oura（UHV 电子衍射），是因为 Smith 的思维方式（通量平衡、稳态竞争、无量纲判据、能量势垒与实验可观测量直连）与他做胶体纳米晶动力学调控、FDTD 对标单颗粒暗场散射光谱的科研习惯完全同频。
2. **「科研前沿反向塑造教学取舍」**：他自述“不讲液相镀膜（电镀），只讲气相薄膜”（`Ch1 Slide 32`），但讲到晶体形态和外延超晶格时又忍不住放进 Alivisatos、夏幼南、纳米线超晶格与纳米粒子超晶体——说明他在课堂上用自己的纳米物理化学视角重写了传统微电子薄膜课的举例层，却保持工程公式层的极简实用主义。
3. **「反死记硬背的 AI 时代评估策略」**：他在 `Notes Slide 5–8` 与 `HW1 Q(2)` 里展示出对大模型极为清醒的态度——允许课下用 AI 辅助理解和做题，但把“需要严格代数/微积分展开的步骤”放到作业里查过程，把“需要物理图景辨析和边界条件改造的计算（如把 2 板辐射改成 3 板托盘模型）”放到闭卷考试占 60% 权重，以此筛选真正掌握物理图像而非复制 AI 答案的学生。

---

## 六、和先验不一样的地方（对比 `00-prior.md`）

1. **`[推翻]` 课堂并不追求「传统教材章节均摊 + 数学推导严谨性」**：`00-prior.md` 认为他按标准表面/薄膜教材顺讲且注重严格数学推导；事实恰恰相反——他自己在 `Notes Slide 6` 写明课程 **“Lack coherency among the contents... Many qualitative descriptions and estimations, without rigorous derivations”**，课堂几乎完全围绕 **Donald L. Smith (1995)** 一本书（Ch 2–7）裁剪骨架，连 Smith 里的 `4.8` 和 `5.4–5.7` 都在讲义中被截断，把严格推导（如 $v_{\mathrm{mp}}$、薄膜级数、辐射 $\Delta T$、平板泊肃叶流）刻意转移到作业中训练。
2. **`[推翻]` 并非「严格禁止或回避 AI 工具」**：`00-prior.md` 猜想他对大模型持保守禁止态度；实证 `Notes Slide 5` 明确写着 **Approach 2**——允许在学习、作业和口头汇报中使用 AI，甚至在 `HW1 Q(3)` 明确要求使用软件算定积分，只在闭卷期中/期末禁止 AI，并直接在 `HW1 Q(2)` 点破“answer can be easily found on the web”以倒逼写清推导步骤。
3. **`[推翻]` 口头汇报绝非「常规课程收尾」，且科研前沿深度嵌入日常讲义**：`00-prior.md` 以为胶体化学研究与真空薄膜课程关联弱、口头汇报只是收尾；实际上他把 **25% 成绩**押在 16 篇 2012–2025 年 *Science*/*Nature* 顶刊（尤其是 2D 材料 CVD/远程外延/转角与等离激元纳米激光器），明确要求读 Supporting Information 并与课程理论挂钩，且早在哈佛博士期他就是做气相半导体纳米线（*Nature* 2001/2002, *Science* 2001）出身，课程第 5 章 Slide 29 更直接回扣到纳米线超晶格与纳米晶超晶体。
4. **`[推翻]` 幻灯片并非「精简提纲为主」，而讲演要求却相反**：`00-prior.md` 预设 PPT 以精简提纲为主；实际上他在 `Notes Slide 7` 专门声明 **“Many words on slides for better understanding”**（讲义满是大段解释性完整英文段落，方便自学与考前阅读），但反过来对学生口头汇报的 `oral presentation.pdf` Slide 4 严厉要求 **“Don't put too many words on the slide”**——教学材料与科学报告呈现明显“双轨标准”。
5. **`[加深]` 从“化学出身做等离激元”到“软件+气相物理+介孔限域+胶体手性/量子极化激元”的完整光谱**：不仅证实其跨学科背景，更通过 OpenAlex 清洗发现他**人生第一篇论文（1994 *J. Appl. Crystallogr.*）是电子衍射测强软件程序 `EDIM93`**，硕士期做过牛顿-拉夫逊模拟与 EDXRF 自动控制，近年又从传统金纳米棒/双锥跃迁至**室温无磁场 $\mathrm{WSe_2}$ NPoM 谷相干极化激元（*ACS Nano* 2025）**、**手性纳米组装光子自旋霍尔效应（*Nat. Commun.* 2026）**及**无肖特基势垒 $\mathrm{MoO_{3-x}/WO_3/TiN}$ 光催化（*Adv. Mater.* 2021/2025/2026）**。
6. **`[新增]` 发现 OpenAlex 数据库对「Jianfang Wang」存在严重同名污染（136 条误合并）及 Ch 2 课件本地截断事实**：OpenAlex `A5053188695` 混入了同济医学院、苏州科大污水生物脱氮、国防科大等无关文献；经与 `jfwang.nanoseedz.com` 交叉核验后确认干净库为 **369 篇 / 49,401 引 / $h=106$**。同时在本地教材核查中发现 `EN/Chapter 2 Vacuum.pdf` 仅含前 14 页（至 2.6 节），完整 67 页版（含 2.7–2.12）的原版英文幻灯片嵌套在 `explain/Chapter_2_Vacuum_67页逐页精讲.pdf` 中。
7. **`[新增]` 独特的「物理公式迁移与考试升级机制」**：发现讲义刻意略去的 `4.8 Temperature control`（辐射传热与 $\varepsilon$）并非不教不考，而是先在 `Ch3 s.31–33` 铺垫辐射时间常数 $\tau$ 与 $h_r=4\varepsilon\sigma\bar{T}^3$，再在 `HW3 Q(5)` 让学生完整推导双板辐射 $\Delta T(\varepsilon)$，最后在闭卷期中 `Midterm Q(23)` 升级为带托盘的三板辐射模型，形成“课堂定性铺底 $\to$ 作业练推导 $\to$ 考场变几何模型”的闭环工程。
