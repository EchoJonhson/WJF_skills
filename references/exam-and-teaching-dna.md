# 王建方（Prof. Jianfang Wang）· AMSC5738 教学与出题工程体系（Exam & Teaching DNA）

> **档案定位与一手溯源纪律**：本文件系统拆解王建方教授在香港中文大学 `AMSC5738 Surface Science and Thin Film Technology`（2026 年秋季开课，前身 `PHYS5620`）中的课程剪裁逻辑、选择题抽取规律、作业—期中改编工程、期末第 5–6 章重难点，以及口头报告评分与 5 分钟 Q&A 追问打法。所有引据与题型对照均仅采用 Class-A 原生英文教学文档（如 `EN/Notes for the course.pdf`、`EN/oral presentation.pdf`、`EN/AMSC5738 course outline 2026 27(1).pdf`、`EN/Chapter 1..6.pdf`、`Homework/Homework 1..5.pdf`、`EAXM/1.jpg`–`4.jpg`、`EAXM/AMSC5738_Midterm_Real_Paper/AMSC5738_Midterm_20261109.tex`），绝不采信任何第三方解答、中文翻译稿或学生备考稿作为本人言论；第 2 章后半（Slides 15–67，Secs. 2.7–2.12）的题目溯源均以 `references/sources/amsc5738-slides-digest.md` 中核验的英文原版幻灯片条目为准。

---

## 0. 课程设计底座：大纲 vs. 实战调校与五重工程特征

| 维度 | 教务处审批原案（`EN/AMSC5738 course outline 2026 27(1).pdf`, 2026-01-14） | 2026 秋季实际执教方案（`EN/Notes for the course.pdf`, `EN/oral presentation.pdf`） |
|---|---|---|
| **选课人数与排课** | 预设 `Size = 30`，MSc Physics / MSc AMSC（互斥 `PHYS5620`） | 实收 **65 人**（逾两倍）；周一晚 `6:30–9:15 pm`，`LSK LT2`，13 周共 12 堂正课 + 1 次无评分蒸发实验演示（`Science Center North Block Room G24`） |
| **考核权重迁移** | `Test/quiz 55%` + `Presentation 30%` + `Homework 15%` | **考试提至 `60%`**（期中 30% + 期末 30%）、**报告调为 `25%`**（13 组 × 5 人分两晚）、**作业维持 `15%`**（5 次） |
| **课程章节实讲** | 8 章大纲（含第 3 章独立表面科学、第 7/8 章表征与物性） | 正课仅讲 **`Ch 1–6`（356 页讲义）**，主干 ~85–90% 复刻 **Donald L. Smith (1995)**（Ch 2–7）并辅以 Milton Ohring (1992)；第 7–8 章前沿缺口由 16 组顶刊口头报告补齐 |
| **AI 工具策略** | 未单独列明 | 采纳 CUHK **Approach 2**（`Notes Slide 5`）：**日常研读、作业、口头报告允许用 AI**；**两场闭卷考严禁 AI**（`"Please DO NOT rely solely on AI to give you answers."`） |
| **得分梯度明牌** | — | `"Their points are easy to get. The points for the two exams are not easy."`（`Notes Slide 8`） |

**讲义—作业—考试三段式分工**：
1. **讲义刻意「多字如书、五色分块、少做繁琐微积分」**：`Ch 1–6` 平均 **104.8 词/页**（`Notes Slide 7`: `"Many words on slides for better understanding"`），用蓝（主叙事/数值结果）、暗红/紫/青（多段视觉分隔）、亮红/亮粉（警报、分数规则、核心判据与红 `?` 留白）、绿（符号词表/箭头/交作业通知）、黑（独立公式/标题）来替代厚重英文教材。
2. **作业专门补回被课堂略去的数学推导**：例如课堂跳过 $v_{\mathrm{mp}}$ 推导（`Ch 2 Slide 5–6`）、平板泊肃叶推导（`Ch 6 Slide 22`）及 `Ch 4.8` 温控板，全部压进可借助 AI/软件的 `Homework 1–5` 中严格推导；甚至在 `Homework 1 Q(2)` 直接点破 `"because one can easily find the answer on the web"`，要求写全步骤。
3. **闭卷考再从讲义与作业反向提纯**：选择题（60 分）直接从讲义抽取细节与图元，大题（40 分）从作业白名单做跨题串联或结构升维。

---

## (a) 三点选择题（MCQ）抽题规则：讲义加粗/变色对比与示意图分区

在 `EAXM/AMSC5738_Midterm_Real_Paper/AMSC5738_Midterm_20261109.tex`（Q1–Q20 每题 3 分共 60 分；注：原卷第 4 页顶部 `Q(16)` 裁切缺失，其余 19 题完整核验）及课堂示范文档 `examples multichoice questions.docx`（`EAXM/2.jpg`–`3.jpg`）中，选择题命题严格遵循以下 **3 条可复用抽题规则**：

