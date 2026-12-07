# 封存验证集（Holdout Set — 王建方 Prof. Jianfang Wang）

> **封存规则（Anti-Leak Protocol）**：本文件中的 4 个一手高区分度案例及其专属 URL 出处、具体研究决策与考题改造细节**仅用于 Wave 3 双臂盲评验证**。Wave 2 提炼与编写 `SKILL.md`、`references/casebook.md`、`references/voice.md` 及领域辅助文件时，**严禁收录本文件中的保留链接与对应具体事件**，以确保 `quality_check.py` 零泄漏（0 leaks）及验证独立性。

---

## H1
- 出处：https://doi.org/10.1002/smll.201001109 （*Small* 2010, 6(20), 2272–2280，*Understanding the Photothermal Conversion Efficiency of Gold Nanocrystals*，`[一手]`，CUHK 课题组论文 #61）
- 问题：在面向 808 nm 激光光热应用的胶体金纳米晶设计中，假设颗粒形状相同、纵向等离激元共振峰都已经调准匹配到激光波长：（1）为了拿到更高的**光热转换效率**，你会选体积更大的金纳米晶还是体积更小的金纳米晶，为什么？（2）如果要靠测温和包覆壳层进一步提升并验证光热转换效率，你会怎么测量、怎么选壳层材料（为什么纯电介质壳层不够）？
- 他实际怎么说 / 怎么做：
  1. **体积越大效率越低的反直觉规律**：实证发现同形貌金纳米晶在共振对齐条件下，**体积越大，光热转换效率反而越小**（*"For Au nanocrystals with similar shapes, the larger the nanocrystal, the smaller the photothermal conversion efficiency becomes"*）——因为颗粒变大后光散射截面占比上升，入射光更多被弹性散射而非转化为热。
  2. **波长对齐前提**：首先必须将共振峰对齐激发激光波长，当 $\lambda_{\mathrm{LSPR}} = \lambda_{\mathrm{laser}}$ 时溶液温度升至最高（实测达 $\sim 75\,^\circ\mathrm{C}$）。
  3. **热电偶实测 + 能量平衡标定**：不用消光光谱替代产热能力，而是用**热电偶直接测量纳米晶溶液温度随时间变化并基于能量平衡模型**反算光热转换效率（*"directly measuring the temperature of Au nanocrystal solutions with a thermocouple and analyzed on the basis of energy balance"*）。
  4. **窄带隙半导体壳层增益机制**：给金纳米晶包覆壳层时，若只是改变共振峰位（如普通电介质壳/组装移动峰位），会通过失谐或调峰改变效率；真正能净提升光热转换效率的做法是包覆**带隙能量小于激发激光光子能量的半导体材料**（*"semiconductor materials that have band gap energies smaller than the illumination laser energy"*），引入一条额外的光吸收产热通道。
- 为什么选它：立场明确（直接给出反直觉的体积-效率负相关规律与窄带隙半导体壳层判据）、细节具体、可从他「消光 = 吸收 + 散射解耦」与「能量平衡实验标定」的底层心智模型推出，而普通大模型常误答“颗粒越大吸收截面越大越能产热”或“包硅壳防激光熔融”。

---

## H2
- 出处：https://doi.org/10.1021/acs.nanolett.6c05098 （*Nano Letters* 2026, 26(46), 16322–16331，*Raman-Inactive Metal–Organic Framework Nanoribbons as Plasmonic-Nanocavity Spacers and Molecular Trappers for SERS Detection*，`[一手]`，CUHK 课题组论文 #337）
- 问题：在把金属有机框架（MOF）和等离激元纳米颗粒结合做高灵敏表面增强拉曼散射（SERS）传感时，常见路线是在胶体金纳米棒或纳米颗粒外面直接包覆多孔 ZIF-8 等 MOF 壳层来富集待测分子。但当你试图把增强因子推向 $10^{10}$ 量级并适配不同尺寸分子时，会遇到 MOF 自身拉曼信号干扰、MOF 厚度精确控制难以及颗粒间等离激元耦合受限三大瓶颈。你会如何同时重构材料选型与纳腔几何结构来破局？
- 他实际怎么说 / 怎么做：
  1. **直击三重瓶颈**：明确界定传统胶体核@MOF 壳的三个结构障碍——MOF 自身有机配体的**本征拉曼背景干扰**（*"intrinsic Raman interference from MOFs"*）、MOF 尺寸难以精确压到纳米级、以及常规胶体构型的**等离激元耦合受限**（*"restricted plasmon coupling configurations"*）。
  2. **改换平面镜面纳腔架构（NPoM）**：放弃单颗粒外包三维厚壳的思路，改构筑**金膜 / 超薄 MOF 夹层 / 金纳米球（Au-film/MOF/NSs）**的镜面纳腔构型，将金属-金属薄膜间强电磁耦合释放出来。
  3. **以「拉曼静默」MOF 纳米带一举兼任垫片与分子捕集器**：选用**拉曼惰性（Raman-inactive）的亚 10 nm MOF 纳米带**（*"sub-10 nm MOF interlayer"*）夹在金膜与金纳米球之间——一面把电磁热点间隙稳定锁在 `<10 nm` 以最大化场增强，一面靠孔隙跨分子尺寸富集待测物，同时从物理源头彻底消除 MOF 本底拉曼干扰，实现跨多种分子尺寸的 $10^{10}$ 增强因子。
