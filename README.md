# jianfang-wang-perspective

王建方（Jianfang Wang）教授思维框架 Skill，适用于 Antigravity / Gemini 风格的 Agent。纯 Markdown + JSON，无脚本、无依赖、无需 API Key。

## 安装（clone 即生效）

Windows (PowerShell):

```powershell
git clone https://github.com/EchoJonhson/WJF_skills.git "$HOME\.gemini\config\skills\jianfang-wang-perspective"
```

macOS / Linux:

```bash
git clone https://github.com/EchoJonhson/WJF_skills.git ~/.gemini/config/skills/jianfang-wang-perspective
```

仅对某个项目生效：clone 到该项目的 `.agents/skills/jianfang-wang-perspective/`。

更新：在上述目录内执行 `git pull`。

## 触发方式

对话中说「用王建方老师的视角」「王建方会怎么看」「按AMSC5738王老师思路」等。

## 目录

```text
SKILL.md                         主入口（frontmatter: name / description）
FIDELITY.md                      蒸馏保真度记录
references/casebook.md           案例库 C01–C22
references/voice.md              原话与语调样本
references/exam-and-teaching-dna.md  AMSC5738 教学与出题体系
references/research/             调研底稿
references/sources/              原始摘录与 OpenAlex 发表数据
```

> 本 Skill 是基于公开资料与课程材料提炼的视角模拟，不代表王建方教授本人。