### 规则 A1 · 讲义加粗（Bold）/ 变色对比句直接转题，专考「次选例子」与「因果反转」
- **做法**：从 `Ch 2–4` 的大段文字讲义中，抓取用**粗体或特定颜色高亮**的概念定义、因果解释或反直觉对比句作为题干；干扰项常把顺序颠倒、强弱对调，或者故意把讲义里顺带一提的「次选材料」抽出来做唯一正确选项。
- **实证映射**：
  - `EN/Chapter 3 Evaporation.pdf Slide 23`（暗红 `#990033` 高亮段落）：原文解释金属蒸发舟两侧开缺口的原因——*"The resistance at the notches is higher, causing those areas to be hotter than other parts."* $\rightarrow$ **Midterm Q(6)**（给出舟图，正确项 `(B)` `"increase the resistance at the notches for better heating"`，干扰项 `(A)` 将 `increase` 反转为 `reduce`，并配两项生活化干扰项）。
  - `EN/Chapter 3 Evaporation.pdf Slide 77`（加粗要点）：*"When $\theta_i = \theta_p$, reflected light is linearly polarized and is perpendicular to the incidence plane."* $\rightarrow$ **Midterm Q(8)**（考偏振方向 `Perpendicular` vs `Parallel`）。
  - `EN/Chapter 4 Deposition (1).pdf Slides 3–4`（橙红粗体 `physisorption` vs 深绿粗体 `chemisorption`）：*"Chemisorption involves the formation of new covalent bonds and is much stronger than physisorption, which involves only dipole interactions."* $\rightarrow$ **Midterm Q(10)**（`(C)` 原意直出；`(A)` 将吸附顺序倒置为「先化学吸附再物理吸附」，`(B)` 将键强倒置为「物理吸附强于化学吸附」）。
  - `EN/Chapter 4 Deposition (1).pdf Slide 35`（加粗 `[111]` 对比）：*"Brackets are used to designate directions as distinct from parentheses used for crystal planes."* $\rightarrow$ **Midterm Q(14)**（考特定晶向括号符号 `(C) [ ]`，配 `( )`、`{ }`、`< >`）。
  - `EN/Chapter 4 Deposition (1).pdf Slide 49`（次选材料埋点）：原文主例先讲 Cr 用于 Au 与玻璃之间，随后补一句 *"Another good bonding material is Ti."* $\rightarrow$ **Midterm Q(9)** 选项列 `(A) Mo / (B) Ti / (C) W / (D) Al`，故意藏起 headline 的 Cr，专考次选的 **Ti**！
  - `EN/Chapter 4 Deposition (1).pdf Slides 75–76`（深蓝粗体 `homologous or reduced temperature Ts/Tm`）：**Midterm Q(18)** 考定义（`(C)` `substrate temperature / film melting point`，干扰项互换 `source temperature` 与 `substrate melting point`）；**Midterm Q(19)** 考 `Z1` 最多孔（`separated by voids`）。
  - **嵌入式心算题防纯背诵**：`EN/Chapter 2 Vacuum.pdf Slide 14` 用橙红 `#FF3300` 定义 Langmuir 暴露量并用亮红 `?` 逼学生算 `1 L` 对应吸附量 $\rightarrow$ **Midterm Q(4)** 直接在选择题里出计算：25 °C 下暴露 `2 L` $\mathrm{O_2}$（$S_c=1$）的表面分子面密度（利用 Knudsen 方程与 `1 torr = 133 Pa` 得 $7.2 \times 10^{14}\ \mathrm{molecules\ cm^{-2}}$）。

### 规则 A2 · 讲义示意图分区重编号、目标反转与跨材料拆解
- **做法**：不重画新物理模型，直接复用 Smith/Ohring 讲义原图，但通过**打乱图序、翻转提问目标、双图交叉配对**或**把作业原图换成同构半导体材料**来测试真懂。
- **实证映射**：
  - **课堂样例目标反转**：课堂演示 `examples multichoice questions.docx` Q(4)（`EAXM/2.jpg`）放三张结构区截面图 `(A=Z3, B=Z1, C=Z2)` 问哪张是 **Z2**（答案 `(C)`）；真卷 **Midterm Q(17)** 使用**完全相同的三张图**，把设问反转成哪张代表 **Z1**（答案 `(B)`）。
  - **生长模式去文字标签重编号**：`EN/Chapter 4 Deposition (1).pdf Slide 45` 原图标注 `(a)` FM / `(b)` VW / `(c)` SK；真卷 **Midterm Q(15)** 将其重新编为 `(1), (2), (3)` 问 Volmer-Weber 岛状生长模式。
  - **双情境 2×2 组合图**：把 `Ch 4 Slide 113`（连续膜拉应力 `cracking` vs 压应力 `buckling`）与 `Ch 4 Slide 112`（微细线条 $L \sim h_f$ 上缘自由弛豫）合成为 **Midterm Q(20)** 的 `(i)/(ii)` 配对图，要求同时判准两类应力状态。
  - **作业几何题降维拆分**：把 `Homework 3 Q(3)`（Si 金刚石晶胞几何计算，20 分）替换材料为 `GaAs` 闪锌矿单胞图（`Ch 4 Slide 37`），在 **Midterm Q(11)–(13)** 拆成连续 3 道选择题（As 原子数 4 $\rightarrow$ 晶格常数 $a=0.565\ \text{nm}$ $\rightarrow$ Ga–As 键长 $0.245\ \text{nm}$），一道晶胞题拆出 9 分选择题。

### 规则 A3 · 仪器/流态/气压量程边界表 + 「物理前提矛盾」陷阱选项
- **做法**：
  1. **量程边界与跨章张冠李戴**：核查每类仪器的工作下限、失效气体与测量物理量（均出自第 2 章与第 3 章边界表，详见 `references/sources/amsc5738-slides-digest.md`）：**Q(1)** 由 $\lambda_{\text{mfp}}\sim 100\ \text{cm}$ 与源距 $\sim 10\ \text{cm}$ 判 $Kn>1$ 分子流区（`Ch 2.7 Slide 17`）；**Q(2)** 考捕集泵归类（`Cryopumps`，`Ch 2.9 Slide 31`）；**Q(3)** 考最难抽气体 $\mathrm{H_2}$（涡轮分子泵效率 $\propto \sqrt{M}$ 与低温泵失效，`Ch 2.9 Slides 37–39`）；**Q(5)** 考最低测量下限真空计（`Ion gauge`，`Ch 2.10 Slides 41, 45`）；**Q(7)** 故意把压力计 `Capacitance manometer`（`Ch 2.10 Slide 44`）混入 `Ellipsometry`、`QCM`、`Optical interferometry` 中考「不测膜厚」；课堂 `EAXM/2.jpg` Q(3) 考 QCM 镀膜后谐振频率下降（`Ch 3 Slide 59`）。
  2. **物理前提自相矛盾陷阱（`EAXM/3.jpg` Q(5) 范式）**：题干先给出几何前提 `"Assume that both the platform and substrate are much wider than the gap distance between them"`（一维无限大平行板近似）；干扰项 `(B)` 故意前半句全对（`"When vacuum is very high, the heat transfer ... is dominated by thermal radiation"`），后半句偷偷接上 `"which decreases with increasing gap distance between them"`——一旦套用高真空辐射主导却忘了 1D 平行板角系数恒为 1、热流与间距无关的前提，就会立即中招。