- 为什么选它：2026 年底最新发表（预训练模型未背诵），却高度体现他「用亚 10 nm 超薄层做 NPoM 纳米尺子」+「消除背景干扰源的物理材料替代」双核心模型；不了解他的人通常只答“把 ZIF-8 做薄加算法扣背景”，想不到整套切换到 Au-film / 拉曼惰性 MOF 纳米带 / 金纳米球 NPoM 腔。

---

## H3
- 出处：CUHK *AMSC5738* Class-A 一手英文讲义 `EN/Chapter 6 CVD.pdf`（Slides 56–59，Section `6.4 Diffusion — Diffusion-Limited Deposition`，2026 秋）
- 问题：在设计或诊断一套热壁/冷壁化学气相沉积（CVD）薄膜生长工艺时，遇到以下三个工程决策与排查问题，你会如何判断：（1）如果 A 反应器气相流场分布极不均匀（或需覆盖复杂深沟槽形貌），而 B 反应器衬底表面温度均匀性很难保证，为追求最佳膜厚均匀性，A、B 应分别运行在「表面反应控制」还是「气相扩散控制」区？（2）若只有日常测得的薄膜线性生长速率 $dh/dt$，如何快速估算当前工艺落入哪个区，且这套估算里最不确定的参数是什么？（3）排查控制区时，若先后采用「保持反应物摩尔分数 $x_A$ 恒定改变总压 $p$」和「通过加大稀释气保持浓度 $n_A$ 恒定改变总压 $p$」两种方法，两种控制区里的沉积通量 $J_r$ 分别会随 $p$ 怎么变？
- 他实际怎么说 / 怎么做：
  1. **用反应器短板反向选择控制区（Slide 57）**：气相流场均匀性差的反应器必须工作在**反应控制区**（$f_0 \to 0,\ n_0 \approx n_z,\ J_r \ll D n_z/\delta_n$）；而表面温度 $T_s$ 均匀性难控制的反应器应工作在**扩散控制区**（$f_0 \to 1,\ n_0 \to 0,\ J_r \approx D n_z/\delta_n$），因为表面反应对温度呈指数依赖（*"the exponential dependence of the reaction rate on T means that better uniformity is obtainable under diffusion control"*）。
  2. **极简无量纲估判尺 $f_0$ 与诚实的不确定性标注（Slides 56–57）**：定义表面耗尽分数 $f_0 = \frac{n_z - n_0}{n_z} = \frac{J_r}{D n_z / \delta_n}$，其中 $J_r = \left(\frac{dh}{dt}\right)\left(\frac{\rho_m N_A}{M}\right)$ 直接由椭圆偏振或干涉测得的沉积速率 $dh/dt$ 算出，$D$ 查物性手册，估算时近似取 $n_z \approx n_\infty$；同时明确指出**边界层厚度 $\delta_n$ 是整套估算中最不确定的量**（*"The most uncertain quantity is $\delta_n$. It depends on the geometry of the reactor."*）。
  3. **Arrhenius 斜率诊断与陷阱识别（Slide 58）**：从 $J_r = \frac{k_a n_z}{1 + k_a/(D/\delta_n)}$ 出发，高温区 $\log J_r$ 对 $1/T_s$ 斜率变平缓并非反应本身活化能 $E_a$ 变小，而是 $k_a \gg D/\delta_n$ 后由扩散控制接管（小斜率仅来自 $D, n_z, \delta_n$ 的弱温度依赖）；若在低温反应控制区内发生斜率转折，则对应切换到了更高 $E_a$ 的新限速反应步。
  4. **严格拆解总压 $p$ 试验的两条边界条件（Slide 59）**：若**保持摩尔分数 $x_A$ 恒定**增大总压 $p$，因 $n_A$ 随 $p$ 增大，反应控制区 $J_r$ 增大，而扩散控制区中 $D \propto 1/p$ 与 $n_A \propto p$ 恰好相消导致 $J_r$ 与 $p$ 无关；若通过增加稀释气**保持浓度 $n_A$ 恒定**，反应控制区 $J_r$ 与 $p$ 无关，而在扩散控制区**降低总压 $p$ 反而会因为 $D$ 增大而提高 $J_r$**（*"increases with decreasing p in the diffusion-controlled regime because of the increase in D"*）。
