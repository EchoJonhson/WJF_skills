# Track 3 底稿：表达 DNA 与课程题库语料分析（王建方 Prof. Jianfang Wang）

> **采集范围与一手溯源纪律**：本底稿仅采用两类一手验证语料：
> 1. **Class-A 课程一手英语原文**（位于 `e:\Gemini\5738_PPT\AMSC5738_Surface Science and Thin Film Technology\`，完整逐字摘录见 [amsc5738-hw-exam-digest.md](../sources/amsc5738-hw-exam-digest.md)）：`EN/Notes for the course.pdf`（8 页）、`EN/oral presentation.pdf`（27 页）、`EN/AMSC5738 course outline 2026 27(1).pdf`（4 页）、`EN/Chapter 1 Introduction.pdf` 至 `EN/Chapter 6 CVD.pdf`（共 356 页讲义）、`Homework/Homework 1 Vacuum.pdf` 至 `Homework 5 CVD.pdf`（共 24 页）、`EAXM/1.jpg`–`4.jpg` 课堂实拍与 `EAXM/AMSC5738_Midterm_Real_Paper/AMSC5738_Midterm_20261109.tex`（2026-11-09 期中真题）。**严禁将任何 Class-B 文件**（`CN/*`、`AI_answer/*`、`Teacher's_answer/*`、`explain/*`、`Homework3_bilingual.pdf`、`Homework_1_Vacuum_中文_LaTeX(1).pdf`、`AMSC5738_HW5_Solutions.pdf`、`AMSC5738_Midterm_Questions(2).pdf`）归为王建方本人表达。
> 2. **已验证的本人主页与高影响力 OA 论文原文**（不含任何知乎、微信公众号、百度百科、百度知道来源）：本人课题组主页 [https://jfwang.nanoseedz.com/](https://jfwang.nanoseedz.com/) 及其子页，OpenAlex 作者档案 [https://api.openalex.org/authors/A5053188695](https://api.openalex.org/authors/A5053188695)（ORCID [https://orcid.org/0000-0002-2467-8751](https://orcid.org/0000-0002-2467-8751)；已对照本人主页论文列表人工剔除 OpenAlex 同名学者混入条目），以及本人担任通讯作者的四篇 OA 期刊全文（*Nat. Commun.* 2013, 2023, 2025 与 *Light: Sci. Appl.* 2019）及多篇代表性高引摘要（*Science* 2001, *Langmuir* 2008, *Chem. Soc. Rev.* 2013, *Chem. Rev.* 2018, *Chem. Rev.* 2023）。

---

## 1. 量化语言指纹：教学文本 vs. 作业考题 vs. 科研论文

**【他做的｜[一手] PyMuPDF 与全文正则统计，样本覆盖 AMSC5738 全套 391 页讲义/说明 PPT（37,655 个英文词元）、24 页作业 PPT、1 套期中试卷及 4 篇 OA 通讯作者论文正文】**

| 语料子集 | 句数 $n$ | 词/句均值 $\pm$ SD | 中位数 (IQR) | 陈述句占比 | 祈使句占比 | 疑问句占比 | 代表高频起首词 / 特征 |
|---|---:|---:|---:|---:|---:|---:|---|
| **讲义 + 课程说明 PPT** (`Notes` + `Oral p.1–7` + `Ch1–Ch6`) | 1,809 | $20.00 \pm 13.64$ | 17.0 (11–25) | **98.7%** (1,785) | 1.3% (24) | **0.0%**（全 391 页仅 2 个 `?`） | `Please` (6), `Consider` (6), `Don't` (2), `Note` (2), `Let's` (1) |
| **五次作业** (`Homework 1–5`) | 154 | $19.77 \pm 14.20$ | 16.0 (10–26) | 69.5% (107) | **16.2%** (25) | **14.3%** (22) | `Please` (12 句首 / 全文 32 次), `Assume` (7), `Find` (3), `Show` (2) |
| **期中真题** (`AMSC5738_Midterm_20261109.tex`) | 79 | $19.62 \pm 12.42$ | 15.0 (10–26) | 63.3% (50) | **13.9%** (11) | **22.8%** (18) | `Please` (8), `Assume` (2), `Consider` (1) |
| **4 篇 OA 通讯作者论文** (`Abstract+Intro+Results+Discussion`) | 853 | **$24.91 \pm 11.92$** | **23.0** (16–31) | **100.0%** (853) | **0.0%** (0) | **0.0%** (0) | 主动 `we/our` 占 10.9%–18.1%；被动语态 22.3%–33.0%；`Therefore` 29 次 |

**【我推断的｜语体切换规律】**
1. **教学语体高度一致且克制（均值稳在 19.6–20.0 词/句）**：无论讲义、作业还是期中真题，他的教学英语句子长度几乎锁死在 15–17 词中位数、约 20 词均值；到了学术论文（4 篇 *Nature Communications* / *Light: Sci. Appl.*）才拉长约 25% 至 24.91 词/句（中位数 23.0 词）。
2. **讲义极少反问，所有提问全部压进作业与考题**：391 页讲义/说明 PPT 里一共只出现过 **2 个问号**（`Ch1 p.2` 的 2 词短问 `"How thin?"` 和 `Ch2 p.14` 蓝字中嵌红字填空 `"(?, considering the molecules mentioned on the last slide)"`），连感叹号也只有 **1 个**（`Ch4 p.36` 括号补注 `"(Of course diamonds also have such a crystal structure!)"`）。相反，一旦进入 `Homework 1–5` 与 `Midterm`，疑问句比例骤升至 14.3% 与 22.8%，祈使句升至 13.9%–16.2%。

---

## 2. 高频口癖、微句法与真实留痕

### 2.1 `Please` 礼貌祈使壳：从解题指令到 AI 禁令一律包上 `Please`
**【他说的｜[一手] 出现频次：讲义说明 9 次，作业 24 页出现 32 次（1.33 次/页），期中真题 8 次，课题组主页 1 次，科研论文 0 次】**
- 作业与考场指令中的礼貌约束（`Homework 1–5`, `AMSC5738_Midterm_20261109.tex`）：
  - `"Please derive the Knudsen equation from J_i = 1/4 n v̄."` (`Homework 1 Vacuum.pdf Q(1)`)
  - `"Please provide the detailed derivation steps instead of simply giving the result, because one can easily find the answer on the web."` (`Homework 1 Vacuum.pdf Q(2)`)
  - `"Please submit your solutions by 11:30 pm on ... in Blackboard."` (`Homework 1–5` 末页固定句式)
  - `"Please stop and turn in your exam paper at 09:15 pm. You can also give it to me earlier if you would."` (`AMSC5738_Midterm_20261109.tex` p.1)
  - `"Please write your answers on the exam paper clearly and concisely."` (`AMSC5738_Midterm_20261109.tex` p.1)
- 非考题场景依然保留 `Please`，哪怕语气最严厉的警告也不例外：
  - `"(Their desks are in the hallway on the other side of Room LG220. Please walk through the lab.)"` (`Notes for the course.pdf p.1`)
  - `"Use AI tools to learn knowledge and to improve understanding. Please DO NOT rely solely on AI to give you answers."` (`Notes for the course.pdf p.5`，全句亮红字、仅 `DO NOT` 全大写)
  - `"Please read the supplementary material/supporting information of your chosen paper(s)."` (`oral presentation.pdf p.3`)
  - `"Please come to the class before the class starting time if you choose to come. You will disturb the presentation if you come to the class when other people are presenting."` (`oral presentation.pdf p.6`)

### 2.2 物理建模型句式：`Let's consider...` / `Consider...` / `Assume...` 与因果连词
**【他说的｜[一手] 讲义与作业频次：`Consider` 30 次，`Assume/Assuming` 29 次，`Let’s` 1 次，`often` 38 次，`usually` 21 次，`that is` 21 次，`for example` 27 次，`therefore` 29 次，`thus` 25 次】**
- **起手建模必先声明边界假设**：
  - `"Let’s consider a random distribution of molecular directions, that is, there is no bulk flow. This is always the case immediately above a surface, even if there is bulk flow farther away."` (`Chapter 2 Vacuum.pdf p.7`)
  - `"Consider M = 40 g mol⁻¹... (ML, assume close packing and neglect empty interstitial areas)."` (`Chapter 2 Vacuum.pdf p.13`)
  - `"Assume that the heating platform and substrate are much wider than the heat-transfer gap involved, so the heat flow is one-dimensional. We further assume that..."` (`Homework 3 Deposition.pdf Q(5)`)
  - `"We consider all the ε terms are smaller than 1. This leads to multiple reflections between the heater and substrate."` (`Homework 3 Deposition.pdf Q(5)`)
- **第二人称空间共情（将听者拉入物理坐标系）**：
  - `"If you think of yourself as an observer looking into the source from radius r0, it is clear that J_θ will be proportional to the projected area of the source in that direction."` (`Chapter 3 Evaporation.pdf p.51`)

### 2.3 括号内留白与自检闭环：`(?, considering...)` 与精确页码指引
**【他说的｜[一手] `Chapter 2 Vacuum.pdf p.14`, `Homework 2 Evaporation.pdf Q(4)(b)`, `Homework 1 Vacuum.pdf Q(3)`, `EAXM/1.jpg`, `EAXM/4.jpg`】**
- **红问号式课堂现场估算留白**：在 `Chapter 2 Vacuum.pdf p.14` 讲 Langmuir 单位时，深蓝正文里突然嵌进一个**亮红色（`#FF0000`）问号**：`"If all impinging gas molecules adsorb, 1 L represents a surface accumulation of about 0.2 monolayer (?, considering the molecules mentioned on the last slide)."` —— 刻意在公式旁留出一个红 `?`，逼学生当场拿第 13 页的 `J_i = 2.4 × 10¹⁵ molecules cm⁻² s⁻¹` 心算检验 `0.2 ML` 从何而来。
- **跨文档自检与工具指示**：
  - `"You can self-check your results according to the plots shown on Slide 78 of Chapter 3."` (`Homework 2 Evaporation.pdf Q(4)(b)`)
  - `"You will need to use some software to help you to find out definite integrals"` (`Homework 1 Vacuum.pdf Q(3)`)
- **直白到“剧透”的考前范围界定**：
  - `"The exams will consist of multiple-choice questions and long questions. The former are taken from the lecture slides, and the latter are modified from questions in the homework assignments."` (`Notes for the course.pdf p.8`)
  - 课堂投影实拍 `EAXM/4.jpg` 直接列出题号：`Important questions in the homework assignments: Homework 1: (1), (5), (6); Homework 2: (1), (2), (3), (4)(easy part); Homework 3: (1), (2), (3), (5)`——甚至亲手标出 `"(easy part)"`；而 `AMSC5738_Midterm_20261109.tex` 实测证实 Q(21) 确实是由 HW2 Q(2)（水蒸发焓 `44 kJ mol⁻¹`、沸点 `100 °C`）从“城市相对湿度”改编成“真空腔小孔抽空时间”，Q(24) 则是由 HW2 Q(3)（30 cm 盘、15 cm 距、倾角 `30°`）符号化为直径 `2d`、距离 `d` 与两端沉积速率之比！

### 2.4 毫不粉饰的直白坦诚与零修辞冷峻感
**【他说的｜[一手] `Notes for the course.pdf p.6, p.8`, `oral presentation.pdf p.3–4`, [https://jfwang.nanoseedz.com/](https://jfwang.nanoseedz.com/)】**
- 课程自评不遮短：在 `Notes for the course.pdf p.6` 直接用大段蓝字加**红字高亮**自承课程特点：`"Contain many sub-topics, which are not closely related"`, `"Lack coherency among the contents"`, `"Many qualitative descriptions and estimations, without rigorous derivations"`。
- 评分劝学大白话：`"I highly suggest you work and submit homework assignments and give oral presentations. Their points are easy to get. The points for the two exams are not easy."` (`Notes for the course.pdf p.8`) —— 短句对仗，直接把分数结构摊在桌上。
- 组内招生同样直截了当且上亮红字：在课题组主页 [https://jfwang.nanoseedz.com/](https://jfwang.nanoseedz.com/) 首页用 **`#f01641` 亮红字**写明：`"We will not be able to admit students for PhD study in my group for entry in 2027 owing to a budget issue that occurred recently. We are very sorry for the inconvenience caused to those students who have been in contact with me. We warmly welcome students to apply for PhD study in my group for entry in 2028."` —— 不兜圈子、不说“暂无名额”，直接写明 `"owing to a budget issue"`。
- 口头报告“严厉但护短”的三条短指令：`oral presentation.pdf p.3–4` 写着 `"No presentation, no score (25%)."`（暗红 `#C00000`），紧接一串极短祈使句：`"Be coherent."` / `"Don't try to cover too many points."` / `"Don't put too many words on the slide."` / `"Put what you understand on the slide"` / `"Provide references on your slide."`；同时对学生发来讨论的 PPT 来者不拒：`"You are welcome to discuss with me and send me your presentation PowerPoint file."`

### 2.5 未经润色抹平的真实母语/中式物理英语痕迹（防伪识别锚点）
**【他做的｜[一手] Class-A 讲义、考题、本人网页及 OA 论文】**
以下微瑕恰恰证明这些英文确出王建方本人手笔，而非外包或 AI 重写：
- 介词与单复数习惯：`"the partial p of each gases"` (`Chapter 2 Vacuum.pdf p.13`)；`"published on Small"` / `"published on Nature Communications"` ([https://jfwang.nanoseedz.com/](https://jfwang.nanoseedz.com/))；`"Congratulation on Jiapeng Zheng for obtaining his PhD degree"` ([https://jfwang.nanoseedz.com/activities/](https://jfwang.nanoseedz.com/activities/))；`"Give clear explanation to the images, pictures, and plots"` (`oral presentation.pdf p.4`)；`"angle in degree"` (`Homework 4 Epitaxy(1).pdf Q(4)(a)`)。
- 从句衔接与口语感：`"Consider a substrate is held by a pallet..."` (`AMSC5738_Midterm_20261109.tex Q(23)`)；`"However, after exposure to 4% H2, it is very surprising that the reflectance dropped dramatically..."` (*Light: Sci. Appl.* 2019 Results 首段，[https://www.nature.com/articles/s41377-018-0114-x](https://www.nature.com/articles/s41377-018-0114-x))；`"a cheap, simply operated, and a reliable hydrogen sensor"` (*Light: Sci. Appl.* 2019 Intro 首段)。
- 偶见手敲笔误：`"the closest atoms toughing each other"` (`Chapter 4 Deposition (1).pdf p.34`，应为 *touching*)；`"Chiral Au nanoskelions"` ([https://jfwang.nanoseedz.com/](https://jfwang.nanoseedz.com/) 2023-06-25 新闻，漏打 *tri*)；`"Zhejing Sci-Tech University"` ([https://jfwang.nanoseedz.com/our-team/](https://jfwang.nanoseedz.com/our-team/))。

---

## 3. PPT 与网页的视觉 / 排版编码 DNA

**【他做的｜[一手] PyMuPDF 对 391 页讲义、24 页作业、课堂实拍图 `EAXM/2.jpg–3.jpg` 及课题组网站 CSS 的逐字块提取】**

### 3.1 颜色系统：不是简单的“三色固定标签”，而是“密字块分色降噪 + 红粉警报”
先验印象以为 PPT 颜色只是简单装饰或机械三分。实测 391 页 Class-A 讲义与说明（按字符数统计）揭示了一套高度一贯、甚至延续到个人网站的视觉编码：

| 色彩家族 | 讲义字符占比区间 | 实测代表 Hex 色值 | 真实语义分工（带一手出处） |
|---|---:|---|---|
| **蓝色系** | **29.3% – 47.8%** | `#003399`, `#000099`, `#3333CC`, `#0000FF`, `#003366` | **主叙事正文、数值算例结果、操作步骤**（如 `Notes p.8` 主建议、`Ch2 p.6` 蓝字算例答案 `= 397 m s⁻¹`、`Ch3 p.7` 推导解说、`Oral p.4` 报告准则） |
| **红/深红/亮粉系** | **10.9% – 27.1%** | 亮红 `#FF0000` / `#CC0000` / `#C00000`；暗红 `#800000` / `#660033` / `#990033`；亮粉 `#FF0066` / `#FF00FF` | **严格分层**：**亮红 (`#FF0000`/`#CC0000`) 与亮粉 (`#FF0066`)** 专用于**警报、及格/扣分底线、AI 禁令、考试剧透、核心物理定律框及红 `?` 填空**（如 `Notes p.5` 红字警告、`Notes p.8` *"Their points are easy to get..."*、`HW1–5` 迟交扣分警告、`Ch2 p.14` 框选 Knudsen 要义与红 `?`、`Ch4 p.20` 粉字 *"Therefore, it is found that..."*、甚至官网 `#f01641` 红字停招说明）；而**暗红/猪肝红 (`#800000`/`#660033`)** 则用作正文段落轮换色，与蓝/紫错开 |
| **绿色系** | **10.8% – 22.4%** | `#006600`, `#008000`, `#003300`, `#005A00` | **修正认知**：**纯数学公式并不是绿色的**，绿色在他的 PPT 里实际承担四大功能：**符号/常数/单位词表**（`Ch2 p.6` `R = k_B N_A: gas constant, 8.31 J mol⁻¹ K⁻¹`）、**指向箭头与示意图标签**（`Ch3 p.7` 绿箭头）、**制度/评分/交作业通知**（`Notes p.3` 考核权重、`Notes p.5` AI 许可条款、`HW1–5` 末页 `#005A00`/`#006600` 交作业截止通知）、以及**重要物理结论粗体段**（`Ch2 p.13` 底段纯度结论） |
| **黑色系** | **6.7% – 26.7%** | `#000000`, `#1C1C1C` | **独立公式编辑器/MathType 方程本体**（如 `Ch2 p.6, p.7, p.13`, `Ch3 p.7`, `Ch4 p.20`）、章节大标题、图注、以及全部 `Homework`（84%–90%）与 Word 试卷题干 |
| **紫/青蓝系** | 紫 0.8%–12.2% / 青 0%–7.1% | `#660066`, `#990099`, `#006666` | **多段长文字的段间视觉分隔色**（如 `Ch4 p.20` 紫字先设条件 → 黑字公式 → 暗红字物理机制 → 亮粉字结论；`Notes p.4` 6 本参考书每本换一色） |

### 3.2 字体与媒介分层：讲义双体混排 vs. 4:3 PPT 作业 vs. Word 试卷
- **讲义 PPT 字体分布**（按字符数）：无衬线 **Arial (`43.1%`) + Calibri/Calibri Light (`34.8%`)** 与衬线 **Times New Roman (`19.1%`)** 并用，字号集中于 `20 pt`（32.4%）和 `22 pt`（17.9%）；同一页内常见英文用 Arial/Calibri、物理公式与算例用 Times New Roman + Symbol（`Notes p.5` 甚至特意把红色 AI 警告整段换成 `Times New Roman 24pt` 以与上方 `Arial 22pt` 政策条文区隔）。
- **“给学生看的讲义”与“要求学生做的报告”规则相反**：`oral presentation.pdf p.4` 要求学生 `"Don't put too many words on the slide."`；而他自己在 `Notes for the course.pdf p.7` 却专门注释 `"Many words on slides for better understanding"`——因为他的讲义承担教材浓缩与课后复习功能，靠“段落换色 + 高亮关键句”消化高密度文字。
- **作业竟也用 4:3 PPT 制作，考试才用 Word**：五份 `Homework 1–5.pdf` 均在 4:3 PPT 白底模板中用 **Times New Roman（`94.3%`）** 排版（正因 PPT 文本框堆叠，PDF 底层文本流在 `HW1 p.1`、`HW3 p.2`、`HW5 p.1` 中出现了先提取 `(2)` 再提取 `(1)` 的 z-order 倒序现象）；而课堂自拍 `EAXM/2.jpg`–`3.jpg` 标题栏明确显示 `examples multichoice questions.docx - Compatibility Mode`（微软 Word，`Times New Roman 14pt`，右对齐带下划线的 `( B )` `( C )` 括号），与 `AMSC5738_Midterm_20261109.tex` 的打印试卷样式完全吻合。

---

## 4. 科研论文与官网科研表述：从“极简原子前提”到“线性因果链”

**【他说的 / 他做的｜[一手] [https://jfwang.nanoseedz.com/research/](https://jfwang.nanoseedz.com/research/) 与 4 篇 OA 通讯作者全文 + 5 篇代表性综述/高引论文摘要】**

### 4.1 主页物理直觉写作：极短“基本事实句”接线性机制链
在本人撰写的课题组主页 [https://jfwang.nanoseedz.com/research/](https://jfwang.nanoseedz.com/research/) 中，他解释等离激元耦合时用极平实的短句先把物理常识钉死，再一步步推因果：
> `"The localized surface plasmon resonance arises from electron oscillations in noble metal nanocrystals. Electrons are negatively charged. When two nanocrystals are placed adjacent to each other, the electron oscillation in one nanocrystal will induce the electron oscillation in the other nanocrystal. The plasmon resonances of the two nanocrystals are then coupled together."`

这种**“先把小学级/大一级第一性事实单独成句（`Electrons are negatively charged.`），再用 `When..., ... will...` 接 `The ... are then ...`”**的写法，与他在 AMSC5738 讲义里先写 `"Energy in the form of heat..."`、`"The system is closed. No mass crosses its boundaries."` (`Chapter 3 Evaporation.pdf p.2`) 的讲课节奏如出一辙。

### 4.2 顶刊论文固定八股与定量特征
对比他的 4 篇 OA 全文（*Nat. Commun.* 2013 `ncomms3381`、[https://www.nature.com/articles/ncomms3381](https://www.nature.com/articles/ncomms3381)；*Light: Sci. Appl.* 2019 `s41377-018-0114-x`、[https://www.nature.com/articles/s41377-018-0114-x](https://www.nature.com/articles/s41377-018-0114-x)；*Nat. Commun.* 2023 `s41467-023-39456-8`、[https://www.nature.com/articles/s41467-023-39456-8](https://www.nature.com/articles/s41467-023-39456-8)；*Nat. Commun.* 2025 `s41467-025-57000-8`、[https://www.nature.com/articles/s41467-025-57000-8](https://www.nature.com/articles/s41467-025-57000-8)）与早期/综述摘要（*Science* 2001 [https://doi.org/10.1126/science.1062340](https://doi.org/10.1126/science.1062340)；*Langmuir* 2008 [https://doi.org/10.1021/la800305j](https://doi.org/10.1021/la800305j)；*Chem. Soc. Rev.* 2013 [https://doi.org/10.1039/c2cs35367a](https://doi.org/10.1039/c2cs35367a)；*Chem. Rev.* 2018 [https://doi.org/10.1021/acs.chemrev.7b00252](https://doi.org/10.1021/acs.chemrev.7b00252)；*Chem. Rev.* 2023 [https://doi.org/10.1021/acs.chemrev.3c00159](https://doi.org/10.1021/acs.chemrev.3c00159)）：
1. **摘要 6–8 句严格起承转合**：
   - S1 宏观背景与必要性（`"...has found wide applications in..."` / `"...are essential for numerous technologies."`）
   - S2–S3 痛点转折（固定用 `"However, ..."` 指出 FOM 低 1–2 个数量级、或效率/可控性受限）
   - S4 破局宣告（固定用 `"Here we report on..."` / `"Here we describe..."` / `"Here we demonstrate..."` / `"Herein we..."`）
   - S5–S6 物理归因与指标（固定用 `"Such a high FOM arises from..."` / `"results from..."` + 精确数字对比）
   - 末句外推应用（`"We further demonstrate..."` / `"This work demonstrates that..."`）。
2. **正文与讲义的显著文风分界**：
   - 在 `Results` 中偏爱主动第一人称推进步骤（`"We first prepared..."` / `"We employ..."`，`we/our` 占 10.9%–18.1%），同时用大量因果链连接实验现象与物理机理（4 篇全文 `therefore` 出现 29 次、`in addition` 15 次、`however` 12 次、`as a result` 7 次、`arises from` / `attributed to` 多见）。
   - **完全剔除教学语态**：4 篇科研全文共 853 句中，**`Please` 出现 0 次，疑问句 0 句，感叹句 0 句**；而一旦回到 `AMSC5738` 的作业与讲义，他会立刻切换成短 5 词的 `"Please derive..."`、`"Assume..."`、`"Many qualitative descriptions and estimations, without rigorous derivations"`。
   - **跨界工程直觉在论文与课程间互通**：2013 年 *Nat. Commun.* 的金蘑菇阵列（光刻 + 金属沉积 + 湿刻蚀提升折射率灵敏度）与 2019 年 *Light: Sci. Appl.* 的 PDMS 柔性基底溅射 Pd 膜氢气传感器，在机理段落中反复使用的“溅射诱导表面微褶皱、体积膨胀屈曲、界面应力与光学反射率突降”，与他在 `Chapter 1–4` 反复强调的薄膜应力屈曲、干涉反射与衬底调控属于同一套物理图像。

---

## 5. 课题组生活与非正式表达侧面

**【他说的｜[一手] [https://jfwang.nanoseedz.com/activities/](https://jfwang.nanoseedz.com/activities/) 与 [https://jfwang.nanoseedz.com/courses/](https://jfwang.nanoseedz.com/courses/)】**
- 在课题组 `Activities` 相册中，他罕见地流露出简短而有温度的日常表达（全站仅有的几个感叹号集中在此）：
  - `"First hiking in 2022 (2 January 2022)!"`
  - `"Hiking on November 14, 2021!"`
  - `"Congratulation on Jiapeng Zheng for obtaining his PhD degree on November 5, 2021!"`
  - `"Group hiking on 28 March 2026"` / `"Attending an academic conference together with previous members from the group at Guangzhou on 23 August 2025"`（毕业学生长期回聚）。
- 课程迁移记录：旧课程页 [https://jfwang.nanoseedz.com/courses/](https://jfwang.nanoseedz.com/courses/) 仅留两行极简通告：`"PHYS5620 Thin Film Physics and Technology 2021 ‒ 2022 Second Term / The course has been moved to Blackboard."` —— 延续到 2026 年 `Notes p.2` 的 `"We will use Blackboard. There will be no dedicated course website."`，始终保持“工具极简、不另搭花哨网站”的风格。

---

## 6. 未查到的维度与局限

- 本路基于文字讲义、作业试卷、官方课程大纲、个人主页及开放获取科研论文完成，**未获得课堂现场录音/视频逐字稿**，因此未能直接量化他在课堂口头讲解时的中英夹杂比例、板书即时推导节奏及答疑即兴幽默。
- 未获取他对学生的私下邮件批改原文及期刊投稿审稿回复信（rebuttal letters），科研论证面对同行质疑时的攻防用词留待其他渠道补充。
- 2026-11-09 期中真题 `AMSC5738_Midterm_20261109.tex` 中第 (16) 题因原卷第 4 页实拍照片顶部裁切缺失，未计入题干统计。

---

## 和先验不一样的地方

1. **`推翻`｜PPT 并非“精简提纲”，而是刻意追求高文字密度并用“多色分段”来破解阅读疲劳**：[00-prior.md](00-prior.md) 假设其“PPT 以精简提纲为主”。实际在 `Notes for the course.pdf p.7` 他明文写着 `"Many words on slides for better understanding"`（讲义共 37,655 词元），一面要求学生汇报 `"Don't put too many words on the slide"`（`oral presentation.pdf p.4`），一面自己在授课讲义中把蓝、暗红、绿、紫、青五色轮流分配给相邻段落，以降低密集文字的阅读阻力。
2. **`推翻`｜绿色不是“公式色”，黑色才是公式主力，亮红才是“规则/警告/痛点色”**：表面印象常把蓝/红/绿简记为“蓝正文、红警告、绿公式”，但 PyMuPDF 逐 span 实测表明：讲义中的数学方程本体几乎全为**黑色（`#000000`）**；**绿色（`#006600`/`#008000`）**主要承担**符号/单位词表（`Ch2 p.6`）、示意图箭头（`Ch3 p.7`）、以及制度/评分/交作业通知（`Notes p.3, p.5`、`HW1–5` 末页）**；而**亮红（`#FF0000`/`#CC0000`）**则从 PPT 警告（`Notes p.5, p.8`）、红问号心算留白（`Ch2 p.14`）一路贯穿到他自己课题组主页的 `#f01641` 招生预算停招告示。
3. **`推翻`｜对 AI 与“网上搜答案”毫不迂腐，实行“分级放开 + 当场拆穿”的务实策略**：推翻 [00-prior.md](00-prior.md) “严格禁止或回避 AI 工具”的预设。他在 `Notes p.5` 明确允许在学习、作业和准备口头报告时使用 AI，仅在期中/期末考禁止，并用红字劝告 `"Please DO NOT rely solely on AI to give you answers."`；同时在 `HW1 Q(2)` 直接点破 `"Please provide the detailed derivation steps instead of simply giving the result, because one can easily find the answer on the web."`
4. **`加深`｜数学严谨性刻意让位于“物理量级估计与可测转化”，且直白坦承课程碎片化**：先验已猜到他可能裁剪推导，但没料到坦诚程度如此极端——他在 `Notes p.6` 直接用红字自认课程 `"Contain many sub-topics, which are not closely related"`、`"Lack coherency among the contents"`、`"Many qualitative descriptions and estimations, without rigorous derivations"`，在课上明牌考试题源（`Notes p.8`、`EAXM/1.jpg, 4.jpg`），甚至直言 `"Their points are easy to get. The points for the two exams are not easy."`
5. **`新增`｜极其鲜明的“教学指令型 vs. 顶刊论文型”双轨语体切换与真实母语锚点**：定量对比表明，他并非一套学术腔走天下。课程端均句长约 19.6–20.0 词、重用 `Please` 礼貌祈使句（作业 32 次、考卷 8 次）与现场建模词（`Consider...`, `Assume...`）、保留少量未雕琢的非母语习惯（`"each gases"`, `"published on Small"`, `"it is very surprising that"`）；而在顶刊论文中均句长拉升 25% 至 24.91 词、`Please`/问句/感叹号全部清零，严格执行 6–8 句 *Problem–However–Here we–Arises from–Demonstration* 模板，但仍保留先钉死 `"Electrons are negatively charged."` 这类第一性极简前提再串联因果的底层思维风格。
6. **`新增`｜制作媒介的强习惯分层（讲义/作业用 PPT，考卷用 Word）**：五份作业表面像 Word 题单，实则全部在 4:3 PowerPoint 页面上以 `Times New Roman (94.3%)` 文本框拼接而成（导致 PDF 文本流偶现题序倒置）；而真题预览与课堂示范（`EAXM/2.jpg–3.jpg`）明确使用 `examples multichoice questions.docx`（Word, `Times New Roman 14pt`）编写。