---

## (b) 作业到考题改编工程（Homework-to-Exam Rules）

期中大题（Q21、Q23、Q24，每题 10 分）揭示了王建方从作业（`Homework 1–3`）生成闭卷考大题的三条稳定工程规则（与 `Notes Slide 8` 及考前投影 `EAXM/1.jpg`, `4.jpg` 严丝合缝）：

### 规则 B1 · 考前精准「排雷剪枝」：剔除重积分、软件计算与繁琐代数
在闭卷考前，他通过 `EAXM/1.jpg` 公布 6 个大题知识域，并通过 `EAXM/4.jpg` 在各次作业内直接删去闭卷不可行或纯繁琐小题：
- **从 `Homework 1 Vacuum.pdf` 中剪掉**：`Q(2)` 麦克斯韦 $v_{\mathrm{mp}}$ 微分推导、`Q(3)` 需调用软件求解的麦克斯韦高能尾定积分、`Q(4)` 纯重复性平均自由程/分子间距算术（仅留其 $Kn>1$ 判据入 MCQ Q(1)），保留 `Q(1), Q(5), Q(6)`（Knudsen 方程、膜厚速率换算、杂质通量纯度比）。
- **从 `Homework 2 Evaporation.pdf` 中剪掉**：明确标出 `Q(4)(easy part)`，即只留 `Q(4)(a)` 布儒斯特角与折射率计算（进 MCQ Q(8)），**切除 `Q(4)(b)`** 全反射相移 $\phi_{r,\perp}, \phi_{r,\parallel}$ 计算及 **`Q(5)`** 多层膜复指数 $\exp(-j\phi)$ 无穷几何级数推导；保留 `Q(1), Q(2), Q(3)`。
- **从 `Homework 3 Deposition.pdf` 中剪掉**：**切除 `Q(4)`**（柱顶圆顶表面张力曲率推导 + Stoney 悬臂梁硅片 $0.14^\circ$ 激光偏转计算），保留核心动力学与热辐射建模题（`Q(2), Q(3), Q(5)`；其中 `Q(3)` 晶胞几何随后在真卷转化为 MCQ Q(11)–(13)）。

### 规则 B2 · 跨题公式串联与「符号去数值化」改造
闭卷大题绝不原题照抄数字，而是把白名单里的物理模块**重新接线**或**把具体尺寸抽象成符号比值**：

1. **跨题物理链路串联：`HW2 Q(2)` + `HW2 Q(1)(d)` + `HW1 Q(1)/(5)` $\longrightarrow$ `Midterm Q(21)`（10 分）**：
   - **怎么改**：取 `HW2 Q(2)` 的水物理参数（$\Delta_v H = 44\ \text{kJ mol}^{-1}$、沸点 $100\ ^\circ\text{C}$），舍去原本的「城市 75% 相对湿度」情景，改接进 `HW2 Q(1)(d)` 的理想 Knudsen 小孔逸出率模型（$Q_e = \frac{N_A p_v A}{\sqrt{2\pi MRT}}$，把 $\mathrm{TiF_4}$ 的 $1\ \text{mm}$ 孔径改为 $0.1\ \text{mm}^2$ 开口面积），再串联 `HW1 Q(1)/(5)` 的液态质量密度（$10\ \text{mL}$ 水、$1\ \text{g cm}^{-3}$、$18\ \text{g mol}^{-1}$），在 $50\ ^\circ\text{C}$ 与真空室 $10^{-4}\ \text{Pa}$（忽略回流）下求抽空全部液态水的时间；同时直接砍掉 `HW2 Q(1)(a)` 计算 $p\Delta V$ 功占比的琐碎小题。
   - **必考底层链条**：Clausius–Clapeyron 求 $p_v(T)$ $\rightarrow$ 理想气体状态方程 / Knudsen 分子逸出通量 $Q_e$ $\rightarrow$ 质量/摩尔守恒换算时间 $t = N_{\text{tot}}/Q_e$。
2. **数值符号化与几何比值化：`HW2 Q(3)` $\longrightarrow$ `Midterm Q(24)`（10 分）**：
   - **怎么改**：`HW2 Q(3)` 原题给出具体数字（圆片直径 `30 cm`、源距中心 `15 cm`、倾角 `30°`），求最高与最低点沉积速率相对中心的百分比偏差。王建方看出 `30 cm = 2 × 15 cm`，在 `Midterm Q(24)` 直接把所有厘米数字删掉，替换为抽象距离 $d$ 与衬底直径 $2d$（倾角保留 $30^\circ$），改求对称平面内衬底两端边缘的沉积速率之比！
   - **考察重点**：$\cos\theta$ 源发射瓣 + $1/r_\theta^2$ 距离平方反比 + $\cos\phi$ 倾斜基片法向投影三因子联合几何推演，彻底堵死靠背作业中间小数蒙答案的路径。