- 为什么选它：立场明确、逻辑链严密、完美体现他「单个无量纲比值抓主导区 + 标明最弱经验参数 + 分清强度量 $x_A$ 与绝对量 $n_A$」的工程估算 DNA；不了解其讲义逻辑者极易混淆两类反应器的控制区匹配，且常误以为扩散区提高总压或保持浓度不变时降压不会提速。

---

## H4
- 出处：CUHK *AMSC5738* Class-A 一手课程作业与期中真题 `Homework/Homework 3 Deposition.pdf`（Slide 1，Q(1)，20 分，2026 秋）与 `EAXM/AMSC5738_Midterm_Real_Paper/AMSC5738_Midterm_20261109.tex`（Page 6，Q(22)，10 分，2026-11-09）
- 问题：在讲授三维成核毛细理论时，你先布置了一道 20 分作业题：水的表面张力给 CGS 单位（$73\ \mathrm{dynes\ cm^{-1}}$）、温度 $20\,^\circ\mathrm{C}$，要求学生在两个过饱和度（$p/p_v = 2.5$ 和 $1.4$）下分别算出临界成核半径 $r^*$ 与成核能垒 $\Delta G^*$（各 5 分）。现在你要把这道题改写成 105 分钟闭卷期中考试里的一道 10 分大题（且已在考前把作业这一题留在了重点复习清单里）。为了既防止学生靠背作业答案或按计算器混分、又不让考场时间被繁琐单位和重复计算拖垮，你会怎样改造这道题的单位、设问结构与分值权重？
- 他实际怎么说 / 怎么做：
  1. **单位标准化去算术陷阱**：将作业里的 CGS 单位 `73 dynes cm^-1` 直接改为考场友好、减少换算卡壳的 SI 单位 **`0.073 J m^-2`**，同时把温度微调为 **`25 °C`**（防止学生直接默写作业中间算例数值）。
  2. **砍掉重复工况与次要算量**：把作业里两组过饱和度（`2.5` 和 `1.4`）与双目标（$r^*$ 和 $\Delta G^*$）大幅精简为**单一过饱和度 `1.5` 且只求临界半径 $r^*$**，彻底砍去 $\Delta G^*$ 重复代入计算，适配 105 分钟闭卷负荷。
  3. **将 80% 分值压回「从零推导 + 临界前后物理判据」**：重排后的 10 分拆成四步——**(i) 4 分**从温度 $T$、摩尔体积 $V_{\mathrm{mc}}$ 与过饱和度 $p/p_v$ 推导 $r^*$ 公式；**(ii) 2 分**分别说明 $r < r^*$ 与 $r > r^*$ 时晶核的物理归宿；**(iii) 2 分**定性判断过饱和度增大时 $r^*$ 变大还是变小；**(iv) 仅留 2 分**代入 `25 °C`、`0.073 J m^-2`、`1.5` 计算最终数值。
  4. **以「保推导、考物理直觉、压计算占分」兑现筛选**：延续他「平时作业拿分容易、闭卷考试筛选物理理解」的原则——即便考前划出了这题号，考场仍用 `8 分物理推导与定性趋势 + 2 分单次数值代入` 的结构筛掉只会按计算器的学生。
- 为什么选它：这是非常具体的闭卷考题工程改造决策（同一道题在平时作业 vs 闭卷真卷的精准 Diff），能检验 Skill 是否真正学会他「平时重完整推导与数值练习、闭卷砍重复与单位陷阱、把分值倾注在公式重建与物理判据」的命题哲学，且与 Wave 2 案例库聚焦的 `Q(21)` / `Q(23)` / `Q(24)` 完全不重合。