3. **前驱体动力学 + Knudsen 通量链路（`HW3 Q(2)` & `Ch 4 Slides 8–12, 18–20`）**：
   - 串联 $J_i = \frac{N_A p}{\sqrt{2\pi MRT}}$ 与前驱态捕获几率 $\delta$、空位分数 $(1-\Theta)$、一级化学反应 $k_r$ 与脱附 $k_d$ 稳态平衡 $J_i\delta(1-\Theta) = (k_r + k_d)n_{s0}\Theta$，并联立表面随机游走扩散长度 $\Lambda = a\sqrt{k_s t} = 2\sqrt{Dt}$（$k_s = \frac{k_BT}{h}e^{-E_s/RT}$ 或频率因子形式）。

### 规则 B3 · 结构加层升维：`HW3 Q(5)` 两板模型 $\longrightarrow$ `Midterm Q(23)` 三板托盘模型（10 分）
- **生成逻辑**：`EN/Chapter 4 Deposition (1).pdf Slide 2` 目录列了 `4.8 Temperature control` 却整节未入讲义（仅在 `Ch 3 Slides 30–33` 铺垫过黑体/灰体辐射时间常数 $\tau$ 与 `Ch 2 Slide 23` 提醒气相导热忽略了辐射）。王建方先在 `Homework 3 Deposition.pdf Q(5)` 训练**加热器—衬底两板一维多次反射辐射**（两表面发射率均为 $\varepsilon < 1$，$T_h = 900\ ^\circ\text{C}$ 求 $\Delta T$ 与 $T_s$）。
- **考场升维**：在 `Midterm Q(23)` 直接套用 Donald L. Smith 教材 Fig. 5.45，在加热器（$h$）与衬底（$s$）之间插入一块浮动**中间托盘（pallet, $p$）**构成**三板双间隙一维多次反射辐射系统**：
  - 边界参数重新设定：加热器右面与托盘两面发射率均为 $\varepsilon < 1$，衬底双面均设理想黑体 $\varepsilon = 1$；$T_h$ 改为 $600\ ^\circ\text{C}$；要求现场推导 $\Delta T = T_h - T_s$（6 分），并对比光亮金属 $\varepsilon = 0.1$ 与重度氧化金属 $\varepsilon = 0.7$ 下的温差（2 + 2 分）。
  - **为什么这样出**：光靠背下两板答案公式的学生会直接算错间隙多次反射阻值；只有真正会列双间隙净辐射热流连续性（或串联辐射热阻 $R_{\text{rad}} = \frac{1}{\varepsilon_1} + \frac{1}{\varepsilon_2} - 1$）推导出稳定托盘温度 $T_p^4$ 并消元求解的学生才能拿全 10 分。

---

## (c) 期末考蓝图：第 5 章（外延 Epitaxy）与第 6 章（CVD）

期末考试（`30%`，12 月 9 日闭卷）按「讲义出 MCQ + `HW4–5` 改编大题」运行，必须严格区分**讲义正文已授内容**与**目录列出但讲义删节、改由 `HW4–5` 补全的内容**。

### 第 5 章 外延（`EN/Chapter 5 Epitaxy.pdf` 35 页 & `Homework/Homework 4 Epitaxy(1).pdf` 5 题）

1. **晶格匹配、失配度 $f$ 与高阶/旋转外延（`Ch 5 Slides 3–8`, `HW4 Q(5)`）**：
   - 外延三基本准则：键长、配位数（键数）、键角；表面/界面能 $\gamma_i$ 最小化原则（`Slide 3`）。
   - 分数失配度定义与经验阈值：
     $$f = \frac{a_e - a_s}{(a_e + a_s)/2} \approx \frac{a_e - a_s}{a_s}, \qquad f < 0.1\ (10\%)$$
   - 四类典型晶体匹配工程（**`HW4 Q(5)(a)–(d)` 全覆盖**）：
     - (a) 直接 1:1 匹配：`GaAs(001)` ($0.565\ \text{nm}$) / `Si(001)` ($0.543\ \text{nm}$)；
     - (b) 2:1 倍周期匹配：bcc `Fe(001)` ($a_0 = 0.286\ \text{nm} \Rightarrow 2a_0 = 0.572\ \text{nm}$) / `GaAs(001)`；
     - (c) $45^\circ$ 面内旋转匹配：fcc `Cu(001)` ($a_0 = 0.362\ \text{nm} \Rightarrow \sqrt{2}a_0 = 0.512\ \text{nm}$) / `Si(001)` ($f \approx -6\%$);
     - (d) 特定晶向重合旋转：`CdTe(111)` ($0.648\ \text{nm}$) / `GaAs(111)` ($0.565\ \text{nm}$) 使 $\mathrm{CdTe}[\bar{2}11] \parallel \mathrm{GaAs}[\bar{1}10]$，将原本 15% 体晶格失配降至 $f = -0.007$（`Slide 6`）；另含多晶型稳相（$\alpha$-Sn 在 InSb/CdTe 上稳定至 $343\ \text{K}$）与倾斜外延消应变（$\cos\alpha = a_e / a_s$，`Slide 7`）。
   - *讲义缺口提示（Critical Thickness）*：`Ch 5 Slide 2` 目录列有 `5.6 Lattice mismatch` 与 `5.7 Surface morphology`，但正课幻灯片止步于 `Slide 35`（`5.3 Disruption`），未在课件里展开 Matthews–Blakeslee 临界厚度 $h_c$ 失配位错公式推导。

2. **生长模式 FM / VW / SK 与外延表面形貌（`Ch 4 Slides 45–46` 跨章联动 & `Ch 5 Slide 2` TOC `5.7`）**：
   - 在表面扩散充分（$\Lambda \gg a$）前提下，三大热力学润湿/生长模式取决于自由表面能与界面能竞争：
     - **Frank–van der Merwe (FM, 层状逐层生长)**：$\gamma_f + \gamma_i < \gamma_s$，需要强界面化学成键以压低 $\gamma_i$；
     - **Volmer–Weber (VW, 三维岛状生长)**：膜—衬底成键弱、不润湿；
     - **Stranski–Krastanov (SK, 先层后岛生长)**：先长 1–2 单层随后因晶格失配应变能累积改变能量平衡而转变为三维岛状生长（衔接外延量子点/超晶格及 `Midterm Q(15)`）。

3. **非平衡生长窗口、MBE 计量比与半导体能带工程（`Ch 5 Slides 9–31`, `Ch 3.4`, `HW4 Q(1),(3)`）**：
   - **远非平衡外延条件（`Slide 10`）**：净沉积通量 $J_r = R_r - J_v$，需降低衬底温度 $T_s$ 使再蒸发 $J_v$ 与体相互扩散（interdiffusion）均可忽略，但又不能过低导致表面扩散冻结——因而存在**原子级陡峭界面的 $T_s$ 工艺窗口**。
   - **III–V MBE 化学计量比自调节（跨联 `Ch 3 Slides 20–22`）**：化合物相边界宽度极窄（$<10^{-4}$），GaAs MBE 在高于同成分蒸发温区工作时必须提供过量 $\mathrm{As_4}$ 束流以防止 Ga 液滴析出，实现自调节化学计量比控制。
   - **四元合金能带工程（`Slides 11–12`, `HW4 Q(3)`）**：基于 Vegard 线性晶格常数定律，在 $\mathrm{Ga}_x\mathrm{In}_{1-x}\mathrm{As}_y\mathrm{P}_{1-y}$ / $\mathrm{InP}$ 体系联立 $E_g(y) = 1.34 - 0.72y + 0.12y^2$（结合 $E(\text{eV}) = 1.24 / \lambda(\mu\text{m})$）与 $a_0(x,y) = 5.869\ \text{\AA}$ 晶格匹配条件，反解光通信波段 $1.32\ \mu\text{m}$ 与 $1.55\ \mu\text{m}$ 所需的 $(x, y)$。
   - **调制掺杂 HEMFET 2DEG 与量子阱激光器（`Slides 13–23`, `HW4 Q(1)`）**：声子散射（随 $T$ 升高而降迁移率）vs. 离化杂质散射；隔离层厚度 $h_s$ 需大于电子波函数倏逝尾长 $\lambda_e = h / \sqrt{2m_e^* E_t}$；$\delta$ 掺杂面密度 $n_D \sim 4\times 10^{12}\ \text{cm}^{-2}$；量子阱束缚态能量 $E_q = \frac{h^2 j^2}{8 m_e^* L_q^2}$（`HW4 Q(1)` GaAs $m_e^*=0.067 m_e$）及激光器光学限域 $L_\phi \gg L_q$ 与低阈值电流透明条件；以及现代 2D TMDC 应变超晶格、魔角 Moiré 超晶格、纳米线与胶体纳米晶超晶体（`Slides 24–31`）。

4. **MBE 原位生长监测（RHEED 电子衍射与 AES 俄歇衰减）及界面破坏（`Ch 5 Slides 1, 9, 32–35`, `HW4 Q(2),(4)`）**：
   - **RHEED 电子衍射定量计算（`Ch 5 Slide 1, 9` + `HW4 Q(4)`）**：虽然讲义 `5.4 Growth monitoring` 章节页被省略，但 `Slide 9` 明确把 `"ability to monitor the growth by surface diffraction"` 列为外延四大优势之一，且 **`HW4 Q(4)` 给出完整 RHEED 计算题**：电子束沿简立方（$a = 3.359\ \text{\AA}$）`[111]` 方向入射、经 `(110)` 晶面一级衍射——先由晶向矢量与晶面法向夹角求入射掠射角 $\theta$（$\sin\theta = \frac{\mathbf{u}\cdot\mathbf{n}}{|\mathbf{u}||\mathbf{n}|}$），再由布拉格定律 $2d_{110}\sin\theta = \lambda_e$ 与非相对论德布罗意公式 $\lambda_e = \frac{h}{\sqrt{2 m_e e V}}$ 反求电子加速电压 $V$。
   - **俄歇电子逃逸深度测厚/洁净度（`HW4 Q(2)`）**：对 $I = K\int_0^\infty C(z)e^{-z/d_e}\,dz$ 在覆盖层厚 $d$ 时推导 $I_A = I_A(0)\exp(-d/d_e)$。
   - **三大界面破坏机制与规避（`5.3 Disruption, Slides 32–35`）**：（i）晶格无序——机械抛光亚表面损伤必须用化学刻蚀去除；（ii）亚单层污染——$\mathrm{Ar}^+$ 离子溅射因原子撞入损伤仅作最后手段，优先用热脱附、$\mathrm{H_2}$ 等离子体还原氧化层或 HF 氢钝化 Si 悬挂键；（iii）界面化合物反应——单质衬底比化合物更易互反应（Fe 可长在 GaAs 上，GaAs 无法直接长在 Fe 上因生成 GaFe/FeAs），可用 As 钝化 Si 或 MgO 外延阻挡层（YBCO/GaAs）阻断。

---

### 第 6 章 化学气相沉积（`EN/Chapter 6 CVD.pdf` 第 1–55 页与第 62–63 页 & `Homework/Homework 5 CVD.pdf` 5 题）

> **范围界定**：本章严格依据 `EN/Chapter 6 CVD.pdf` 第 1–55 页及第 62–63 页热梯度输运讲义，涵盖 CVD 气路安全与流量标定、圆柱管与平行板泊肃叶层流、化学平衡、气体驻留时间与单分子分解动力学、阿伦尼乌斯活化能陷阱及 Langmuir 表面吸附—反应—脱附模型。

1. **气路安全、MFC 校准、`sccm`/`sccs` 单位换算与除杂（`Ch 6 Slides 1–16, 19`, `Ch 2 Slide 12`, `HW5 Q(1),(4)`）**：
   - **CVD 共形优势（`Slides 1–2`）**：工作在流体区（$Kn \ll 1$）、室温腔壁不凝结、基片处低粘附系数 $S_c \ll 1$，使高深宽比沟槽与批量奇形工件获得优良共形覆盖（conformal coating），并可通过产物刻蚀逆反应提升选择性。
   - **流量计与单位换算（`Slides 13–15, 19`, `Ch 2 Slide 12`）**：热式质量流量控制器（MFC）满足 $T_2 - T_1 = B c_p Q$，以 $\mathrm{N_2}$ 为基准换算 $Q_A = K_f Q_{\mathrm{N_2}} = \frac{c_p(\mathrm{N_2})}{c_p(A)} Q_{\mathrm{N_2}}$；因需 `~1000 Pa` 压降且不可受热分解，低蒸气压液态源改用低温恒温鼓泡器（bubbler）配合低流速载气；每个 MFC 须独立配上游稳压器防回流突涌（`Slide 15`）。
   - **`sccm` $\leftrightarrow$ `sccs` $\leftrightarrow$ 体积流率 $W$ 换算公式**：标准状态 `stp`（$0\ ^\circ\text{C}, 1\ \text{atm}$）下 `1 sccm = 1/60 sccs = 4.48 × 10^{17} molecules s^{-1}`，$V_m = 22,400\ \text{cm}^3\ \text{mol}^{-1}$；实际反应压强 $p$ 与温度 $\bar{T}$ 下的体积流率 $W\ (\text{cm}^3\ \text{s}^{-1})$ 由理想气体定律换算为：
     $$W = Q\ \frac{p^\circ}{p}\ \frac{\bar{T}}{273\ \text{K}}$$
   - **三类净化器（`Slide 16`）**：热钯（Pd）箔透氢除杂、钛（Ti）吸气剂纯化氩气、室温液态 $\mathrm{Ga\text{-}In\text{-}Al}$ 合金鼓泡除 $\mathrm{O_2/H_2O}$。

2. **圆柱圆管与平行板泊肃叶层流推导（`Ch 6 Slides 17–29`, `HW5 Q(1)–(2)`）**：
   - **三种反应器与流态陷阱（`Slides 18, 22, 28–29`）**：轴对称驻点流（均匀性最好）、水平管式（产能大但下游耗尽）、批式晶圆堆叠（中间无对流，须靠间隙扩散）。典型平均流速低至 $\bar{u} \sim 4\ \text{cm s}^{-1}$ 以留足扩散时间；扩径过快会引发壁面分离回流涡旋（延长切换吹扫时间）；热浮力引起 Rayleigh 自由对流（冷壁面时中心上升、壁面下降；绝热壁面时流向反转），须用示踪烟雾（tracer smoke）实验检验。
   - **圆柱导管层流（`Slides 19–21`, `HW5 Q(1)`）**：由力平衡 $2\pi r \tau = \pi r^2 \Delta p$ 与 $\tau = -\eta\,du/dr$ 积分（$u(r_0)=0$）得抛物线速度分布与截面平均流速：
     $$u(r) = \frac{\Delta p}{4\eta}(r_0^2 - r^2), \qquad \bar{u} = \frac{\Delta p}{8\eta}r_0^2, \qquad W = \pi r_0^2 \bar{u}$$
     - **`HW5 Q(1)` 考法**：给定半径 $r_0 = 4\ \text{cm}$、$\bar{u} = 4\ \text{cm s}^{-1}$，先求体积流率 $W$，再分别在 $1\ \text{atm}, 25\ ^\circ\text{C}$ 与 $1000\ \text{Pa}, 25\ ^\circ\text{C}$ 下按理想气体求质量流率 $Q$（揭示同 $\bar{u}$ 下 $Q \propto p$ 的线性缩放关系）。另注意氢气中压降仅 $\Delta p \approx 5.6\times 10^{-5}\ \text{Pa cm}^{-1}$，故后续热力学分析可安全近似总压恒定。
   - **平行板泊肃叶层流完整推导（`Slide 22` 只给结果，`HW5 Q(2)` 考推导）**：设平板位于 $y = \pm y_0/2$，力平衡 $\tau = -y\,\Delta p = -\eta\,du/dy$ 积分并代入 $u(\pm y_0/2)=0$ 得：
     $$u(y) = \frac{\Delta p}{2\eta}\left(\frac{y_0^2}{4} - y^2\right), \qquad \bar{u} = \frac{1}{y_0}\int_{-y_0/2}^{y_0/2} u(y)\,dy = \left(\frac{\Delta p}{3\eta}\right)\left(\frac{y_0}{2}\right)^2$$

3. **化学平衡、驻留时间与阿伦尼乌斯活化能（`Ch 6 Slides 30–45`, `HW5 Q(3)–(4)`）**：
   - **热力学平衡上限（`Slides 31–37`, `HW5 Q(3)`）**：由 $\mu_i = \mu_i^\circ(T) + RT\ln(p_i/p^\circ)$ 最小化总吉布斯自由能得 $-\Delta_r G^\circ = RT\ln K$（如 $\mathrm{WF_6}$ 选择性在 Si 上沉积 W 而不在 $\mathrm{SiO_2}$ 上沉积；过量 $\mathrm{H_2}$ 抑制 GaAs MOCVD 碳污染）。**`HW5 Q(3)`** 考察 $1400\ \text{K}$ 下 APCVD 反应 $\mathrm{BCl_3}(1000\ \text{Pa}) + \mathrm{H_2}(1\ \text{atm}) \leftrightarrow \mathrm{HBCl_2} + \mathrm{HCl}$，由各组分 $\Delta_f G^\circ$ 求 $K$ 并解平衡转化率 $\xi$。
   - **气相动力学、Arrhenius 陷阱与 Lindemann 压力极限（`Slides 38–44`）**：
     - 反应级数不等于化学计量系数（例如 $\mathrm{WF_6 + 3H_2}$ 实测对 $\mathrm{H_2}$ 为 1/2 级、对 $\mathrm{WF_6}$ 为 0 级）；
     - Arrhenius 关系 $k_+ = B_+ e^{-E_a^+/RT}$ 与 $\Delta_r H^\circ = E_a^+ - E_a^-$（`Slide 40`）；
     - **Arrhenius 经验斜率物理陷阱（`Slide 41`）**：实验测得 $\log_{10} R_+$ 对 $1/T$ 斜率极小、算出一个物理上无意义的极小表观 $E_a$ 时，往往**不是**化学反应能垒低，而是沉积速率被气体扩散或其它非热活化过程限速！
     - 单分子反应（Lindemann 机理）：低压下分子碰撞间隔 $t_c > t_e$ 导致 $R_I \propto p n_A$；高压极限下 $t_c < t_e$ 使 $k_I$ 与压强无关（`Slide 44`）。
   - **反应器驻留时间与单分子利用率（`Slides 44–45`, `HW5 Q(4)`）**：
     $$t_r = \frac{V_r}{W} = \frac{V_r}{Q}\frac{p}{p^\circ}\frac{273}{\bar{T}}, \qquad \xi = \frac{\Delta n_A}{n_A} = \frac{k_I V_h}{Q}\frac{p}{p^\circ}\frac{273}{\bar{T}}$$
     - **`HW5 Q(4)` 实战**：$100\ \text{Pa}, 900\ \text{K}$、$2\ \text{L}$ 等温反应器、纯反应物 $100\ \text{sccm}$（须先换算为 $100/60\ \text{sccs}$）、$k_I = 0.25\ \text{s}^{-1}$，直接套用上式求反应物利用率 $\xi$。

4. **Langmuir 前驱体吸附、反应/脱附竞争与边界层输运（`Ch 6 Slides 46–55, 63`, `HW5 Q(5)`, 跨联 `Ch 4 Slides 8–12`）**：
   - **表面动力学四量与 Langmuir 吸附等温线（`Slides 46–47`, `HW5 Q(5)`）**：区分捕获几率 $\delta$、化学吸附几率 $\zeta$、粘附系数 $S_c$ 与反应器利用率 $\eta$。仅考虑占据态排斥与一级脱附时，稳态表面平衡为：
     $$J_i \delta (1 - \Theta) = k_d n_{s0} \Theta \quad \xrightarrow{J_i\delta = k_a p_A} \quad \Theta = \frac{p_A}{(k_d n_{s0}/k_a) + p_A}$$
     - **`HW5 Q(5)` 考法**：已知 $p_A = 0$ 时表面驻留时间常数 $\tau_d = 1\ \text{ms}$ $\Rightarrow k_d = 1/\tau_d = 10^3\ \text{s}^{-1}$；若要维持稳态覆盖率 $\Theta = 0.90$（$n_{s0}=10^{15}\ \text{cm}^{-2}, \delta=1, M=40\ \text{g mol}^{-1}, T=1000\ \text{K}$），由 $J_i = 9 k_d n_{s0}$ 并代入 Knudsen 方程反解所需分压 $p_A$。若同时存在一级表面化学反应 $k_r$（`Ch 4 Slides 9–11`, `HW3 Q(2)`），则分母扩展为 $(k_r + k_d)$，得出反应活化与高温再蒸发之间的有限 $T_s$ 工艺窗口。
   - **表面覆盖度五种效应（`Slides 48–53`）**：速率对 $p_A$ 的饱和依赖、竞争吸附毒化（如 n 型掺杂 $\mathrm{PH_3/AsH_3}$ 占据表面位点大幅压低 $\mathrm{SiH_4}$ 沉积速率）、深沟槽内壁损耗与槽口颈缩导致的共形性恶化、沟谷损耗加剧粗糙化（表面扩散起平滑拮抗作用）、以及高活化能表面反应控速下极陡的指数 $T_s$ 灵敏度（可用于石英卤素灯快速开关或聚焦激光选区 CVD）。
   - **浓度边界层、Stefan 流与温梯度热泳（`Slides 54–55, 63`）**：表面处对流速度为零，反应物须跨过 $\delta_n$（浓度跌 1% 界面）扩散；当反应摩尔数变化（如 $\mathrm{SiH_4 \to Si + 2H_2}$）时产生净离壁气体通量即 **Stefan 流**（$J_B + J_A \neq 0$）；强温度梯度下出现 **Soret 热扩散**（重质分子被推离高温区，改变到达表面的组分比）以及 **热泳（thermophoresis）**——将气相均相成核产生的悬浮颗粒推离高温衬底并随气流排走，防止落入薄膜形成颗粒污染。

---

## (d) 口头报告 60%/40% 评分规则、16 篇选题策展逻辑与 5 分钟 Q&A 追问打法

### 1. 硬性赛制与 60% / 40% 评分尺（`EN/oral presentation.pdf` Slides 1–7）
- **成绩权重与规模**：占总评 **25%**（`"No presentation, no score (25%)."`，`Slide 3` 暗红警示）；65 人分为 **13 组 × 5 人**，分两晚汇报（`25 min presentation + 5 min questions`），**每位组员都必须上台分担讲演**。
- **评分拆解（`Slides 1–2`）**：
  - **60% 科学理解（content + 5-min Q&A）**：是否真正吃透论文背后的薄膜物理/材料化学机理与实验控制，能否在 5 分钟问答中扛住追问。
  - **40% 表达与幻灯片设计（slides & oral delivery）**：能否用清晰、生动、不堆字的页面设计加上流畅口头讲解把核心问题讲明白。
- **幻灯片结构与反文字墙铁律（`Slides 3–6`）**：
  - 推荐五段框架：`Introduction/background/motivation` $\rightarrow$ `Methods` + `Results and discussion`（明文标注可合并 `Can be combined together`）$\rightarrow$ `Critical comment`（标为 `Optional`，实为拉分项）$\rightarrow$ `Conclusion`。
  - 四不准与四必须：`Don't put too many words on the slide` / `Don't try to cover too many points` / `Be coherent` / `Put what you understand on the slide` / 每张图片与曲线必须讲清 / 必须标注参考文献 / 须提前一周报备选题、提前拷入教室电脑，禁止在别组汇报中途迟到推门进场。

### 2. 16 篇顶刊选题的深层策展逻辑（`EN/oral presentation.pdf` Slides 12–27）
16 个选题（共 18 篇论文，2012–2025 年，**100% 为 *Science*、*Nature* 及直属大子刊**），实质是用前沿论文补全被砍掉的课程第 7–8 章，并直接映射王建方自身的科研版图：
1. **二维材料 CVD、外延与异质结占据绝对主力（10/16 题）**：可复用金箔常压 CVD 单层 $\mathrm{WS_2}$（T1）、无氧 CVD 可重复石墨烯（T2，*Nature 2024*）、$\mathrm{MoS_2}$ 晶界（T3）、Ni(111) 单晶 $h$-BN 外延（T5）、石墨烯远程外延（T6）、籽晶 2D 2H-$\mathrm{MoTe_2}$ 外延（T9）、晶圆级 TMDC「Hypotaxy」（T12，*Nature 2025*）、2D 应变超晶格（T14，含其哈佛同门段镶锋 *Science 2017* 与 Jiwoong Park *Science 2018*）、蓝宝石上双层 $\mathrm{MoS_2}$ 外延（T15）、插层 TMDC LED（T16，*Nat. Electron. 2025*）——全部紧密衔接第 4–6 章成核、表面扩散、杂质抑制、外延与 CVD。
2. **光子学、等离激元与相变显示（3/16 题）**：Capasso 介电超构透镜（T4）、相变薄膜光学框架（T11）、以及**外延单晶银膜等离激元纳米激光器（T13，果尚志/施至刚 *Science 2012*）**——直接呼应第 3 章薄膜光学干涉与王建方课题组本身的 NPoM 等离激元纳腔主线。
3. **现代外延、金刚石与 ALD 补缺（3/16 题）**：半导体/超导 GaN/NbN 异质结（T7）、港大褚智勤超平超柔金刚石薄膜（T8，*Nature 2024*——直接回扣他在 `Ch 1 Slides 20–29` 铺垫的金刚石高迁移率伏笔）、InAs 上 $\mathrm{HfO_2}$ 原子层沉积自清洁机理（T10，*Nat. Commun. 2018*——补足 `Ch 6` 讲义略去 ALD 化学的空白）。

### 3. 必读 SI 核查与 5 分钟 Q&A 追问打法（Playbook）
基于 `EN/oral presentation.pdf` 明文要求（`[一手规则]`）及王建方的物理化学审稿思维模式（`[结合课堂与科研 DNA 推断]`），5 分钟 Q&A 重点盯防四个发问维度：

1. **Supporting Information 实操核查（`Slide 3` 绿字硬要求：`[一手规则]`）**
   - 原文命令：`"Please read the supplementary material/supporting information of your chosen paper(s)."`
   - 怎么查：正文字数有限，往往跳过前驱体流量/分压比、退火升温曲线、衬底预处理（酸洗/氧等离子体/抛光刻蚀）、对比阴性实验与批间统计误差——这些全在 SI 里。Q&A 专挑正文一笔带过的工艺条件或表征对照图发问，一问便知是否真正读过 SI。
2. **课堂基础理论反向锚定（`Slide 3` 亮红下划线加分项：`[一手规则]`）**
   - 原文要求：`"Making connections between the course contents and your presentations will be favorably considered."`
   - 典型追问切口：
     - 做 **CVD 题（T1/T2）**：为什么「无氧 CVD」或「金箔基底」能大幅提升质量？请用 `Ch 2.6` 杂质分压通量比、`Ch 4.1–4.2` 化学吸附能垒与表面扩散 $\Lambda$ 或 `Ch 6` 表面反应限速窗解释。
     - 做 **外延/2D 异质结题（T5/T6/T9/T12/T14/T15）**：它的晶格失配 $f$ 多大？如何在没有强共价键（远程外延/范德华界面）下还能通过调节 $\gamma_i$ 或成核位点实现单晶取向统一（`Ch 4.3` & `Ch 5.1, 5.3`）？
     - 做 **外延 Ag 纳米激光器（T13）或金刚石膜（T8）或 ALD（T10）**：为什么单晶外延银膜比多晶蒸镀银膜损耗低（`Ch 4.4` 晶界/Z1–Z2 孔洞散射 vs `Ch 5.2` 消除晶界）？ALD 自清洁如何对应前驱体捕获与表面氧化层还原脱附（`Ch 4.7` & `Ch 5.3`）？
3. **「Put What You Understand」图元穿透力测试（`Slide 4`：`[一手规则]` + `[推断]`）**
   - 凡是直接从论文截图粘贴到 PPT 上的 SEM/TEM/XRD/光谱图，只要上面有未知字母符号、未解释的坐标轴单位、或一闪而过的机制箭头，都可能被当场指着图追问：「这张图横纵轴具体是什么物理量？为什么这里出现肩峰/劈裂/拐点？」——自己没搞懂的图千万别放上页面。
4. **批判性边界追问（`Slide 5` Optional Critical Comment + `Ch 4 Slide 12` 模型局限意识：`[推断]`）**
   - 主动预留 1 页 `Critical comment` 点出该顶刊工作的真实工程短板（例如：转移过程引入褶皱/界面污染、高成本单晶衬底可放大性、超低生长速率、缺乏量化重现性统计或热力学 vs 动力学判据争议），往往能在 60% 科学理解评分档里直接区分出「复读论文结论」与「具备科研判别力」的学生。
